# NodeStone Compass Protocol (NCP) — 客户端推荐实现 (v0.12.0（草案）)

本文档在《概览与最小实现》的基础上，说明客户端接入时的调用约定、批量下载调度、未命中处理、BT 引擎 WebSeed 适配（基于 `libtorrent` 等引擎的 URL 拼接修改）以及可变种子缓存清理实现。

## 1. 调用约定与缓存生命周期

1. **传入官方源原始 URL**：启动器向 NCP SDK 请求文件时，应传入未经过第三方镜像源（如 BMCLAPI）替换的 Mojang 官方源原始 URL，SDK 内部按 **NCP-URL**（见《协议规范》§3.4）规范化后计算 `url:<Base64>` 格式的 `NSFID`；无法构造 `url:` NSFID（带 Query/Fragment、`%2F` 等）时，回退 HTTPS 直连或由上层改用其它入口。
   * **逐段编码器必须与服务端一致**：保留 `A-Za-z0-9 - _ . ~ ! * ( )`，其余字节编码为**大写** `%HH`。仅保留 `-._~` 的实现（早期文档示例与部分 SDK 版本）会在路径含 `! * ( )` 时与服务端算出不同的 NSFID，表现为文件查库 miss（`NotFound`）。
   * **不得用 `libtorrent` 的 `escape_path` 代替**：它输出小写 `%hh`，而 `%2b` 与 `%2B` 经 Base64 后是不同的键。`escape_path` 只负责 WebSeed 的 HTTP 传输层编码，与 NSFID 无关（见《协议规范》§3.4 规则 8）。
2. **下载任意版本前强制先请求该版本的入口 Manifest**：
   由于部分启动器自身带有本地文件缓存（如 `.minecraft/versions/<ver>/<ver>.json` 已在磁盘上），有时会跳过 manifest 直接请求具体的库或资源文件。为保持缓存索引一致并支持大版本可变种子更新，**启动器在下载某个游戏版本的具体资源文件前，必须先通过 SDK 请求一次该版本的 `<version>.json`（以及 `<asset_index>.json`）**。
   * 这样可以确保该版本对应的大版本种子（如 `minecraft-1.21-full`）在下载子文件前必定已完成拉取和 `file tree` 展开；
   * SDK 无需接收额外的入口上下文参数，也无需在子文件未命中时回溯推导入口文件。
3. **每次拉取 `latest.json` 时清理过期引用**：
   大版本种子（如 `minecraft-1.21-full`）在 Mojang 发布新小版本（如 `1.21.3`）时会重新打包并生成新的 InfoHash。客户端每次拉取新 `latest.json` 时，先将本地缓存数据库中不在 `latest.assets.torrents ∪ latest.assets.direct_file` 里的 `target_hash` 记录全部删除，再按 `latest.nsci`（`sha256:<Hex>`）从 `assets.direct_file` 取回入口索引文档并校验整文件 SHA-256，把其中的 `raw_kv` 写入缓存。下一次启动器按规定前置请求版本 manifest 时，就会自动拉取并展开更新后的大版本种子。
4. **种子落盘与 `file tree` 展开在同一事务内提交**：首次下载某个 `.torrent` 文件并落盘时，同步将其 `info["file tree"]` 展开写入本地数据库 `nsci_cache` 表，并在同一事务内将 `torrents_state.is_expanded` 置为 `1`。

## 2. 批量获取（`nsGetFilesBatch`）

启动器先调用 `nsGetFile` 获取 `<version>.json` 与 `<asset_index>.json`（此时对应的大版本全量种子已下载并展开到 `nsci_cache`），解析出该版本所需的成百上千个 `libraries` 和 `assets` 后，调用批量接口 `nsGetFilesBatch(nsfidList)`：

