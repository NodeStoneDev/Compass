# NodeStone Compass Protocol (NCP) — 概览与最小实现 (v0.12.0（草案）)

## 1. 快速概览（Quick overview）

* **NodeStone Compass Protocol (NCP)**：一套开放的资源分发协议，支持通用静态资源的索引与分发。
* **NodeStone Compass 服务**：NodeStone 官方基于该协议维护的元数据源，提供 Minecraft 本体、ModLoader 及 Mod 的下载索引。
* **NodeStone BT**：基于 **BitTorrent v2（BEP-52）** 的分发机制。
* **NodeStone SDK**：官方提供的开发包，供第三方启动器接入。

**核心术语：**

* **NSCL**（NodeStone Compass List）：元数据清单文件（`latest.json`），体积约 500 KB，包含入口索引指针（`nsci`）与种子/直出文件获取方式；映射本体在 `direct_file` 里。
* **NSCI**（NodeStone Compass Index）：`NSFID -> Target Hash` 的映射表。
* **NSFID**（NodeStone File ID）：文件唯一标识，入口映射内部采用 `url:<Base64>` 格式；`sha256:<Hex>` 用于 `latest.nsci` 指针。
* **web_seed_mirrors**：NSCL 里的上游资源源镜像表，不参与 InfoHash。

### 工作流程

启动器先从 NodeStone 官方源或镜像源下载 `latest.json`（约 500 KB），校验 minisign 签名和 `revision` 版本号后，清理本地缓存中已不在 `latest.assets.torrents` 与 `latest.assets.direct_file` 里的旧记录，再按 `latest.nsci` 指针从 `assets.direct_file` 取回入口索引文档，把其中的 `raw_kv` 映射写入本地 NSCI 缓存。

打包 Minecraft 资源时，服务端采用以下划分方式：

* **顶层版本清单（如 `version_manifest_v2.json`）**：放入 `assets.direct_file`（Key 为整文件 SHA-256），采用 `delivery.integrated` 内嵌直出，不生成 `.torrent` 种子；`integrated` 不带 `type`，容器语义决定它是文件本体。客户端请求时直接从 `latest.json` 解码并校验 SHA-256 后交付。
* **大版本全量包（如 `minecraft-1.20-full`、`minecraft-1.21-full`）**：按大版本将该系列所有小版本的 `<version>.json`、`<asset_index>.json`、`client.jar`、`libraries` 以及关联的 `assets/objects` 全部打包到一个 BitTorrent v2 种子中，放在 `assets.torrents`，以 InfoHash v2 为 Key。
* **种子可变与滚动更新**：对于仍在更新的大版本（例如 `1.21-full` 已包含 `1.21.1` 和 `1.21.2`，随后 Mojang 发布了 `1.21.3`），服务端会重新打包 `1.21-full` 种子并更新 `latest.json`。客户端拉取新 `latest.json` 时，只要把本地缓存中不在 `latest.assets.torrents`（及 `latest.assets.direct_file`）里的旧 Hash 删除即可。该策略的周期性回源成本尚未解决，见 [PENDING.md](PENDING.md) 的 P-1。
* **前置拉取版本 Manifest 约定**：入口索引文档的 `raw_kv`（经 `latest.nsci` 由 `assets.direct_file` 取回）仅收录 `version_manifest_v2.json`、各版本 `<version>.json` 及 `<asset_index>.json` 的 `NSFID -> Hash`。启动器在下载任意游戏版本的具体文件前，**必须先通过 SDK 请求一次该版本的 `<version>.json`（及 `<asset_index>.json`）**，由 SDK 自动拉取对应的大版本种子并将 `info["file tree"]` 中的子文件映射展开到本地缓存。

```
预配置 (provider.urls / namespace / minisign_keys)
 │
 ▼ 1. 拉取并校验 latest.json + minisign + revision
NSCL (latest.json)
 ├─ nsci                : sha256:<Hex>，指向入口索引文档
 ├─ assets.torrents     : InfoHash -> delivery (integrated / url / magnetic)
 └─ assets.direct_file  : SHA-256 -> delivery (integrated / url)
 │
 ▼ 2. 按 nsci 指针在 direct_file 中取回入口索引文档（校验整文件 SHA-256），再合并其 raw_kv
入口索引文档 (raw_kv: NSFID -> Hash，64-hex BT v2 InfoHash 或 direct_file 的整文件 SHA-256)
 │
 ▼ 3. 删除本地缓存中不在任一容器里的旧 Hash，写入 NSCI 缓存
本地 NSCI 缓存 (NSFID -> Target Hash)
 │
 ├─► 请求 version_manifest_v2.json (命中 direct_file)
 │    └─ 从 latest.json Base64 解码并校验 SHA-256，直接返回 DirectFile(local_path)
 │
 └─► 下载某个版本前，强制先请求该版本的 <version>.json / <asset_index>.json (命中大版本种子)
      └─ 首次拿到种子 (.nodestone/torrents/<infohash>.torrent) 后展开 file tree：
         提取 info.file tree 与 info.ns-schemes -> 拼出官方 URL -> Base64 编码为 NSFID
         批量写入本地 NSCI 缓存，后续请求 client.jar、libraries、assets 直接命中该种子
```

