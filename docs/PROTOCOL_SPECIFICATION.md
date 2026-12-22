# NodeStone Compass Protocol (NCP) — 协议详细定义 v0.12.0（草案）

## 1. 为什么把 `nsci` 与 `assets` 分开？

在 `latest.json`（NSCL）中，顶层 `nsci` 只是指向入口索引文档的指针（`sha256:<Hex>`），真正的 `NSFID -> Hash` 入口映射位于该索引文档的 `raw_kv` 中，索引文档本身则作为一条 `assets.direct_file` 条目投递；`assets` 下的两个容器分别保存 `InfoHash -> delivery`（`assets.torrents`）与 `整文件 SHA-256 -> delivery`（`assets.direct_file`）。这样拆分为索引层与投递层，主要有四个原因：

1. **避免冗余**：`delivery` 包含下载地址或内嵌载荷，体积较大；而在大版本合包策略下（例如 `1.21.1`、`1.21.2`、`1.21.3` 等小版本的 `<version>.json` 与 `<asset_index>.json` 均指向同一个 `minecraft-1.21-full` 种子），`NSFID -> Hash` 映射里有大量条目指向同一个种子 Hash。若把映射内联在 `latest.json` 中，这份映射会随每次 `revision` 变化而被整份重新传输；外置为一张 `sha256:` 寻址的索引文档后，`latest.json` 只剩一个指针与一份 `delivery`，映射内容不变时其 SHA-256 不变、可被 CDN 与客户端按内容缓存复用，`latest.json` 本身的体积也不再随入口数量增长。
2. **哈希唯一与校验**：以目标 Hash（BT v2 InfoHash，或 `direct_file` 的整文件 SHA-256）作为关联 Key，具备唯一性和自校验能力。
3. **简化本地缓存与淘汰清理**：本地种子按 `.nodestone/torrents/<InfoHash>.torrent` 存放。每次拉取新 `latest.json` 时，客户端只需对比本地缓存中的 `target_hash` 是否仍在 `assets.torrents ∪ assets.direct_file` 的 Key 集合中，即可删除已淘汰的可变种子与直出文件缓存记录。
4. **支持多镜像源差异化投递**：NodeStone Compass 允许多个镜像源提供服务。同一个种子在不同镜像源里的 InfoHash 完全一致，但各自的 `delivery`（如种子下载 URL 或是否内嵌）可根据源自身情况配置。

## 2. NSCL（latest.json）字段说明

`latest.json` 的顶层及嵌套字段定义如下：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `filetype` | `string` | 是 | 固定为 `"nscl/v0.12"`。 |
| `namespace` | `string` | 是 | 命名空间，须与客户端预配置的 `<provider.namespace>` 一致（如 `"minecraft"`）。 |
| `revision` | `integer` | 是 | 单调递增的修订号。客户端不接受比本地已缓存版本更小的 `revision`。 |
| `generatedBy` | `string` | 是 | 生成该清单的节点标识，格式为 `<worker>`（如 `"compass-worker-hk-01"`）。 |
| `generateDate` | `string` | 是 | 生成时间，采用 ISO 8601 UTC 格式（如 `"2026-11-28T14:00:00Z"`）。 |
| `web_seed_mirrors` | `dict<string, list<rule>>` | 否 | 上游资源源镜像表，见 §3.5；不写入种子，不参与 InfoHash。 |
| `nsci` | `string` | 是 | 指向入口索引文档的 NSFID，格式为 `sha256:<64 位小写十六进制整文件 SHA-256>`。该文档是 `assets.direct_file` 中以同一 SHA-256 为 Key 的条目，其内容为 `{ "raw_kv": { "NSFID": "Hash", ... } }`。入口映射不再内联在 `latest.json` 里，按需外置。 |
| `nsci` 文档的 `raw_kv` | `object` | 是 | `NSFID -> Hash` 入口映射字典。Key 为 `url:<Base64>`（编码前遵循 **NCP-URL 规范化**，见 §3.4（NCP-URL），再按 **RFC 4648** Base64 编码）；Value 为该文件的实际内容标识，即 64 位小写十六进制 BT v2 InfoHash（对应 `assets.torrents`）或整文件 SHA-256（对应 `assets.direct_file`）。 |
| `assets.torrents` | `object` | 是 | `InfoHash -> { delivery }` 字典，描述当前有效 BT v2 种子的获取方式。客户端每次拉取 `latest.json` 时，应将本地缓存中不在 `assets.torrents ∪ assets.direct_file` 里的旧 `target_hash` 记录删除。 |
| `assets.direct_file` | `object` | 是 | `整文件 SHA-256 -> { delivery }` 字典，描述直出单文件（内嵌或 HTTP 直链）的获取方式。**该字段必须存在**（`nsci` 指向的入口索引文档就存放在这里），没有其它直出文件时写空对象 `{}`。Key 为该文件本体的 64 位小写十六进制整体 SHA-256。不支持 `delivery.magnetic`。同一 Hash 不得同时出现在 `assets.torrents` 与 `assets.direct_file` 中（同时出现视为清单无效）。 |
| `delivery.integrated` | `object` | 否 | 内嵌载荷：`{ "payload": "<Base64>" }`。不带 `type` 字段，**由所在容器决定载荷类型**：位于 `assets.torrents` 时 `payload` 为 `.torrent` 文件内容；位于 `assets.direct_file` 时 `payload` 为文件本体。`assets.direct_file` 的 `integrated` 仅用于无下游子文件依赖的独立单文件（如 `version_manifest_v2.json`），不用于需要通过 `file tree` 展开子文件映射的入口资源（如 `<version>.json` 或 `<asset_index>.json`）。 |
| `delivery.url` | `list<string>` | 否 | 下载地址列表。位于 `assets.torrents` 时为 `.torrent` 种子文件的 HTTP(S) 直链；位于 `assets.direct_file` 时为文件本体的 HTTP(S) 直链（允许携带 Query String 或短期签名参数，客户端下载后必须校验整文件 SHA-256，遇 401/403/404/410 刷新 `latest.json` 后重试一次）。服务端应优先为标准 BT v2 种子提供 `delivery.url`，使客户端能直接获取包含完整 `piece layers` 的 `.torrent` 文件，在无 P2P Peer 时仅靠 WebSeed 也能完成大于 16 KiB 文件的分块校验。支持 `${VAR}` 变量，见 §2.x URL 变量。 |
| `delivery.magnetic` | `string` | 否 | BT v2 磁力链接（`magnet:?xt=urn:btmh:1220<64-hex>&dn=<name>&tr=<tracker_url>...`），应包含至少一个 `&tr=`（Tracker）参数。仅用于 `assets.torrents`；使用磁力链接的客户端需启用 BEP-5 (DHT)、BEP-11 (PEX)、BEP-14 (LSD) 并实现 BEP-52 `hash request` 扩展。 |