1. **批量查库**：一次性在本地 `nsci_cache` 表中查询 `nsfidList` 中所有项的 `(target_hash, rel_path, orig_url)`。若有未命中项，按第 3 节处理；若仍有未命中项则报错或交由启动器回退直连。
2. **按目标哈希分组**：将命中的请求按 `target_hash` 聚合为 `Map<target_hash, List<(NSFID, rel_path, orig_url)>>`。
3. **按组提交下载**：对每个 `target_hash` 调用 `nsGetTorrent(latest, target_hash)`：
   * 若返回 `DeliveryResult::DirectFile(local_path)`，直接映射至 `local_path`。
   * 若返回 `DeliveryResult::Torrent(torrent_meta)`，将该组内的目标文件列表一次性提交给 BT 引擎设置文件下载优先级（只下载当前版本所需的文件，种子内其他小版本的文件优先级设为不下载），由 BT 引擎通过 P2P 与 WebSeed 下载并校验。
4. **交付结果**：完成后返回 `Map<NSFID, LocalFilePath>`，或通过回调逐个通知上层启动器。

## 3. 缓存未命中的处理

在遵循“下载版本前先请求版本 manifest”的前提下，下载子文件时对应的大版本种子均已展开在 `nsci_cache` 中。当 `nsGetFile` 或 `nsGetFilesBatch` 查库未命中时（例如首次请求刚发布的版本 manifest，或上次展开种子时进程异常退出），按以下步骤处理：

1. **检查本地未展开的种子**：扫描 `.nodestone/torrents/` 目录，若存在已落盘但在 `torrents_state` 中 `is_expanded == 0` 的 `.torrent` 文件，补跑一次 `file tree` 展开后再查库。
2. **刷新 `latest.json`**：若仍未命中，且距离上次拉取 `latest.json` 已超过冷却时间（如 60 秒，或本地缓存为空），从 `provider.urls` 重新拉取一次 `latest.json`（执行过期 `target_hash` 清理、按 `latest.nsci` 指针重新取回入口索引文档并更新 `raw_kv` 入口映射），然后重新查库。
3. **返回未命中错误**：若上述步骤后仍查不到（例如启动器传入了不在官方源内的第三方自定义文件 URL），向上层抛出包含 `(orig_url, nsfid, local_revision)` 的未命中错误，由启动器记录日志并回退至普通 HTTPS 直连下载。modloader 长尾版本不在 NSCL 中（见[命名空间与 ModLoader](../NAMESPACES.md) 第 10 节），直接走本步回退；其完整性校验由应用层负责。

## 4. WebSeed 实现（修改 BT 引擎 URL 拼接层，支持 Mojang 官方源与 BMCLAPI 等镜像源）

### 1. 标准 BEP-19 拼接机制与跨域名种子的适配

在标准 BEP-19（HTTP/FTP Seeding）实现（如原生 `libtorrent-rasterbar`）中：
* BT 客户端从 `url-list` 中解析目标服务器主机名，并在多文件种子模式下将请求路径拼接为：
  `<url-list>/<info["name"]>/<file_tree_rel_path>`
* 同时，BT 客户端会对 `<file_tree_rel_path>` 自动执行一次 URL 路径编码（如 `libtorrent::escape_path`，其保留集为 `/ - _ . ~ ! * ( )` 与字母数字，注意与保留集不含 `/` 的 `escape_string` 不同）。因此种子 `info["file tree"]` 内必须存储未转义的原始路径段与文件名，不能预先做 URL 编码，否则 `%` 会被二次编码为 `%25`。

对于 `minecraft-1.20-full`、`minecraft-1.21-full` 这类包含多个 Mojang 官方域名（`piston-meta.mojang.com`、`piston-data.mojang.com`、`libraries.minecraft.net`、`resources.download.minecraft.net`）的多文件种子，`info["file tree"]` 的第一级目录固定为官方源主机名；这些官方源均为默认端口，第一级目录不含端口（非默认端口源写作 `host:port`，见《协议规范》§3.2）。

为了让 BT 引擎原生支持跨域名 Mojang 官方源 WebSeed 以及 NSCL 顶层 `web_seed_mirrors` 中的 BMCLAPI 等镜像源 WebSeed（无需在本地启动额外的 HTTP 代理服务），NodeStone SDK 直接修改底层 BT 引擎（如 `libtorrent`）的 WebSeed URL 组装逻辑。这是首选方案；若无法修改 BT 引擎，可参考 §4.3 的本地轻量代理备用方案。

