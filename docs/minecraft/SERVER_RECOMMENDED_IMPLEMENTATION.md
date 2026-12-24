# NodeStone Compass Protocol (NCP) — 服务端推荐实现 (v0.12.0（草案）)

本文档说明服务端打包（Packer）、大版本可变种子组织策略、WebSeed 字段（`info["ns-schemes"]` 与 NSCL 顶层 `web_seed_mirrors`）写入规范以及 NSCL（`latest.json`）清单构建发布流程。

## 1. 资源分类与打包策略

服务端在构建 `minecraft` 命名空间的分发索引时，将资源划分为「顶层单文件清单」与「大版本全量种子」两类：

### 1. 顶层单文件清单（放入 `assets.direct_file` 内嵌直出）

* **适用对象**：URL 固定、内容随版本发布高频更新、且自身不需要展开下游子文件映射的顶层入口文件（如 Mojang 的 `version_manifest_v2.json`）。
* **打包方式**：
  1. 在 `assets.direct_file` 下以该文件本体的 64 位小写十六进制整体 SHA-256 为 Key 建立条目，`delivery.integrated`（不带 `type`，容器语义决定它是文件本体）将文件 Base64 编码后内嵌在 `latest.json` 中，不为其生成 `.torrent` 种子。
  2. 入口索引文档的 `raw_kv` 中以 `url:<Base64>` 把该文件的固定 URL 映射到它的整文件 SHA-256（即该条目在 `assets.direct_file` 中的 Key）。
  3. 任何需要通过种子 `info["file tree"]` 展开下游子文件映射的入口文件（如 `<version>.json`、`<asset_index>.json`），不能放入 `assets.direct_file`，应打入对应的大版本 BT v2 种子（`assets.torrents`）中。

### 2. 大版本全量种子（如 `minecraft-1.20-full`、`minecraft-1.21-full`）与可变更新

同一大版本（如 `1.20.x` 或 `1.21.x`）下的各个小版本之间共享绝大多数 `libraries` 和 `assets/objects`。为提高同一大版本玩家群体的 P2P 做种共享率并简化分包结构，服务端按**大版本**将所有文件打包到一个全量 **BitTorrent v2（BEP-52）** 种子中：

* **打包范围（`minecraft-<major>-full`）**：
  * 包含该大版本下所有已发布小版本（例如 `1.21`、`1.21.1`、`1.21.2`、`1.21.3`、`1.21.4` 等）的 `<version>.json`、`<asset_index>.json`、`client.jar`、全部依赖的 `libraries` 以及全部关联的 `assets/objects` 资源文件。
  * 在入口索引文档的 `raw_kv` 中，将该大版本下所有小版本的 `<version>.json` 和 `<asset_index>.json` 的 `NSFID` 均指向该大版本全量种子的 InfoHash v2。
* **仍在更新的大版本种子可变机制**：
  * 对于已停止更新的历史大版本（如 `1.12-full`、`1.20-full`），种子内容与 InfoHash v2 保持固定。
  * 对于仍在更新的大版本（例如 `minecraft-1.21-full` 原本包含 `1.21.1` 和 `1.21.2`，随后 Mojang 发布了 `1.21.3`）：
    1. 服务端将 `1.21.3` 新增或变更的 `<version>.json`、`<asset_index>.json`、`client.jar`、`libraries`、`assets/objects` 并入 `1.21` 大版本目录树，重新生成新的 `minecraft-1.21-full` 种子（得到新的 InfoHash v2 `infohash_new`）；
    2. 在新发布的 `latest.json` 中，将 `1.21.1`、`1.21.2`、`1.21.3` 等所有归属 `1.21` 大版本的入口 manifest（`<version>.json` 与 `<asset_index>.json`）在入口索引文档的 `raw_kv` 中统一指向 `infohash_new`；
    3. 从 `latest.assets.torrents` 中移除已被替代的旧种子 `infohash_old`，只保留 `infohash_new`。客户端拉取新 `latest.json` 时会自动识别并清除本地缓存中不在 `assets.torrents` 里的 `infohash_old`。

## 2. BT v2 种子打包规范（Packer 规范）

服务端打包器（NodeStone Packer）生成 `.torrent` 文件时，须遵循以下规范：