## 2. 最小实现（Minimal implementation）

### 1. 预配置常量

* `provider.namespace`（string）：命名空间（例如 Minecraft 本体为 `minecraft`）。
* `provider.urls`（list/string）：Provider 根地址列表，只写协议、主机（可含端口）和可选的路径前缀（如 `https://compass.nodest.one`），不含 `/v012/<namespace>/latest.json`；客户端去掉末尾 `/` 后追加 `/v012/<provider.namespace>/latest.json`。
* `provider.minisign_keys`（list/string）：minisign 公钥列表（Ed25519，例如 `RWSDsxUzF3dwx5sVM6sxlIE1S2HzTJtaOtEOSKQiX6ArWc7u3hcDcaTk`）。

### 2. NodeStone File ID（NSFID）的格式

`url:` NSFID 的输入必须先经过 **NCP-URL 规范化**（见[协议规范 §3.4](PROTOCOL_SPECIFICATION.md#34-url-规范化ncp-url)，严格于 RFC 3986 §6.2.2），再按 **RFC 4648** 进行标准 Base64 编码（UTF-8 字节流，保留末尾 `=` 填充，不换行）：

* **格式 1**：`url:<Base64(NCP-URL 规范化后的 URL)>`
  * **来源约束**：规范化后的 URL 必须由种子 `info["file tree"]` 的路径段重建（§3.4 规则 7），打包方不得直接对上游原始 URL 规范化后写入，避免上游预编码字符导致两端键不一致。
  * 例如 `https://piston-meta.mojang.com/mc/game/version_manifest_v2.json` 编码后为：
    `url:aHR0cHM6Ly9waXN0b24tbWV0YS5tb2phbmcuY29tL21jL2dhbWUvdmVyc2lvbl9tYW5pZmVzdF92Mi5qc29u`
* **格式 2**：`sha256:<64 位小写十六进制整文件 SHA-256>`。用于 `latest` 顶层的 `nsci` 指针，指向入口索引文档本身（该文档以同一 SHA-256 为 Key 存放在 `assets.direct_file`）。入口映射内部的 NSFID 仍为格式 1。

### 3. 获取与校验索引

1. **下载清单与签名**：从 `<provider.urls[i]>/v012/<provider.namespace>/latest.json` 下载清单文件；仅读取未经验证的顶层 `revision`（非负整数，最短十进制表示），再从同路径下载签名文件 `latest.json.<revision>.minisig`。
2. **签名校验（MUST）**：用预配置的 `provider.minisign_keys` 校验签名文件，算法为 minisign 的 **ED** 模式（Ed25519 签名 BLAKE2b-512 预哈希值；legacy `Ed` 默认拒绝）。必须同时校验 `global_sig`（覆盖 `trusted comment`）与签名里的 keynum，并核对 `trusted comment` 包含 `<provider.namespace>`；验签通过前不得信任清单的其它字段。签名缺失或校验失败即切换下一个源，不得降级为无签名解析。细节见[协议规范 §2](PROTOCOL_SPECIFICATION.md)。
3. **字段校验**：将 JSON 解析为 `latest`，检查以下三项：
   * `filetype` 为 `"nscl/v0.12"`。
   * `namespace` 与 `<provider.namespace>` 一致。
   * `revision` 大于或等于本地已缓存的 `revision`。
4. **淘汰过期种子并更新本地缓存**：
   * 对比本地缓存中的 `target_hash` 与 `latest.assets.torrents ∪ latest.assets.direct_file` 的 Key 集合，将不在并集中的记录从本地缓存表中全部删除（磁盘上的旧 `.torrent` 与直出文件可异步清理）。
   * 读取 `latest.nsci` 指针，按 §2 格式 2 定位 `assets.direct_file` 条目，取回入口索引文档并校验其整文件 SHA-256，再把其中的 `raw_kv` 写为 `NSFID -> Hash`（重复 Key 即更新 `target_hash`；若 Hash 变化，应清空旧的 `rel_path`/`orig_url`）。

5. **读取镜像表并展开变量**：读取顶层 `web_seed_mirrors`（缺省等价于空对象），按文件的 `subpath` 取最长 `from` 前缀匹配的唯一挂载项，对其 `to` 中每个基地址展开 `${VAR}` 并校验；同一文件得到的合法镜像 URL 去重后作为附加 WebSeed，官方源始终保留。挂载表语法见[协议规范 §3.5 镜像源挂载规则（NCP-Mirror）](PROTOCOL_SPECIFICATION.md)。

### 4. 从种子 `file tree` 还原 URL 与 WebSeed 下载

BitTorrent v2 种子的 InfoHash 是 `info` 字典的 SHA-256 值（64 位小写十六进制字符串），目录结构保存在 `info["file tree"]` 中。

在 NCP 种子中：
* **`info["file tree"]` 目录结构**：第一级目录固定为官方源主机名（DNS 名或 IPv4 点分十进制，小写；含非默认端口时为 `host:port`；IPv6 不能作为第一级主机名），后续各级目录与文件名为**百分号解码（Unescaped）后的原始 UTF-8 字符串**。
  > 注：不能将整个 URL 或文件名预先做百分号编码后作为扁平文件名存入种子，因为 BT 客户端发起 BEP-19 WebSeed 请求时会自动对文件路径执行一次 URL 路径转义（如 `libtorrent` 的 `escape_path`），预先编码会导致 `%` 被二次转义为 `%25`。
  > 注意区分两种编码：**WebSeed 传输层**的转义由引擎决定、输出小写、服务端会解码还原，无需与协议一致；**`url:` NSFID** 的输入必须按《协议规范》§3.4 的 NCP-URL 编码器（保留 `-._~!*()`、**大写** `%HH`）生成，跨实现逐字节统一。
* **`info["ns-schemes"]`**：官方源协议头列表（缺省为 `["https://"]`）。
* **NSCL 顶层 `web_seed_mirrors`**（可选）：上游资源源的镜像挂载表，按文件树第一级目录（`<host>` 或 `<host:port>`）建键，使用按 `subpath` 最长前缀匹配的 `from`/`to`/`note` 挂载项，不写进种子、不参与 InfoHash；缺少顶层 `web_seed_mirrors` 或其中该 host 键时可回退读取 `info["ns-mirrors"]` 的字符串前缀形态（legacy），打包端不写该字段。

1. **还原官方 URL 与生成 NSFID**：
   设文件在 `info["file tree"]` 中的路径段列表为 `[host[:port], seg_1, seg_2, ...]`，第一级无端口时即 `host`：
   * 相对路径 `rel_path` 为各级原始名称用 `/` 拼接（如 `libraries.minecraft.net/com/mojang/logging/1.1.1/logging-1.1.1.jar`）。
   * 读取协议列表 `schemes = torrent["info"].get("ns-schemes") or ["https://"]`。
   * 对除第一级目录 `host[:port]` 外的路径段按 NCP-URL 逐段编码（保留 `A-Za-z0-9 - _ . ~ ! * ( )`，其余大写 `%HH`），与 `scheme` 和第一级目录拼接得到官方源 `orig_url`。
   * 对 `orig_url`（使用 `ns-schemes` 的第一项协议头，每文件只产生一条 `NSFID`；其余项仅用于官方源 WebSeed）进行 Base64 编码得到 `url:<Base64>` 格式的 `NSFID`，写入本地 NSCI 缓存：`NSFID -> (target_hash, rel_path, orig_url)`。
2. **WebSeed 下载（普通 BT 客户端与 NodeStone SDK）**：
   * **普通 BT 客户端（Mojang 官方源 WebSeed，仅备用兼容）**：标准 BEP-19 客户端对多文件种子的拼接规则为 `<url-list><info.name>/<rel_path>`。当顶层 `url-list` 指向一个将 `/<info.name>/<host[:port]>/<subpath>` 307 重定向至 `https://<host[:port]>/<subpath>` 的无状态网关时，普通 BT 客户端无需修改即可直接从 Mojang 官方源进行 WebSeed 下载（`info["name"]` 在 NCP 中固定为大版本包标识符，不能靠它承载首层目录）。该 307 网关只是普通 BT 客户端的备用兼容路径（只支持官方源、无法表达镜像表、流量全走网关），NCP 客户端不得依赖；未部署时发布环节不注入 `url-list`（注入发生在策略产物之外，不参与确定性比对，见《确定性打包》）。
   * **NodeStone SDK（修改 BT 引擎 WebSeed 拼接层，同时支持 Mojang 与 BMCLAPI）**：在 `libtorrent` 等 BT 引擎的 WebSeed URL 构造处增加分支（详见《客户端推荐实现》第 4 节）：当检测到 `info["ns-schemes"]` 时，跳过 `info["name"]`，直接用 `ns-schemes` 拼接 `<scheme>://<host[:port]>/<encoded_path>` 作为官方源 WebSeed；同时读取 NSCL 顶层 `web_seed_mirrors`，按 `subpath` 取最长 `from` 匹配的挂载项、展开 `to` 中各基地址的 `${VAR}` 求出镜像 URL 作为额外 WebSeed（仅在该 host 键缺失时可回退读取 `info["ns-mirrors"]` 的字符串前缀形态），全部与官方源并发或回退下载。
   * **本地轻量 WebSeed 代理（备用）**：无法修改 BT 引擎时，可在本机回环地址启动一个小型 HTTP 服务并注入顶层 `url-list`，由代理解码路径后 307 到官方/镜像 URL（详见《客户端推荐实现》第 4.3 节）。它不是协议合规必需，会增加本地进程与端口成本。

```python
import base64
from urllib.parse import quote

def expand_filetree_to_nsci(torrent: dict, target_hash: str, nsci_cache: dict):
    info = torrent["info"]
    # parse_btv2_file_tree_segments 返回形如 [["libraries.minecraft.net", "com", "mojang", ...], ...] 的路径段列表
    path_segments_list = parse_btv2_file_tree_segments(info["file tree"])
    schemes = info.get("ns-schemes") or ["https://"]
    if isinstance(schemes, str):
        schemes = [schemes]

    for segments in path_segments_list:
        host = segments[0].strip().lower()
        rel_path = "/".join([host] + segments[1:])
        encoded_path = "/".join(quote(seg, safe="-._~!*()") for seg in segments[1:])
        raw_scheme = schemes[0]                                       # 只取第一项协议头
        clean = raw_scheme.strip().lower().rstrip(":/")
        scheme = f"{clean}://" if clean in ("http", "https") else "https://"
        orig_url = f"{scheme}{host}/{encoded_path}"
        b64 = base64.b64encode(orig_url.encode("utf-8")).decode("ascii")
        nsfid = f"url:{b64}"
        nsci_cache[nsfid] = (target_hash, rel_path, orig_url)        # 每文件一条 NSFID
```

### 5. 核心方法定义

`nsGetTorrent` 的返回值区分为以下两种联合类型（Tagged Union / Enum）：

* `DeliveryResult::Torrent(torrent_meta)`：目标为标准 BT v2 种子，返回已完成校验并展开 `file tree` 的种子元数据对象。
* `DeliveryResult::DirectFile(local_path)`：目标为 `assets.direct_file` 中的直出文件（内嵌载荷或 HTTP 直链），返回解码/下载并校验整文件 SHA-256 后的落盘路径。

**方法定义：**

* `nsGetTorrent(latest, target_hash, target_path=None) -> DeliveryResult`：按 `target_hash` 所属容器获取种子或直出文件。
  1. **解析容器**：
     * 若 `target_hash` 同时在 `assets.torrents` 与 `assets.direct_file` 中，返回 `E_HASH_CONFLICT`（清单无效）。
     * 命中 `assets.torrents`：进入种子路径（步骤 2）。
     * 命中 `assets.direct_file`：进入直出文件路径（步骤 4）。
     * 都未命中：若内存中尚无 `latest` 或已过期，刷新一次 `latest.json` 后重试；仍未命中返回 `E_NOT_FOUND`。
  2. **种子路径**：检查本地 `.nodestone/torrents/<target_hash>.torrent`，若文件存在、InfoHash v2 校验通过且已在本地 `torrents_state` 表中标记 `is_expanded == 1`，直接返回 `DeliveryResult::Torrent(torrent_meta)`。否则按顺序检查 `latest.assets.torrents[target_hash].delivery`：
     * `delivery.integrated`：Base64 解码 `integrated.payload` 得到 `.torrent` 内容（该容器下的 `integrated` 没有 `type` 字段），校验 InfoHash v2 等于 `target_hash` 后保存到 `.nodestone/torrents/<target_hash>.torrent`，按步骤 3 展开 `file tree` 后返回 `DeliveryResult::Torrent(torrent_meta)`。
     * `delivery.url`：通过 HTTP(S) 下载 `.torrent` 文件，校验 InfoHash v2 后保存并展开，返回 `DeliveryResult::Torrent(torrent_meta)`。
     * `delivery.magnetic`：通过磁力链接（`xt=urn:btmh:1220<target_hash>&tr=...`）拉取种子并校验，按步骤 3 展开 `file tree` 后返回 `DeliveryResult::Torrent(torrent_meta)`。支持该字段的客户端需启用 BEP-5 (DHT)、BEP-11 (PEX)、BEP-14 (LSD) 并实现 BEP-52 的 `hash request` / `hashes` 消息以拉取 `piece layers`。
  3. **首次获取到 `Torrent` 类型种子时**，按第 4 节规则遍历 `info["file tree"]` 还原出 `orig_url` 和 `NSFID`，与 `torrents_state.is_expanded = 1` 在同一数据库事务内写入本地缓存后再返回 `DeliveryResult::Torrent(torrent_meta)`。
  4. **直出文件路径**：先查本地 `.nodestone/files/<target_hash>`，若存在且哈希记录匹配，直接返回 `DeliveryResult::DirectFile(local_path)`。否则按顺序检查 `latest.assets.direct_file[target_hash].delivery`：
     * `delivery.integrated`：Base64 解码 `integrated.payload` 得到文件本体（该容器下的 `integrated` 没有 `type` 字段），校验整文件 SHA-256 等于 `target_hash` 后原子写入 `.nodestone/files/<target_hash>`，返回 `DeliveryResult::DirectFile(local_path)`。
     * `delivery.url`：通过 HTTP(S) 下载文件（允许 URL 带 Query String 或短期签名参数），校验整文件 SHA-256 等于 `target_hash` 后原子写入并返回；遇到 401/403/404/410 时刷新一次 `latest.json`（签名 URL 可能已轮换）后重试一次，仍失败返回 `E_NOT_FOUND` 或 `E_INTEGRITY`。
     * `assets.direct_file` 不支持 `delivery.magnetic`。

* `nsGetFile(aNSFID, target_path=None) -> LocalFilePath`：获取单个文件。
  1. **解析输入**：若输入以 `url:` 开头，直接使用；否则把输入当作 URL，按 NCP-URL 规范化后生成 `url:<Base64>`，规范化失败（带 Query/Fragment、`%2F`、非法 UTF-8 等）返回 `E_URL_NOT_CANONICALIZABLE`，由调用方回退 HTTPS 直连或改用其它入口。
  2. 在本地 `nsci_cache` 中查找 `NSFID` 对应的 `(target_hash, rel_path, orig_url)`。若未查到，按《客户端推荐实现》第 3 节刷新 `latest.json` 后重查。
  3. 调用 `res = nsGetTorrent(latest, target_hash, target_path=target_path)`：
     * 若 `res` 为 `DeliveryResult::DirectFile(local_path)`，直接返回 `local_path`。
     * 若 `res` 为 `DeliveryResult::Torrent(torrent_meta)`，进入步骤 4。
  4. 从 `nsci_cache` 取出 `aNSFID` 对应的 `rel_path`（若 `aNSFID` 是首次请求的 `<version>.json` 入口文件，步骤 3 展开种子后 `rel_path` 已写入 `nsci_cache`），交由 BT 引擎通过 P2P 及 WebSeed 下载对应文件，完成后返回本地路径。

## 3. 文档索引

* [协议规范](PROTOCOL_SPECIFICATION.md)：`nsci` 与 `torrents`/`direct_file` 分离设计、`latest.json` 字段表与 ED minisign 签名要求、BT v2 种子结构与完整示例
* [概览与最小实现](OVERVIEW.md)：本文档，术语、整体流程、预配置、NSFID 编码与最小可用实现
* [客户端推荐实现](minecraft/CLIENT_RECOMMENDED_IMPLEMENTATION.md)：调用约定、批量下载调度、WebSeed 引擎适配与本地缓存清理
* [服务端推荐实现](minecraft/SERVER_RECOMMENDED_IMPLEMENTATION.md)：大版本打包策略、Packer 打包规范、WebSeed 字段配置与 NSCL 发布流程
* [确定性打包](DETERMINISTIC_PACKAGING.md)：`ncp-pack-policy/1` 字节级可复现打包规范
* [命名空间与 ModLoader](NAMESPACES.md)：命名空间划分、ModLoader 热门种子粒度与长尾交付
* [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md)：实测可用的镜像源与挂载表配置
* [待解决问题](PENDING.md)：可变大版本种子的 churn 成本等已知未解问题
* [变更日志](../CHANGELOG.md)：各版本变更要点