### 2. BT 引擎（`libtorrent` 等）URL 拼接层修改说明

**职责边界**：SDK 核心负责解析 NSCL 的 `web_seed_mirrors` 并把每个文件的镜像 WebSeed URL 交给引擎；BT 引擎负责 URL 组装、请求与去重。

在自编译维护的 `libtorrent-rasterbar`（或 Rust / Go BT 引擎）中，对种子元数据解析与 `web_peer_connection` 请求构造处做如下调整：

1. **解析 `info["ns-schemes"]` 与 NSCL 顶层 `web_seed_mirrors`**：
   在加载种子 `info` 字典时（如 `torrent_info::parse_info_section`）读取 `info["ns-schemes"]`（官方源协议头列表，缺省 `["https://"]`）；SDK 在拉取 `latest.json` 后把顶层 `web_seed_mirrors` 整张表一并交给引擎，按 `file tree` 第一级目录（`<host>` 或 `<host:port>`）取挂载项列表。挂载项只含 `from`（可选，默认 `""`）、`to`（必填字符串数组，可为空数组）与 `note`（可选，客户端忽略）：对文件 `subpath` 取最长匹配 `from` 的唯一一项，不叠加多项、无 `priority` 排序；`to: []` 明确表示不镜像。同一 host 列表内 `from` 不得重复；缺少 `to` 或字段类型不符（含 `note` 类型不符）时该 host 挂载列表无效。顶层 `web_seed_mirrors` 非对象时视为缺省（各键一律视为缺失，legacy 回退照常适用）；键存在性一律用 `host in web_seed_mirrors` 判定，键存在但值为 `null` 或非数组（列表无效）时不产生镜像 URL 且不回退 legacy；仅当键缺失时才回退读取 `info["ns-mirrors"]` 的字符串前缀形态（legacy），键存在但列表为空或未匹配时同样不得回退。挂载表语法见[协议规范](../PROTOCOL_SPECIFICATION.md)（§3.5 镜像源挂载规则（NCP-Mirror））。
2. **跳过 `info["name"]` 并按 `subpath` 生成官方源与镜像源 WebSeed URL**：
   在构造多文件 WebSeed 请求 URL 时，当种子包含 `info["ns-schemes"]` 时，**不再拼接 `info["name"]` 目录层级**，而是将该文件在 `info["file tree"]` 中的路径拆分为第一级目录（`<host>` 或 `<host:port>`）和后续 `subpath`（去掉第一级目录、按 NCP-URL 重编码、无开头 `/`、大写 `%HH`）。官方源 URL 取 `ns-schemes` 中的协议头拼为 `<scheme><host[:port]>/<subpath>`；镜像源 URL 按 `subpath` 选中 `web_seed_mirrors[<host[:port]>]` 中 `from` 最长的匹配挂载项，剥离 `from` 得 `tail`，对 `to` 中每个基地址展开 `${VAR}` 并校验为绝对 http(s)、无 userinfo/Query/Fragment 且末尾不带 `/` 后，按 `base + "/" + tail` 拼接（`tail` 为空时结果为 `base`）。未定义变量或校验失败的基地址只丢弃该基地址；全部合法镜像 URL 去重后作为附加 WebSeed 注入，官方源 WebSeed 始终保留。
3. **复用引擎原生 Range 调度与 BEP-52 Merkle 校验**：
   通过上述 URL 构造逻辑，BT 引擎内置的 WebSeed 连接器可直接向 Mojang 官方 CDN 及 BMCLAPI 镜像源发起带 `Range: bytes=<start>-<end>` 的 HTTP/HTTPS 请求，并在引擎内部自动完成 BEP-52 的 `pieces root` / `piece layers` Merkle 树校验、落盘及向其他 P2P 节点做种。