### 2.x URL 变量

`delivery.url` 的每个字符串，以及 `web_seed_mirrors` 规则的 `url`/`replace` 字段，都可包含 `${NAME}` 形式的变量占位符。语法为 `${NAME}`，其中 `NAME = [A-Z][A-Z0-9_]*`；`$$` 表示字面 `$`。客户端在请求前必须完成展开与校验。

内建变量：

| 变量 | 取值 |
| :--- | :--- |
| `${PROVIDER_URL}` | 客户端实际使用的 provider 地址，去掉末尾 `/`。 |
| `${MANIFEST_URL}` | `latest.json` 所在目录的绝对 URL，即取到结果的 URL 去掉末尾 `/latest.json`。 |
| `${NAMESPACE}` | `latest.namespace`。 |
| `${REVISION}` | `latest.revision` 的十进制文本。 |
| `${HASH}` | 该条目的容器 Key（`assets.torrents` 的 InfoHash，`assets.direct_file` 的 64 位 SHA-256）。 |

展开规则：

1. 未知变量名 → 该 URL 必须被丢弃，不得请求。
2. 展开后必须重新校验：绝对 `http(s)`、无 userinfo；`${HASH}` 必须满足 `^[0-9a-f]{64}$`。
3. 标准布局下 `${MANIFEST_URL}` 等于 `${PROVIDER_URL}/v012/${NAMESPACE}`。推荐用 `${MANIFEST_URL}` 组织种子直链：`"${MANIFEST_URL}/torrents/${HASH}.torrent"`。用途：第三方镜像站只需同步 `latest.json` 即可自建服务，种子直链由 `${MANIFEST_URL}` 自动指向本站目录，无需逐种子改写地址。

**`nsci` 指针与索引文档的解析流程**（所有投递方式统一走这一条路径）：

1. 读取 `latest.nsci`，取其中的 64 位十六进制 SHA-256，在 `assets.direct_file` 中按该 Key 找到对应条目；
2. 按该条目的 `delivery` 取回索引文档：`integrated` 时从 `latest.json` 内嵌的 `payload` Base64 解码，`url` 时从直链下载；两种方式都必须校验整文件 SHA-256 等于 Step 1 的 Key；
3. 将索引文档按 JSON 解析，其 `raw_kv` 即 `NSFID -> Hash` 入口映射，写入本地 NSCI 缓存。

因此索引文档是可外置、可换投递方式的：`latest.json` 只保留一个指针与一份 `delivery` 描述，映射本身放进 `direct_file` 容器（内嵌或带 Query/签名的直链皆可），后续新增投递方式或调整映射体积时不必改动 NSCL 的顶层结构。

**清单签名（ED minisign，客户端 MUST 支持）**：

1. 服务端必须为每个 `latest.json` 在同路径发布签名文件 `latest.json.<revision>.minisig`，其中 `<revision>` 是该清单顶层 `revision` 的十进制值（例如 `latest.json.7.minisig`）。同一 `revision` 的签名文件一经发布不得覆盖或删除；服务端必须先发布签名文件，再原子更新 `latest.json`。客户端只可从**未经验证**的清单字节中读取顶层 `revision`（必须为正整数）来定位签名文件，验签通过前不得信任清单的任何其它字段；签名缺失、无法校验或校验失败时，该源作废，直接切换下一个源，**不得**降级为无签名解析。
2. 签名算法为 minisign 的 **ED** 模式：Ed25519 签名，签名对象是文件的 **BLAKE2b-512 预哈希值**（对应 minisign 的 `SIGALG_HASHED = "ED"`）。客户端 **MUST** 支持该模式；`Ed`（legacy，直接对整文件签名）为可选兼容，默认应拒绝（等价于 `minisign -V -H`）。
3. 签名文件为 4 行文本：`untrusted comment: <任意文本>`、`base64(<SigStruct>)`、`trusted comment: <任意文本>`、`base64(<global_sig>)`。`SigStruct` 为 74 字节：2 字节算法标识（`ED`）、8 字节 keynum、64 字节 Ed25519 签名；`global_sig` 为 64 字节 Ed25519 签名，签名对象为 `SigStruct 的签名部分 ‖ trusted comment 字节`。
4. 客户端必须校验 `SigStruct` 中的 keynum 与预配置公钥（`provider.minisign_keys`，格式为 2 行：`untrusted comment:` 行 + `base64(2 字节 "Ed" ‖ 8 字节 keynum ‖ 32 字节公钥)`）中的某个 keynum 一致，并用该公钥验证签名；**必须同时验证 `global_sig`**，否则 `trusted comment` 可被任意篡改。
5. `trusted comment` 必须包含 `<provider.namespace>`，用于防止跨命名空间的清单重放。推荐格式见《服务端推荐实现》第 4 节。