1. **BitTorrent v2（BEP-52）基础格式**：
   * `info["meta version"]` 设为整数 `2`（`i2e`）。
   * `info["name"]` 设为大版本包标识符（如 `minecraft-1.20-full`、`minecraft-1.21-full`），不含路径分隔符 `/`。
   * `info["piece length"]` 必须为 2 的幂且不小于 `16384`（BEP-52 硬性约束）；NCP 推荐取 **`65536`（64 KiB）**，但不强制，可按种子规模选用其它合规取值（见《协议规范》§3.1 与 [PENDING.md](../PENDING.md) 的 P-5）。
   * 种子顶层字典必须包含 `piece layers` 字典（即使所有文件均小于或等于 `piece length`，也须写入空字典 `12:piece layersde`）。
   * 种子唯一标识（`infohash`，即 BT v2 InfoHash）为 Bencode 编码后 `info` 字典的 SHA-256 值（64 位小写十六进制字符串）。
   * Bencode 字典的所有 Key 按原始字节序（Lexicographical Order）排序。
2. **`info["file tree"]` 目录结构**：
   * 文件在 `info["file tree"]` 中的**第一级目录固定为官方源经 NCP-URL 规范化（见《协议规范》§3.4）后的主机名（DNS 名或 IPv4，小写），含非默认端口时写作 `host:port`**。IPv6 字面量不能作为第一级主机名，不能放入种子文件树；`host:port` 的 `:` 在 Windows 等文件系统上不可移植，协议不禁止，以种子分发时由实现评估。
   * **后续各级目录与文件名存储百分号解码（Unescaped）后的原始 UTF-8 字符串**（不能将完整 URL 或百分号编码后的文件名直接作为扁平文件名写入，否则 BT 客户端发起 WebSeed 请求时会对 `%` 执行二次转义）。
   * 示例 1：`https://piston-meta.mojang.com/v1/packages/17c54eb33b5d4a8f9c04eb1234567890abcdef01/1.21.4.json`
     在 `file tree` 中的层级为：`piston-meta.mojang.com` -> `v1` -> `packages` -> `17c54eb33b5d4a8f9c04eb1234567890abcdef01` -> `1.21.4.json`。
   * 示例 2：`https://libraries.minecraft.net/com/mojang/logging/1.1.1/logging-1.1.1.jar`
     在 `file tree` 中的层级为：`libraries.minecraft.net` -> `com` -> `mojang` -> `logging` -> `1.1.1` -> `logging-1.1.1.jar`。
   * 示例 3：`https://resources.download.minecraft.net/ab/ab1234567890abcdef1234567890abcdef123456`
     在 `file tree` 中的层级为：`resources.download.minecraft.net` -> `ab` -> `ab1234567890abcdef1234567890abcdef123456`。
3. **WebSeed 信息写入规范（`info["ns-schemes"]`、NSCL 顶层 `web_seed_mirrors` 与 `url-list`）**：
   * **`info["ns-schemes"]`**：在 `info` 字典内写入官方源协议头列表（如 `["https://"]`）。
   * **镜像表写在 NSCL 的 `web_seed_mirrors`**：镜像挂载表是 NSCL 顶层字段，按 `file tree` 第一级目录（`host` 或 `host:port`）建键，值为挂载项列表；每项含可选 `from`（默认 `""`）、必填 `to` 字符串数组（可为空数组，表示明确不镜像）和可选 `note`。对每个文件按 `subpath` 取最长匹配 `from` 的唯一挂载项，剥离 `from` 后将 `to` 中各基地址展开变量并拼成镜像 WebSeed URL；同一 host 内 `from` 不得重复。种子内不写 `ns-mirrors`，镜像表不参与 InfoHash。挂载表语法见[协议规范](../PROTOCOL_SPECIFICATION.md)（§3.5 镜像源挂载规则（NCP-Mirror）），实测可用的镜像配置见[推荐镜像源](../mirrors/RECOMMENDED_MIRRORS.md)。
   * **顶层 `url-list`（可选，仅备用兼容）**：若服务端部署了将 `/<info.name>/<host[:port]>/<subpath>` 307 重定向至 `https://<host[:port]>/<subpath>` 的无状态 WebSeed 端点（如 `https://webseed.nodest.one/`），由发布环节在策略产物之外注入种子顶层 `url-list`（打包器不写该字段，见《确定性打包》），使未集成 NCP 引擎补丁的普通 BT 客户端也能直接从 Mojang 官方源下载。该端点只是普通 BT 客户端的备用兼容路径（流量全走网关、只支持官方源、无法表达镜像表），NCP 客户端不依赖它；若未部署该端点，则不注入 `url-list`。