以下 Python 函数展示了引擎根据 `info["ns-schemes"]` 与 NSCL `web_seed_mirrors` 为种子内任意文件生成 WebSeed URL 列表的等价逻辑（`expand` 见第 6 节；`valid_http_url` 为外部提供的绝对 http(s) URL 校验辅助函数，本文不展开其实现；`web_seed_mirrors` 传入整张表：顶层非对象时视为缺省，键存在性用 `host in web_seed_mirrors` 判定，键存在但值为 `null` 或非数组按列表无效处理且不回退 legacy，仅键缺失时才触发 legacy 回退）：

```python
from urllib.parse import quote, urlsplit

def valid_mirror_base(u: str) -> bool:
    p = urlsplit(u)
    return (valid_http_url(u) and u.startswith(("http://", "https://")) and p.hostname is not None
            and p.username is None and p.password is None
            and not p.query and not p.fragment and not u.endswith("/"))

def valid_mounts(mounts: list) -> bool:
    if not isinstance(mounts, list):
        return False
    seen = set()
    for item in mounts:
        if not isinstance(item, dict):
            return False
        frm, to = item.get("from", ""), item.get("to")
        if (not isinstance(frm, str) or not isinstance(to, list)
                or any(not isinstance(u, str) for u in to)
                or ("note" in item and not isinstance(item["note"], str)) or frm in seen):
            return False
        seen.add(frm)
    return True

def build_file_webseed_urls(info: dict, web_seed_mirrors: dict | None, segments: list[str], ctx: dict) -> list[str]:
    """segments = [host, seg_1, ...]；web_seed_mirrors = NSCL 顶层整张镜像表（非对象时视为缺省）。
    键存在性用 `host in web_seed_mirrors` 判定：键存在但挂载项列表无效（含 null、非数组）时不产生镜像 URL
    且不回退 legacy；仅当键缺失时才回退读取 info["ns-mirrors"]。"""
    host = segments[0].strip().lower()
    subpath = "/".join(quote(s, safe="-._~!*()") for s in segments[1:])
    urls = []
    for raw in info.get("ns-schemes") or ["https://"]:
        clean = raw.strip().lower().rstrip(":/")
        urls.append(f"{clean or 'https'}://{host}/{subpath}")          # 官方源始终保留
    table = web_seed_mirrors if isinstance(web_seed_mirrors, dict) else {}
    if host in table:                                                  # 键存在 → 不回退 legacy
        mounts = table[host]
        if valid_mounts(mounts):
            mount = None
            for item in mounts:
                frm = item.get("from", "")                             # 缺省 ""
                if not (frm == "" or frm == subpath or (frm.endswith("/") and subpath.startswith(frm))):
                    continue
                if mount is None or len(frm) > len(mount.get("from", "")):
                    mount = item                                       # 最长 from 唯一
            if mount is not None:                                      # 无匹配项 / to 为 [] → 无镜像
                frm = mount.get("from", "")
                tail = subpath[len(frm):]
                for raw in mount.get("to", []):
                    base = expand(raw, ctx)
                    if base and valid_mirror_base(base):
                        urls.append(base + ("/" + tail if tail else ""))
        # 键存在但列表无效（null / 非数组 / 字段类型不符）→ 无镜像 URL，且不回退 legacy
    else:                                                              # 仅 host 键缺失时 legacy 回退
        legacy = info.get("ns-mirrors")                                  # 非对象时视为无 legacy 回退
        for p in (legacy.get(host, []) if isinstance(legacy, dict) else []):
            if not isinstance(p, str) or not valid_http_url(p):        # 只接受绝对 http(s) URL 字符串
                continue
            urls.append(p.rstrip("/") + "/" + subpath)
    return list(dict.fromkeys(urls))                                   # 去重
```

### 3. 备用方案：本地轻量 WebSeed 代理（无法修改 BT 引擎时）

若启动器无法维护自编译的 BT 引擎，可在本机回环地址启动一个轻量 HTTP 代理，并把顶层 `url-list` 指向它。代理收到 BEP-19 请求 `/<info.name>/<host[:port]>/<rel_path>` 后，按 NCP-URL 逐段解码路径、还原出官方源或镜像源 URL，再以 307 重定向到目标地址：