## 3. 种子打包与底层协议规范

### 3.1 BitTorrent v2（BEP-52）、节点发现与 `hash request`

* NCP 种子采用 **BitTorrent v2（BEP-52）** 格式，种子 Hash（InfoHash v2）为 Bencode 编码后 `info` 字典的 SHA-256 值（64 位小写十六进制字符串），种子顶层字典包含符合 BEP-52 规范的 `piece layers` 字典。
* **`piece length`**：必须为 **2 的幂且不小于 16384（16 KiB）**（BEP-52 硬性约束，不满足的种子不合法，客户端应拒绝解析）。NCP 推荐统一取 **`65536`（64 KiB）**：`piece layers` 的体积约为种子总大小 ÷ `piece length` × 32 字节，64 KiB 已把 1.2 GB 级大版本种子的 `piece layers` 压到可忽略的量级（约 585 KiB），再放大只会让单文件下载的 piece 对齐浪费变多，实测为最优取值。取舍背景见 [PENDING.md](PENDING.md) 的 P-5。
* **节点发现**：客户端底层 BT 引擎需启用 **BEP-5（DHT）**、**BEP-11（Peer Exchange, PEX）** 和 **BEP-14（Local Service Discovery, LSD）**。
* **磁力链接（`delivery.magnetic`）与 `delivery.url`**：
  1. 服务端生成的 `delivery.magnetic` 包含至少一个 `&tr=<url-encoded-tracker>` 参数。
  2. BEP-9（`ut_metadata`）扩展仅从 Peer 拉取 `info` 字典，不包含顶层的 `piece layers`。而 BT v2 中大于 16 KiB（且大于 `piece length`）的文件依赖 `piece layers` 校验分块（HTTP WebSeed 不响应 BEP-52 的 `hash request`）。因此服务端应同时提供 `delivery.url`（完整 `.torrent` 文件）与 `delivery.magnetic`，客户端优先通过 `delivery.url` 拉取 `.torrent`；使用 `delivery.magnetic` 的客户端需实现 BEP-52 `hash request` / `hashes` 扩展消息。

### 3.2 种子目录结构（`info["file tree"]`）

无论是单文件种子还是跨多个官方域名的多文件大版本种子，文件在 `info["file tree"]` 中的路径层级规定如下：

* **第一级目录**：固定为官方源经 NCP-URL 规范化（§3.4）后的主机名（DNS 名或 IPv4 点分十进制，小写、不含端口）。非默认端口或 IPv6 字面量无法作为文件树第一级主机名，不能放入种子文件树。
* **后续各级目录与文件名**：固定为**百分号解码（Unescaped）后的原始 UTF-8 字符串**。
  * **原因说明**：主流 BT 客户端（如 `libtorrent`）在发起 BEP-19 WebSeed 请求时，会对种子内的文件路径自动调用一次 URL 路径编码函数。以 `libtorrent` 的 `escape_path` 为例，它保留的字符集为 `/ - _ . ~ ! * ( )` 与字母数字，其余字符（包括 `%`、空格、`; ? : @ = & , $`、`'` 等）都会被转义。注意这与 `escape_string`（保留集不含 `/`）不同。如果把文件名或完整 URL 预先做百分号编码（如包含 `%2F`、`%20`）存入 `info["file tree"]`，BT 客户端发起 WebSeed 请求时会把 `%` 二次转义为 `%25`（变成 `%252F`、`%2520`），导致 HTTP 请求 404。因此必须按原始目录层级和未转义文件名存入 `info["file tree"]`。
* **还原 URL**：客户端遍历 `info["file tree"]` 还原 `orig_url` 时，对除第一级主机名外的每级路径段按 NCP-URL（§3.4）逐段重新编码，再与协议头和主机名拼接。NCP-URL 只规范路径与文件名，不处理 Query String / Fragment；含 `?key=value` 或签名参数的动态 URL 无法表示为 `url:` NSFID，其投递方式（打入种子或作为直出文件）由打包方另行决定。
* **路径示例**：
  * `https://piston-meta.mojang.com/v1/packages/17c54eb33b5d4a8f9c04eb1234567890abcdef01/1.21.4.json` 在 `file tree` 中的路径为：
    `piston-meta.mojang.com/v1/packages/17c54eb33b5d4a8f9c04eb1234567890abcdef01/1.21.4.json`
  * `https://libraries.minecraft.net/com/mojang/logging/1.1.1/logging-1.1.1.jar` 在 `file tree` 中的路径为：
    `libraries.minecraft.net/com/mojang/logging/1.1.1/logging-1.1.1.jar`
  * `https://resources.download.minecraft.net/ab/ab1234567890abcdef1234567890abcdef123456` 在 `file tree` 中的路径为：
    `resources.download.minecraft.net/ab/ab1234567890abcdef1234567890abcdef123456`