4. **Tracker、`.torrent` 直链与做种节点（Seeder）部署**：
   * 种子顶层写入 `announce` 及 `announce-list`（填入官方或镜像源的 Tracker 地址）。
   * 服务端将完整 `.torrent` 文件发布至 CDN 并在 `delivery.url` 中提供直链，同时在发布前确保 Seeder 节点已挂载该完整种子（含 `piece layers`）并处于做种状态。

## 3. URL 规范化与 NSFID 生成

服务端在生成入口索引文档 `raw_kv` 中的 `NSFID` 时，须与客户端及 `info["file tree"]` 还原逻辑保持一致：

1. **先写 `info["file tree"]`，再从文件树重建 URL**（《协议规范》§3.4 规则 7）。上游原始 URL 仅用于决定文件树的路径段（逐段百分号解码后的原始 UTF-8）与 `ns-schemes`，不得直接对它做规范化后作为 NSFID 输入；否则上游预编码的非 unreserved 字符（如 `%2C`、`%2B`）会使服务端与客户端算出不同的键。
2. 遍历已写入的 `info["file tree"]`，对每个文件取路径段 `[host, seg_1, seg_2, ...]`：第一级 `host` 不编码，其余各级按 NCP-URL 规则 3 逐段编码（保留 `A-Za-z0-9 - _ . ~ ! * ( )`，其余**大写** `%HH`），段间以字面 `/` 连接，再与 `ns-schemes` 中的协议头拼接为 `orig_url`。编码器必须与客户端逐字节一致，**不要**调用 `libtorrent` 的 `escape_path`（它输出小写 `%hh`，Base64 后会成为不同的键）。
3. 将 `orig_url` 按 **RFC 4648** 进行标准 Base64 编码（UTF-8 字节流，保留末尾 `=` 填充，不换行），加上 `url:` 前缀得到 `NSFID`。
4. 无法表示为 `url:` NSFID（带 Query/Fragment、IPv6、`%2F` 等）的资源，其投递方式由打包方选择（种子或 `assets.direct_file` 直出）。

参考实现（与《概览与最小实现》§2.4 的客户端展开函数为同一段逻辑，服务端与客户端应共用同一份编码器实现）：

```python
import base64
from urllib.parse import quote

def nsfid_from_file_tree(info: dict, segments: list[str]) -> tuple[str, str]:
    """segments = [host, seg_1, seg_2, ...]，取自 info["file tree"] 的原始路径段。"""
    host = segments[0].strip().lower()
    encoded_path = "/".join(quote(seg, safe="-._~!*()") for seg in segments[1:])
    schemes = info.get("ns-schemes") or ["https://"]
    if isinstance(schemes, str):
        schemes = [schemes]
    raw_scheme = schemes[0]
    clean = raw_scheme.strip().lower().rstrip(":/")
    scheme = f"{clean}://" if clean in ("http", "https") else "https://"
    orig_url = f"{scheme}{host}/{encoded_path}"
    b64 = base64.b64encode(orig_url.encode("utf-8")).decode("ascii")
    return f"url:{b64}", orig_url
```

**回归自测**：打包完成后，用客户端同款的「遍历 `file tree` → 重建 `orig_url` → Base64」流程重新生成全部 NSFID，与写入 `raw_kv` 的键逐一比对，必须完全相等；路径含 `! * ( )`、`+`、空格、非 ASCII 字符的用例应纳入测试集。

## 4. NSCL（`latest.json`）构建与发布流程

每次服务端检测到上游资源更新（例如 Mojang 发布新小版本，导致 `version_manifest_v2.json` 更新并重新打包了对应大版本的 `minecraft-<major>-full` 种子）时，按以下流程构建并发布 `latest.json`：

1. **组装 `assets`（`assets.torrents` 与 `assets.direct_file` 两个容器）**：
   * **`assets.direct_file`**：为 `version_manifest_v2.json` 计算文件整体 SHA-256，以该 SHA-256 为 Key 写入 `delivery.integrated`（`"payload"` 为文件 Base64，不带 `type`）。
   * **`assets.torrents`**：为当前有效的大版本全量种子写入 `delivery.url`（`.torrent` 文件的 CDN/镜像直链列表）和 `delivery.magnetic`（格式为 `magnet:?xt=urn:btmh:1220<infohash>&dn=<url-encoded-name>&tr=<url-encoded-tracker>`，包含至少一个 `&tr=` 参数）。
   * 移除已被新大版本种子替代的旧种子 Hash。