* 监听地址必须绑定回环（`127.0.0.1` / `::1`），端口随机分配；只代理本进程挂载的种子，按 `<info.name>` 与 `<rel_path>` 做白名单校验，禁止任意 URL 透传（防 SSRF）。
* 这是**次选方案**：它需要额外维护本地进程、端口与生命周期，且不同引擎对 `url-list` 的注入方式不一。它是兼容手段，不是协议合规必需；首选仍是直接修改引擎 WebSeed 拼接层。

## 5. 本地缓存结构与可变种子清理

### 1. 数据库表结构

建议使用 SQLite（存放在 `.nodestone/cache/nsci.db`）持久化本地缓存：

```sql
PRAGMA journal_mode = WAL;
PRAGMA busy_timeout = 5000;

-- 1. 客户端全局元数据表（记录 local_revision、last_fetched_at 等状态）
CREATE TABLE IF NOT EXISTS meta_state (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);

-- 2. 本地种子展开状态表（记录每个 InfoHash 的 file tree 是否已展开）
CREATE TABLE IF NOT EXISTS torrents_state (
    infohash TEXT PRIMARY KEY,
    is_expanded INTEGER NOT NULL DEFAULT 0, -- 0: 未展开, 1: file tree 已展开至 nsci_cache
    updated_at INTEGER NOT NULL
);

-- 3. NSCI 映射缓存表（target_hash 承载 InfoHash 或 direct_file 的整文件 SHA-256）
CREATE TABLE IF NOT EXISTS nsci_cache (
    nsfid TEXT PRIMARY KEY,
    target_hash TEXT NOT NULL,
    rel_path TEXT,
    orig_url TEXT
);
CREATE INDEX IF NOT EXISTS idx_nsci_target_hash ON nsci_cache(target_hash);

-- 4. 直出文件本地缓存状态（按 SHA-256 内容寻址，可异步 GC）
CREATE TABLE IF NOT EXISTS direct_files_state (
    sha256 TEXT PRIMARY KEY,
    size INTEGER,
    last_used_at INTEGER NOT NULL
);
```

### 2. 拉取 `latest.json` 时的缓存清理与更新

每次拉取并校验通过新的 `latest.json` 时，在同一个数据库事务中执行以下两步：
1. **删除不在 `latest.assets.torrents ∪ latest.assets.direct_file` 中的旧缓存记录**：
   当某个仍在更新的大版本种子（如 `minecraft-1.21-full`）因 Mojang 发布 `1.21.3` 而被服务端重新打包替换后，旧种子的 Hash 不再出现在 `latest.assets.torrents` 中。`nsci_cache` 按 `assets.torrents ∪ assets.direct_file` 的并集删除不在其中的 `target_hash` 记录，`torrents_state` 按 `assets.torrents` 删除不在其中的 `infohash`，即可一次性清除该旧种子的所有入口和已展开的子文件引用。
2. **写入最新的入口映射**：
   按 `latest.nsci` 指针取回入口索引文档（若该条目是 `delivery.integrated`，直接从内嵌 `payload` 解码；否则走 `delivery.url` 下载），校验整文件 SHA-256 与指针一致，再把文档内的 `raw_kv` 按 Upsert 写入 `nsci_cache`（保留未变种子的已有 `rel_path` 与 `orig_url`）。