### 3.3 WebSeed 字段规范

为了确保通过磁力链接（BEP-9 `ut_metadata` 仅传输 `info` 字典）获取元数据的客户端也能拿到完整的 WebSeed 配置，且配置受 InfoHash v2 校验保护，NCP 的官方源协议头与第三方镜像源（如 BMCLAPI）WebSeed 映射信息统一存放在 **`info` 字典内部**：

1. **`info["ns-schemes"]`（官方源协议头列表）**：
   * 类型：`list<string>`（Bencode 列表），缺省为 `["https://"]`。
   * 用途：声明将 `info["file tree"]` 中的 `<host>/<path>` 还原为官方源 WebSeed URL 时使用的协议头（即 `<scheme><host>/<escaped_path>`）。
2. **`info["ns-mirrors"]`（legacy 镜像源 WebSeed 映射字典）**：
   * 类型：`dict<string, list<string>>`（Bencode 字典，Key 为 `info["file tree"]` 第一级目录中的官方源主机名（不带端口），Value 为对应镜像源的目标 URL 前缀列表，末尾不带 `/`）。
   * 打包端 **MUST NOT** 写入 `info["ns-mirrors"]`：镜像变化不得改变 InfoHash。镜像表位于 NSCL 顶层 `web_seed_mirrors`，其规则语法、选路与兼容性见 §3.5 镜像源重写规则（NCP-Mirror）。
   * 客户端 **MAY** 在 `web_seed_mirrors` 缺少该 host 时回退读取 `info["ns-mirrors"]`，且仅支持字符串前缀形态，用于兼容既有种子。legacy 形态（JSON 表示）示例：
     ```json
     {
       "ns-mirrors": {
         "libraries.minecraft.net": [
           "https://bmclapi2.bangbang93.com/maven"
         ],
         "piston-data.mojang.com": [
           "https://bmclapi2.bangbang93.com"
         ],
         "piston-meta.mojang.com": [
           "https://bmclapi2.bangbang93.com"
         ],
         "resources.download.minecraft.net": [
           "https://bmclapi2.bangbang93.com/assets"
         ]
       }
     }
     ```
   * 注意：`info["ns-mirrors"]` 仅用于 WebSeed 下载加速，客户端在展开 `info["file tree"]` 生成本地 `NSFID` 索引时，只使用 `info["ns-schemes"]` 还原官方源 URL 计算 `NSFID`。
3. **顶层 `url-list` 与普通 BT 客户端的 WebSeed 兼容**：
   * 根据标准 BEP-19 规范，未修改的普通 BT 客户端请求多文件种子 WebSeed 时，固定将顶层 `url-list`、种子名 `info["name"]` 和文件相对路径拼接为 `<url-list>/<info.name>/<host>/<subpath>`，并向 `url-list` 所在主机发起 HTTP 请求。
   * 单域名种子也不能靠「以该域名下的首层目录作为 `info["name"]`」还原源 URL：NCP 的文件树以主机名为第一级目录、`info["name"]` 固定为大版本包标识符（如 `minecraft-1.21-full`，见 §3.2 与《服务端推荐实现》第 2 节），普通 BT 客户端按 BEP-19 拼出的 `<url-list>/<info.name>/<host>/<subpath>` 与源站真实路径结构不同，这种拼法在 v0.11 的宿主目录树首级结构下不成立，故不提供此路径。
   * 对于跨多个域名的 `minecraft-1.21-full` 等大版本合包种子：
     * **NodeStone SDK（修改 WebSeed 拼接层后的 `libtorrent` 等 BT 引擎）**：直接读取 `info["ns-schemes"]` 与 `info["ns-mirrors"]`，跳过 `info["name"]` 层级，在本地直接拼出 Mojang 官方源 URL 与 BMCLAPI 镜像源 URL 发起 WebSeed 请求（忽略顶层 `url-list`）。
     * **未修改的普通 BT 客户端（仅备用兼容路径）**：若服务端在种子顶层 `url-list` 中填入支持将 `/<info.name>/<host>/<subpath>` 307 重定向至 `https://<host>/<subpath>` 的 WebSeed 端点（如 `https://webseed.nodest.one/`），普通 BT 客户端无需禁用 WebSeed 即可通过 Mojang 官方源完成 WebSeed 下载（仅不支持读取 `info["ns-mirrors"]` 的 BMCLAPI 源）。这只是普通 BT 客户端的备用兼容方案：流量全走网关、只支持官方源、无法表达镜像源，存在单点与带宽成本，NCP 客户端不得依赖；若服务端未部署该重定向端点，则顶层不写 `url-list`。

### 3.4 URL 规范化（NCP-URL）

**NCP-URL** 只对 URL 的路径与文件名部分做规范化（用于在种子 `info["file tree"]` 中存储、以及构造 `url:` NSFID），比 RFC 3986 §6.2.2 更严格；它不改变资源以种子还是直出文件投递。`url:` NSFID 的输入按以下规则规范化：