2. **组装入口索引文档与 `nsci` 指针**：
   * 生成入口索引文档 `{ "raw_kv": { "NSFID": "Hash", ... } }`，收录顶层清单（`version_manifest_v2.json`）、各版本 `<version>.json` 及 `<asset_index>.json` 的 `NSFID -> Hash` 映射；该文档即映射层，必要时可外置而不改动 NSCL 顶层结构。
   * 对索引文档做紧凑 JSON 序列化，计算其整文件 SHA-256，以该 SHA-256 为 Key 在 `assets.direct_file` 中写入 `delivery`（内嵌 `integrated` 或带签名参数的 `url` 皆可），并把 `latest.json` 顶层 `nsci` 设为 `sha256:<该 SHA-256>`。
   * 由于索引文档与 `assets.direct_file` 的内嵌载荷计入清单体积，`latest.json` 体积预算约 500 KB，服务端应控制在此量级以内。
3. **递增 `revision` 与填写元数据**：
   * `filetype` 设为 `"nscl/v0.12"`。
   * `namespace` 设为当前命名空间（如 `"minecraft"`）。
   * `revision` 为非负整数、使用最短十进制表示（JSON 数字自然满足），在上一版已发布清单的基础上单调递增。
   * 填写构建节点标识 `generatedBy` 与 UTC 时间戳 `generateDate`（ISO 8601 格式）。
4. **minisign 签名与发布**：
   * 使用服务端私钥对生成的 `latest.json` 进行 minisign 签名，生成同路径的 `latest.json.<revision>.minisig`（`<revision>` 取清单顶层 `revision` 的最短十进制表示）。**必须使用 ED 模式**（`minisign -S -H`，即 Ed25519 签名 BLAKE2b-512 预哈希值；legacy `Ed` 模式客户端默认拒绝）。`trusted comment` 必须包含 `<namespace>`，推荐完整格式为 `namespace:<namespace> revision:<revision> date:<generateDate>`，该注释由独立的 `global_sig` 保护；客户端校验 `global_sig` 并检查其中包含命名空间。
   * 先将新增或更新的 `.torrent` 文件同步至对象存储/CDN 并通知 Seeder 挂载做种，确认可访问后，将签名文件 `latest.json.<revision>.minisig` 与 `latest.json` 发布到 `/v012/<namespace>/` 路径下（并在后台清理服务端已淘汰的旧 `.torrent` 做种任务）。服务端必须保证当前最新 `latest.json` 的 `revision` 对应的签名文件可获取；历史签名文件的保留与清单发布次序由实现自行决定。

## 5. 确定性打包

打包器遵循策略标识 `ncp-pack-policy/1`：给定同一份上游输入集合与同一份策略配置（含 `piece length` 等策略参数），任意实现、任意时间、任意机器产出的 `.torrent` 字节完全相同，InfoHash 自然相同。要点包括 Bencode 字典按原始字节排序、整数无前导零、`piece length` 由策略参数给出（推荐 65536，不强制）、禁止 `creation date` 等自由字段、打包器不写顶层 `url-list`（发布环节在策略产物之外的注入不属于策略产物）。打包器需提供 `--print-infohash` 与 `--verify`，跨实现用同一 fixture 与同一策略参数比对 InfoHash 与 `.torrent` SHA-256；规范全文见[确定性打包](../DETERMINISTIC_PACKAGING.md)。

## 6. ModLoader 命名空间

命名空间在 `minecraft` 之外还包括 `modloader_fabric`、`modloader_forge`、`modloader_neoforge`（命名约定 `modloader_<loader>`）。一个 `latest.json` 只服务一个命名空间，每个命名空间一个 Provider，共用一个 Client；ModLoader 按单版本粒度打包为 `fabric-<mc>-<loader>`、`forge-<mc>-<ver>`、`neoforge-<mc>-<ver>` 并只做热门，种子之间不去重（含同一命名空间的不同种子之间），长尾版本不做种子。打包粒度与发布策略见[命名空间](../NAMESPACES.md)。