```python
import base64
import hashlib
import json
import time
import urllib.request

def http_get_first(urls: list) -> bytes:
    """按顺序尝试 url 列表，返回第一个成功响应的字节流。"""
    last_exc = None
    for url in urls or []:
        try:
            with urllib.request.urlopen(url, timeout=15) as resp:
                return resp.read()
        except Exception as exc:  # 401/403/404/410 等由上层刷新 latest.json 后重试
            last_exc = exc
    raise RuntimeError(f"all urls failed: {urls}") from last_exc

def sync_latest_to_db(latest: dict, db_conn):
    assets = latest.get("assets") or {}
    torrents = assets.get("torrents") or {}
    direct = assets.get("direct_file") or {}
    active_hashes = list(torrents.keys()) + list(direct.keys())  # 两容器并集
    active_infohashes = list(torrents.keys())                    # 仅种子
    raw_kv = fetch_nsci_raw_kv(latest, assets)  # 见下：按 latest["nsci"] 指针从 direct_file 取回
    now_ts = int(time.time())

    with db_conn:
        # 1. 清除本地缓存中所有不在任一容器里的旧 target_hash 记录
        if active_hashes:
            ph = ",".join("?" for _ in active_hashes)
            db_conn.execute(f"DELETE FROM nsci_cache WHERE target_hash NOT IN ({ph})", active_hashes)
        else:
            db_conn.execute("DELETE FROM nsci_cache")
        if active_infohashes:
            ph = ",".join("?" for _ in active_infohashes)
            db_conn.execute(f"DELETE FROM torrents_state WHERE infohash NOT IN ({ph})", active_infohashes)
        else:
            db_conn.execute("DELETE FROM torrents_state")

        # 2. 更新入口映射（经 latest.nsci 指针取回的 raw_kv；target_hash 变化时清空旧的 rel_path/orig_url）
        db_conn.executemany(
            """
            INSERT INTO nsci_cache (nsfid, target_hash) VALUES (?, ?)
            ON CONFLICT(nsfid) DO UPDATE SET
                rel_path = CASE WHEN nsci_cache.target_hash = excluded.target_hash
                                THEN nsci_cache.rel_path ELSE NULL END,
                orig_url = CASE WHEN nsci_cache.target_hash = excluded.target_hash
                                THEN nsci_cache.orig_url ELSE NULL END,
                target_hash = excluded.target_hash
            """,
            list(raw_kv.items()),
        )

        # 3. 更新 revision 与拉取时间
        db_conn.executemany(
            """
            INSERT INTO meta_state (key, value) VALUES (?, ?)
            ON CONFLICT(key) DO UPDATE SET value = excluded.value
            """,
            [
                ("local_revision", str(latest["revision"])),
                ("last_fetched_at", str(now_ts)),
            ],
        )

def fetch_nsci_raw_kv(latest: dict, assets: dict) -> dict:
    """按 latest["nsci"] 指针从 assets.direct_file 取回入口索引文档，返回其 raw_kv。"""
    pointer = latest["nsci"]                      # "sha256:<64-hex>"
    scheme, _, expect = pointer.partition(":")
    if scheme != "sha256" or len(expect) != 64:
        raise ValueError(f"invalid nsci pointer: {pointer}")
    key = expect.lower()

    entry = (assets.get("direct_file") or {}).get(key)
    if entry is None:
        raise KeyError(f"nsci document {key} missing from assets.direct_file")

    delivery = entry.get("delivery") or {}
    if "integrated" in delivery:
        blob = base64.b64decode(delivery["integrated"]["payload"])
    else:
        blob = http_get_first(delivery["url"])    # 401/403/404/410 时刷新 latest.json 后重试一次
    if hashlib.sha256(blob).hexdigest() != key:
        raise ValueError(f"nsci document checksum mismatch: {key}")

    return (json.loads(blob).get("raw_kv") or {})
```

### 3. 展开种子 `info["file tree"]` 与异步清理磁盘旧种子

* **展开种子写入数据库**：
  首次获取到某个 `.torrent` 文件时，将展开出的 `(nsfid, target_hash, rel_path, orig_url)` 与 `torrents_state.is_expanded = 1` 在同一事务中提交：