1. **基本约束**：仅接受绝对 `http` / `https` URL；拒绝 userinfo、Query String 与 Fragment；仅接受默认端口（出现非默认端口 `:port` 或 IPv6 字面量即视为不可规范化，无法构造 `url:` NSFID）。主机名转小写、按 IDNA 转 A-label、去除末尾点、删除默认端口（`:80`/`:443`）；空路径归一为 `/`；按字面移除 `.` / `..` 段。
2. **路径逐段解码**：路径按 `/` 分段，每段 `%HH` 解码为 UTF-8。拒绝非法 `%HH`、解码后含 NUL 或控制字符、以及解码结果为 `.` / `..` 的段。
3. **路径逐段重编码**：每段保留 `A-Za-z0-9 - _ . ~ ! * ( )`，其余字节编码为大写 `%HH`。保留集与 `libtorrent` 的 `escape_path` 去掉 `/` 后相同，但**必须统一输出大写** `%HH`，不得直接复用输出小写 `%hh` 的 `escape_path` 来构造 NSFID：本规则的产物是 `url:` NSFID 的输入，经 Base64 后 `%2B` 与 `%2b` 是不同的键，「大小写语义等价」只对 HTTP 传输层成立，对 NSFID 不成立。
4. **幂等性**：规范化结果再次规范化应保持不变；文件树存解码后的原始段，重建 URL 时使用同一编码器。
5. **可移植性（与编码层面无关）**：规则 3 的保留集只决定「哪些字符原样保留、哪些转义」，与「路径能否安全落入种子文件树」是两回事。解码后含 `\`、`/`（段内）、`:`、`*`、`?`、`"`、`<`、`>`、`|`、控制字符，或为 Windows 保留设备名（`CON`、`PRN`、`AUX`、`NUL`、`COM1`-`COM9`、`LPT1`-`LPT9`）的路径，不适合放入种子文件树（若要以种子分发需另行处理），可改用其它方式投递。`%2F`、`%5C` 与 NUL 一律不合格。
6. **Query / Fragment 不属于 NCP-URL 范围**：NCP-URL 只处理路径与文件名，Query String 与 Fragment 不在其内（例如 CurseForge / Modrinth 的下载 URL 常带 Query 或 CDN 签名参数）。这类资源无法构造 `url:` NSFID；其投递方式由打包方按需选择——既可打入 `assets.torrents` 种子，也可作为 `assets.direct_file` 直出，二者皆可。`sha256:` NSFID 目前只用于 `latest.json` 的 `nsci` 指针（指向 `latest.nsci` 文档本身，见 §5 第 1 条）；`raw_kv` 内部的 NSFID 仍只用 `url:<Base64>` 形式。
7. **`info["file tree"]` 是 `url:` NSFID 的唯一事实来源**：`url:` NSFID 的输入必须由种子 `info["file tree"]` 中的路径段经上述规则重建得出（第一级主机名不编码，其余各级逐段套用规则 3，段间以字面 `/` 连接，再前置 `scheme://host/`）。打包方**不得**直接对上游原始 URL 做规范化后写入 `raw_kv`——上游 URL 可能预编码了非 unreserved 字符（如 `%2C`、`%2B`），逐段解码后再重编码的结果与其字面形式不同，两条路径会产生不同的键。客户端的重建流程与服务端完全相同，因此「两端一致」由构造保证，而非需要单独校验的断言。
8. **传输层编码与标识层编码相互独立**：BT 引擎发起 BEP-19 WebSeed 请求时对文件路径做的转义属于 HTTP 传输层，由引擎自行决定（`libtorrent` 的 `escape_path` 输出小写 `%hh`），服务端会将其解码还原，**不要求**与规则 3 逐字节一致，实现方不应为「对齐」而修改引擎行为。只有规则 3 的产物（`url:` NSFID 的输入）需要跨实现逐字节统一。
9. **与既有内容的兼容性**：v0.11 之前部分文档示例与实现使用 `-._~` 作为保留集（缺少 `! * ( )`）。对于路径仅含 `A-Za-z0-9 - _ . ~` 的 URL（Mojang 官方资源目前全部如此），两套规则的产物完全相同，既有种子与 `raw_kv` 无需重新生成。若某 URL 在新旧规则下产物不同，打包方必须按新规则重建该条 `raw_kv` 并递增 `revision`；路径含 `! * ( )` 的资源只能按 v0.11 及之后的规则打包。

### 3.5 镜像源重写规则（NCP-Mirror）

镜像表位于 NSCL 顶层可选字段 `web_seed_mirrors`，类型为 `dict<string, list<rule>>`，缺省等价于空对象。Key 为 `info["file tree"]` 第一级主机名（小写、不带端口）；不属于任何种子 file tree 的 Key 被忽略。该表只描述上游资源源（file tree 第一级主机）的镜像，与 `provider.urls` 层面的元数据源镜像无关。镜像表不写入种子，不参与 InfoHash。

`subpath` 定义为：该文件在 `info["file tree"]` 中去掉第一级主机名后，按 NCP-URL（§3.4）逐段重编码得到的路径，不带开头 `/`，`%HH` 大写；即"若把该文件放回官方源，`https://<host>/` 之后的那一段"。

`rule` 可以是字符串或对象。

**字符串形态**是前缀规则简写：`"https://mirror.example/bmclapi"` 等价于 `{"url": "https://mirror.example/bmclapi"}`。结果 URL = `url + "/" + subpath`。

**对象形态**分两类，互斥：

Kind A（前缀规则），必须有 `url`：

| 字段 | 类型 | 必填 | 含义 |
| :--- | :--- | :---: | :--- |
| `url` | `string` | 是 | 基地址，绝对 http(s)，无 userinfo/Query/Fragment，末尾不带 `/` |
| `strip` | `string` | 否 | 从 `subpath` 开头剥掉的字面前缀；不以 `/` 开头，按段对齐（以 `/` 结尾或等于整段序列），不得含 `.`/`..` 段 |
| `exclude` | `list<string>` | 否 | 字面开头片段；`subpath` 命中任一项时该规则不适用 |
| `priority` | `integer` | 否 | 大者优先，缺省 0，仅用于排序 |
| `note` | `string` | 否 | 人读备注，客户端必须忽略 |

展开算法：`subpath` 不以 `strip` 开头则跳过；否则 `tail = subpath[len(strip):]`（无 `strip` 时 `tail = subpath`），结果 = `url + "/" + tail`。

Kind B（正则规则），必须有 `match` 与 `replace`：

| 字段 | 类型 | 必填 | 含义 |
| :--- | :--- | :---: | :--- |
| `match` | `string` | 是 | RE2 语法正则，对 `subpath` 做**全串匹配**（等价于 `\A(?:...)\z`） |
| `replace` | `string` | 是 | 替换模板；`${0}` 整段匹配，`${1}`..`${9}` 捕获组，`$$` 字面 `$` |
| `exclude`/`priority`/`note` | 同上 | 否 | 同上 |

展开算法：不匹配则跳过；否则按模板展开，`${0}` 为整段匹配，`${1}`..`${9}` 为捕获组，`$$` 为字面 `$`，结果必须是绝对 http(s) URL。

两类共同约束：展开后必须为绝对 `http`/`https`，不得含 userinfo，不得含 Query 或 Fragment。

选路顺序：`priority` 降序，同优先级按数组顺序。同一文件可能得到多个镜像 URL，全部作为附加 WebSeed，官方源始终保留。

兼容性与降级：

* 客户端 **MUST** 支持 Kind A。
* 客户端 **MUST** 支持 Kind B 的可编译子集：`match` 为 `^(?:<literal>)(.*)$` 且 `replace` 为 `<base>/${1}`，可编译为 `url=<base>` + `strip=<literal>`，实现上等价于 Kind A。
* 客户端 **MAY** 忽略无法求值的 Kind B 规则（视为不适用），**MUST NOT** 因此回退到猜测 URL。
* 打包端 **SHOULD** 只用可编译子集；对外发布的推荐镜像配置一律用 Kind A，见 [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md)。

示例：

1. `libraries.minecraft.net` 前缀直通，把 Maven 路径映射到 BMCLAPI 的 `/maven`：

```json
{
  "web_seed_mirrors": {
    "libraries.minecraft.net": [
      "https://bmclapi2.bangbang93.com/maven"
    ]
  }
}
```

`subpath` 为 `com/mojang/logging/1.1.1/logging-1.1.1.jar` 时，结果为 `https://bmclapi2.bangbang93.com/maven/com/mojang/logging/1.1.1/logging-1.1.1.jar`。

2. `piston-data.mojang.com` 前缀直通，BMCLAPI 直接以该域名子路径提供：

```json
{
  "web_seed_mirrors": {
    "piston-data.mojang.com": [
      "https://bmclapi2.bangbang93.com"
    ]
  }
}
```

3. `maven.neoforged.net` 剥掉 `releases/` 前缀（Kind A `strip`，`releases/` 以 `/` 结尾、按段对齐）：

```json
{
  "web_seed_mirrors": {
    "maven.neoforged.net": [
      {
        "url": "https://bmclapi2.bangbang93.com/neoforged",
        "strip": "releases/"
      }
    ]
  }
}
```

`subpath` 为 `releases/net/neoforged/neoforge/21.4.161/neoforge-21.4.161-installer.jar` 时，结果为 `https://bmclapi2.bangbang93.com/neoforged/net/neoforged/neoforge/21.4.161/neoforge-21.4.161-installer.jar`。

4. `libraries.minecraft.net` 排除 `com/mojang/` 再回退官方（`exclude`）：

```json
{
  "web_seed_mirrors": {
    "libraries.minecraft.net": [
      {
        "url": "https://bmclapi2.bangbang93.com/maven",
        "exclude": ["com/mojang/"]
      }
    ]
  }
}
```

命中 `com/mojang/` 开头片段的 `subpath` 时该规则不适用，`web_seed_mirrors` 不产生镜像 URL，客户端仅用官方源 `https://libraries.minecraft.net/<subpath>` 完成下载。

5. Kind B 正则规则，属于可编译子集：

```json
{
  "web_seed_mirrors": {
    "maven.neoforged.net": [
      {
        "match": "^releases/(.*)$",
        "replace": "https://mirror.example/bmclapi/${1}"
      }
    ]
  }
}
```

该规则满足 `match` 为 `^(?:releases/)(.*)$`、`replace` 为 `<base>/${1}`，可编译为 `url=https://mirror.example/bmclapi` + `strip=releases/`，与 Kind A 等价。

### 3.6 确定性打包（NCP-Determinism）

NCP 要求确定性打包：给定同一份上游输入集合与同一策略标识 `ncp-pack-policy/1`，任意实现、任意时间、任意机器产出的 `.torrent` 字节完全相同，InfoHash 自然相同。

为保证字节级一致，打包器不得引入以下非确定性来源：