```python
import base64
import time
from urllib.parse import quote

def expand_filetree_to_db(torrent: dict, infohash: str, db_conn):
    info = torrent["info"]
    path_segments_list = parse_btv2_file_tree_segments(info["file tree"])
    schemes = info.get("ns-schemes") or ["https://"]
    if isinstance(schemes, str):
        schemes = [schemes]

    records = []
    for segments in path_segments_list:
        host = segments[0].strip().lower()
        rel_path = "/".join([host] + segments[1:])
        encoded_path = "/".join(quote(seg, safe="-._~!*()") for seg in segments[1:])
        raw_scheme = schemes[0]                                        # 只取第一项协议头
        clean = raw_scheme.strip().lower().rstrip(":/")
        scheme = f"{clean}://" if clean in ("http", "https") else "https://"
        orig_url = f"{scheme}{host}/{encoded_path}"
        b64 = base64.b64encode(orig_url.encode("utf-8")).decode("ascii")
        nsfid = f"url:{b64}"
        records.append((nsfid, infohash, rel_path, orig_url))          # 每文件一条 NSFID 记录

    now_ts = int(time.time())
    with db_conn:
        db_conn.execute(
            """
            INSERT INTO torrents_state (infohash, is_expanded, updated_at)
            VALUES (?, 1, ?)
            ON CONFLICT(infohash) DO UPDATE SET
                is_expanded = 1,
                updated_at = excluded.updated_at
            """,
            (infohash, now_ts),
        )
        db_conn.executemany(
            """
            INSERT INTO nsci_cache (nsfid, target_hash, rel_path, orig_url)
            VALUES (?, ?, ?, ?)
            ON CONFLICT(nsfid) DO UPDATE SET
                target_hash = excluded.target_hash,
                rel_path = excluded.rel_path,
                orig_url = excluded.orig_url
            """,
            records,
        )
```

* **磁盘种子与直出文件的异步清理**：
  数据库中的旧 `target_hash` 在拉取 `latest.json` 时已同步清除；至于磁盘 `.nodestone/torrents/` 下对应的旧 `<infohash>.torrent` 以及 BT 引擎中挂载的旧任务，无需阻塞清单拉取流程，由客户端在后台空闲或启动时异步扫描并删除不在当前 `torrents_state` 中的 `.torrent`。直出文件按 SHA-256 内容寻址存放在 `.nodestone/files/<sha256>`，可按 `direct_files_state.last_used_at` 做 LRU 异步 GC。

## 6. `delivery.url` 变量展开

`delivery.url` 允许在路径中引用变量：`${PROVIDER_URL}`（清单所用 Provider 源在配置中的原始根 URL，去掉末尾 `/`）、`${MANIFEST_URL}`（等价于 `${PROVIDER_URL}/v012/${NAMESPACE}`）、`${NAMESPACE}`、`${REVISION}`。变量名形如 `[A-Z][A-Z0-9_]*`，`$$` 表示字面 `$`。`${PROVIDER_URL}` 与 `${MANIFEST_URL}` 一律由预配置的原始 Provider 根地址计算，不取 HTTP 重定向后或实际请求得到的 URL；`${NAMESPACE}` 与 `${REVISION}` 取自清单字段。任何未定义或未识别的变量均视为该 URL 无效并丢弃，不得保留 `${...}` 原样请求。展开后校验为无 userinfo 的绝对 http(s) URL。推荐写法为 `"${MANIFEST_URL}/torrents/<该条目 Hash>.torrent"`，其中 Hash 写条目的字面值（不是变量）。变量同样适用于 NSCL 顶层 `web_seed_mirrors` 挂载项 `to` 数组中的每个基地址（`from` 与 `note` 不做变量展开），客户端与打包器需共用同一展开函数：

```python
import re
def expand(t: str, ctx: dict) -> str | None:
    for name in re.findall(r"\$\{([A-Z][A-Z0-9_]*)\}", t):
        if name not in ctx:
            return None                          # 未定义变量 → 丢弃
    out = re.sub(r"\$\$|\$\{[A-Z][A-Z0-9_]*\}",
                 lambda m: "$" if m.group() == "$$" else ctx[m.group()[2:-1]], t)
    return out if "${" not in out and valid_http_url(out) else None
```

`web_seed_mirrors` 的消费要点见第 4 节：按 `subpath` 选中 `from` 最长的唯一匹配挂载项（不叠加多项、无 `priority`），选中项 `to` 中的每个基地址展开变量并校验成功后才作为附加 WebSeed，`info["ns-schemes"]` 产生的官方源 WebSeed 始终保留；`to` 为空数组表示明确不镜像；仅当 `web_seed_mirrors` 缺少该第一级目录键时才回退 `info["ns-mirrors"]`；不得猜测 URL。