* 禁止 `creation date`；`created by` 取固定常量。
* 禁止 `md5sum`、`encoding`、`comment`、`publisher` 等自由字段。
* 禁止文件系统枚举顺序、绝对路径、主机名、用户名、locale；Bencode 字典 Key 按原始字节排序，整数无前导零与 `+`，无冗余空白，`piece layers` 有序。
* `piece length` 取固定值 `65536`；`announce`/`announce-list` 由策略固定；顶层 `url-list` 不写。

镜像表必须位于 NSCL 的 `web_seed_mirrors`（见 §3.5）而不写入 `info["ns-mirrors"]`：改镜像不改 InfoHash，这是确定性的必要条件。

输入闭包、Bencode 规范化细则、校验方式（`--print-infohash`、`--verify`）与可复算的参考实现见 [确定性打包](DETERMINISTIC_PACKAGING.md)。

## 4. `latest.json` 完整示例

以下示例中：
* `version_manifest_v2.json` 放入 `assets.direct_file`（Key 为整文件 SHA-256 `e64db0fde59206a0cf85c783e644f5e2ffd6a519dbf7d720cc9e5b0ace3d46a4`），采用 `delivery.integrated` 内嵌直出（`integrated` 不带 `type`）。示例载荷 `"eyJ2ZXJzaW9ucyI6W119"` 解码后为 `{"versions":[]}`（15 字节）。
* `1.21.3.json` 与 `1.21.4.json`（及该大版本下的 `<asset_index>.json`）共同指向大版本全量种子 `minecraft-1.21-full`（InfoHash `3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b`），位于 `assets.torrents`。当后续 Mojang 发布 `1.21.5` 时，服务端重新打包并替换该 Hash，客户端拉取新 `latest.json` 后自动清理不在两容器并集中的旧 Hash。
* 一个带 Query 签名参数的 Mod 下载示例：索引文档的 `raw_kv` 用 `url:<Base64>`（基于不带 Query 的固定 URL）映射到整文件 SHA-256，实际带 Query 的下载地址放在 `assets.direct_file` 的 `delivery.url` 中。
* 入口索引文档（`{"raw_kv":{...}}`，紧凑 JSON 序列化后 716 字节）放在 `assets.direct_file`，Key 为它的整文件 SHA-256 `58f806b1e996bfdfad6c2d3634f327a9427cc1433dbd528aa625bcb79e26af1b`；`latest.nsci` 即 `sha256:<该值>`。示例将其 `payload` 省略为 `"<Base64 of nsci document>"`，实际清单须填入完整 Base64。

```json
{
  "filetype": "nscl/v0.12",
  "namespace": "minecraft",
  "revision": 1110,
  "generatedBy": "compass-worker-hk-01",
  "generateDate": "2026-11-28T14:00:00Z",
  "nsci": "sha256:58f806b1e996bfdfad6c2d3634f327a9427cc1433dbd528aa625bcb79e26af1b",
  "web_seed_mirrors": {
    "libraries.minecraft.net": [
      "https://bmclapi2.bangbang93.com/maven"
    ],
    "piston-data.mojang.com": [
      "https://bmclapi2.bangbang93.com"
    ]
  },
  "assets": {
    "torrents": {
      "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b": {
        "delivery": {
          "url": [
            "${MANIFEST_URL}/torrents/3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b.torrent"
          ],
          "magnetic": "magnet:?xt=urn:btmh:12203a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b&dn=minecraft-1.21-full&tr=https%3A%2F%2Ftracker.nodest.one%2Fannounce"
        }
      }
    },
    "direct_file": {
      "58f806b1e996bfdfad6c2d3634f327a9427cc1433dbd528aa625bcb79e26af1b": {
        "delivery": {
          "integrated": {
            "payload": "<Base64 of nsci document>"
          }
        }
      },
      "e64db0fde59206a0cf85c783e644f5e2ffd6a519dbf7d720cc9e5b0ace3d46a4": {
        "delivery": {
          "integrated": {
            "payload": "eyJ2ZXJzaW9ucyI6W119"
          }
        }
      },
      "9f2c4a7d1e6b8c0f3a5d7e9b2c4f6a8d0e1f3b5c7d9e1f3a5b7c9d1e3f5a7b9c": {
        "delivery": {
          "url": [
            "https://cdn.nodest.one/mods/example-mod-1.0.jar?expires=1764338400&sig=abc123def456"
          ]
        }
      }
    }
  }
}
```

`delivery.url` 使用变量展开后，标准布局下 `${MANIFEST_URL}` 等于 `https://compass.nodest.one/v012/minecraft`（即 `${PROVIDER_URL}/v012/${NAMESPACE}`）。下面的字面写法与上例中的变量写法等价，指向同一个 `.torrent`，客户端行为一致：

```json
"https://compass.nodest.one/v012/minecraft/torrents/3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b.torrent"
```

上例的入口索引文档（`assets.direct_file` 中 `58f8…af1b` 条目的 payload 解码后）为：

```json
{
  "raw_kv": {
    "url:aHR0cHM6Ly9waXN0b24tbWV0YS5tb2phbmcuY29tL21jL2dhbWUvdmVyc2lvbl9tYW5pZmVzdF92Mi5qc29u": "e64db0fde59206a0cf85c783e644f5e2ffd6a519dbf7d720cc9e5b0ace3d46a4",
    "url:aHR0cHM6Ly9waXN0b24tbWV0YS5tb2phbmcuY29tL3YxL3BhY2thZ2VzL2EzZjFiMmM0ZDVlNmY3MDg5MWIyYzNkNGU1ZjZhN2I4YzlkMGUxZjIvMS4yMS4zLmpzb24=": "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b",
    "url:aHR0cHM6Ly9waXN0b24tbWV0YS5tb2phbmcuY29tL3YxL3BhY2thZ2VzLzE3YzU0ZWIzM2I1ZDRhOGY5YzA0ZWIxMjM0NTY3ODkwYWJjZGVmMDEvMS4yMS40Lmpzb24=": "3a7bd3e2360a3d29eea436fcfb7e44c735d117c42d1c1835420b6b9942dd4f1b",
    "url:aHR0cHM6Ly9jZG4ubm9kZXN0b25lLmlvL21vZHMvZXhhbXBsZS1tb2QtMS4wLmphcg==": "9f2c4a7d1e6b8c0f3a5d7e9b2c4f6a8d0e1f3b5c7d9e1f3a5b7c9d1e3f5a7b9c"
  }
}
```

> **附：包含 `info["ns-schemes"]` 的 BT v2 `.torrent` Bencode 结构对照**
> 标准 BT v2 `.torrent` 的顶层包含 `announce`、`announce-list`（本协议要求两者均存在，见《服务端推荐实现》第 2 节）与 `piece layers` 字典；`info` 字典包含以主机名为第一级目录的 `file tree`、`meta version`（`i2e`）、`name`、`ns-schemes`、`piece length`。v0.12 种子内不出现镜像键（`info["ns-mirrors"]` 不写入，镜像表位于 NSCL 的 `web_seed_mirrors`，见 §3.5）。所有字典的 Key 按字节序排列（`announce` 是 `announce-list` 的前缀，故在前）：
> `d8:announce37:https://tracker.nodest.one/announce13:announce-listll37:https://tracker.nodest.one/announceee10:created by19:NodeStone Packer v24:infod9:file treed22:piston-meta.mojang.comd2:v1d8:packagesd40:17c54eb33b5d4a8f9c04eb1234567890abcdef01d11:1.21.4.jsond0:d6:lengthi12000e11:pieces root32:<32-byte-merkle-root>eeeeeee12:meta versioni2e4:name19:minecraft-1.21-full10:ns-schemesl8:https://e12:piece lengthi65536ee12:piece layersdee`
> 示例中唯一的文件 `1.21.4.json` 为 12000 字节，小于 `piece length`，因此 `piece layers` 是空字典；**大于 `piece length` 的文件必须在 `piece layers` 中以它的 `pieces root` 为 Key 写入 piece 层哈希串**（层深按 `piece length / 16384` 选取，哈希以二进制形式拼接）。缺少该条目、或哈希与 `pieces root` 不匹配的种子按 BEP-52 属于无效种子。
> 打包端按 §3.6 与 [确定性打包](DETERMINISTIC_PACKAGING.md) 生成该结构：`created by` 为固定常量，不写 `creation date`，字节可由同一输入集合复算。
> 其前半段（至 `pieces root32:` 前 297 字节）对应的 Base64 前缀为：
> `ZDg6YW5ub3VuY2UzNzpodHRwczovL3RyYWNrZXIubm9kZXN0Lm9uZS9hbm5vdW5jZTEzOmFubm91bmNlLWxpc3RsbDM3Omh0dHBzOi8vdHJhY2tlci5ub2Rlc3Qub25lL2Fubm91bmNlZWUxMDpjcmVhdGVkIGJ5MTk6Tm9kZVN0b25lIFBhY2tlciB2MjQ6aW5mb2Q5OmZpbGUgdHJlZWQyMjpwaXN0b24tbWV0YS5tb2phbmcuY29tZDI6djFkODpwYWNrYWdlc2Q0MDoxN2M1NGViMzNiNWQ0YThmOWMwNGViMTIzNDU2Nzg5MGFiY2RlZjAxZDExOjEuMjEuNC5qc29uZDA6ZDY6bGVuZ3RoaTEyMDAwZTExOnBpZWNlcyByb290MzI6...`

## 5. 未来预留与演进计划

1. **`sha256:<Hex>` 格式的 NSFID**：
   `sha256:<Hex>` 目前只用于 `latest.nsci` 这个指向入口索引文档的指针；入口映射内部的 NSFID 仍为 `url:<Base64>`。内容寻址由 `assets.direct_file` 容器承担（其 Key 就是整文件 SHA-256）。注意 BT v2 `info["file tree"]` 中记录的 `pieces root` 是按 16 KiB 分块计算的 Merkle 树根哈希，不等于文件整体的线性 SHA-256，因此整文件 SHA-256 不能由种子文件树自动展开，只能由服务端在清单中直接给出或由客户端对已下载文件计算。
2. **正则表达式格式的 `nsci` 路由规则**：
   后续考虑在 `nsci` 索引文档下引入正则匹配表以进一步减小索引体积。正则规则仅在查找入口时做路由匹配使用，不作为 NSFID 使用，命中或展开后写入本地缓存的仍是具体的 `NSFID -> hash` 映射。此处的正则仅用于入口索引的路由匹配，与 §3.5 中 `web_seed_mirrors` 的 Kind B 镜像重写正则（对 `subpath` 做全串匹配以生成 WebSeed URL）无关，二者不得混用。
