# 变更日志

NodeStone Compass Protocol（NCP）的版本变更记录。旧版本均已打 annotated tag。

## v0.12.0 — 2026-12-24

镜像表从种子内移到 NSCL 并改为按主机最长前缀挂载表、`delivery.url` 支持变量、NCP-URL 接受非默认端口、新增确定性打包规范与 ModLoader 命名空间策略。

### 新增

- **NSCL 顶层 `web_seed_mirrors`**：描述上游资源源的镜像挂载表，不参与 InfoHash；按主机以 `from`/`to`/`note` 挂载项做最长前缀匹配，见[协议规范](docs/PROTOCOL_SPECIFICATION.md)与[推荐镜像源](docs/mirrors/RECOMMENDED_MIRRORS.md)；已否决的旧版 Kind A / Kind B 规则集与未采纳的冻结前审查建议分别记录在[待解决问题](docs/PENDING.md)的 P-7、P-8。
- **`delivery.url` 变量展开**：支持 `${PROVIDER_URL}`、`${MANIFEST_URL}`、`${NAMESPACE}`、`${REVISION}` 四个变量与 `$$`；其中 `${PROVIDER_URL}`、`${MANIFEST_URL}` 按预配置的原始 Provider 根地址计算，不取重定向后的 URL，`${NAMESPACE}`、`${REVISION}` 取清单字段；未知变量丢弃并重新校验，见[协议规范](docs/PROTOCOL_SPECIFICATION.md)与[客户端推荐实现](docs/minecraft/CLIENT_RECOMMENDED_IMPLEMENTATION.md)。
- **确定性打包规范**：`ncp-pack-policy/1` 在同一策略配置下定义跨实现字节一致的 `.torrent` 产出规则与校验方法，见[确定性打包](docs/DETERMINISTIC_PACKAGING.md)。
- **ModLoader 命名空间策略**：新增 `modloader_fabric` / `modloader_forge` / `modloader_neoforge` 及打包粒度，见[命名空间与 ModLoader](docs/NAMESPACES.md)。

### 变更

- **`provider.urls` 明确为 Provider 根地址**：只写协议、主机（可含端口）与可选路径前缀，客户端自行追加 `/v012/<namespace>/latest.json`；不再把完整 `latest.json` 路径写进配置，见[总览](docs/OVERVIEW.md)与[命名空间](docs/NAMESPACES.md)。
- **NCP-URL 接受非默认端口**：`http`/`https` URL 的默认端口（http `:80`、https `:443`）删除，其余非默认端口保留，不再视为不可规范化；种子 `file tree` 第一级对应写作 `host:port`，IPv6 字面量仍不可规范化。
- **`piece length` 仅推荐 `65536`**：不再强制固定值，作为策略参数参与确定性打包；比对双方需使用相同策略参数，见[待解决问题](docs/PENDING.md)的 P-5。
- **`assets.direct_file.<hash>` 新增可选 `size` 字段**：表示直出文件的字节数，省略表示未知。
- **镜像表不再写入种子**：服务端改为在 NSCL 写 `web_seed_mirrors`，见[服务端推荐实现](docs/minecraft/SERVER_RECOMMENDED_IMPLEMENTATION.md)；改镜像不再触发 InfoHash 变化，churn 仅剩内容变化，见[待解决问题](docs/PENDING.md)。
- **客户端改从 NSCL 读镜像挂载表**：`web_seed_mirrors` 为主路径，`info["ns-mirrors"]` 字符串前缀形态仅作 legacy 回退，见[客户端推荐实现](docs/minecraft/CLIENT_RECOMMENDED_IMPLEMENTATION.md)。
- **`revision` 明确为非负整数、最短十进制表示**：且必须是 JSON 整数词法（无小数点、无指数、无引号、无负号），不满足即清单无效。
- **URL 变量展开补充边界**：单遍替换不递归、`$$` 优先匹配为字面 `$`；展开结果仍含 `${`（含 `$$` 转义、非法或未终止占位符、变量值自带）即该 URL 无效。
- **`ns-schemes` 多项时 `url:` NSFID 只取第一项**：其余项仅用于官方源 WebSeed，每文件只产生一条 NSFID。
- **`web_seed_mirrors` 补充类型错误处置**：顶层非对象视为缺省（各键视为缺失，legacy 回退照常适用）；某 host 值非数组（含 `null`）为该 host 列表无效且不回退 legacy；`note` 类型不符归入列表无效；`from` 以 `/` 开头、含空段或 `.`/`..` 段视为永不匹配。
- **NCP-URL 规则 2 拒绝空路径段**：`file tree` 不出现 `""` 叶子键。
- **镜像 URL 与官方源 URL 一并去重**。
- **顶层 `url-list` 明确为策略产物之外的发布环节注入**：打包器不写、确定性比对不含该字段，见[确定性打包](docs/DETERMINISTIC_PACKAGING.md)。
- **删除协议正文中的规范性表述**：「遇 401/403/404/410 刷新 `latest.json` 后重试一次」与「直接切换下一个源」不再写入协议正文，刷新与换源属 SDK 或部署实现，与[待解决问题](docs/PENDING.md)的 P-8.6 一致。
- **ModLoader 种子改为单版本粒度、只做热门**：`<loader>-<mc>-<ver>`，每个 (MC 版本, 当前热门加载器版本) 一颗种子；Fabric 50、Forge 64、NeoForge 24，合计 138 颗；热门集合变化时撤销旧种子、发布新种子，见[命名空间与 ModLoader](docs/NAMESPACES.md) §3/§8。
- **ModLoader 长尾不做种、不进清单**：长尾版本不写入 `assets.torrents` 与 `assets.direct_file`，应用层按上游元数据走普通 HTTP 下载、完整性校验归应用层；`direct_file` 只服务 `nsci` 与 manifest 小清单，见[命名空间与 ModLoader](docs/NAMESPACES.md) §10 与[待解决问题](docs/PENDING.md)的 P-9。
- **记录上游镜像清单**：Forge `install_profile.json` 的 `mirrorList` 为 `https://files.minecraftforge.net/mirrors-2.0.json`，NeoForge 为 `https://mirrors.neoforged.net`，可供客户端可选读取。

### 不兼容

- **`filetype` 改为 `nscl/v0.12`**：清单路径改为 `/v012/<namespace>/`；v0.11 客户端不会解析 v0.12 清单，`/v011/` 与 `/v012/` 可并行发布，迁移策略见[待解决问题](docs/PENDING.md)的 P-6。
- **清单签名文件改为 `latest.json.<revision>.minisig`**：客户端只可用未经验证的顶层 `revision` 定位签名文件，验签通过前不得信任清单其它字段；服务端须保证当前最新 `latest.json` 有与其 `revision` 对应的签名文件，历史签名文件的保留与清单发布次序由实现自行决定。v0.11 的 `latest.json.minisig` 保持不变。

### 文档修正

- **示例修正**：§4 的 BT v2 Bencode 对照长度前缀（`37:`→`35:`）与 `created by` 固定常量；`raw_kv` 键域名（Base64 中的 `cdn.nodestone.io` → `cdn.nodest.one`，v0.11.1/v0.11.2 声称的 6 处统一遗漏了这一处）；§4 示例不再示范 piston 类镜像挂载。
- **文档修正**：OVERVIEW 锚点、协议 §2.1 编号、PENDING 引用、CLIENT 散文与代码一致、SERVER 引用、§3.5 步骤 3 的校验引用、legacy 回退路径校验、OVERVIEW 文档索引、P-5 标题、P-8.7 措辞、IDNA 读取侧说明、`direct_file.size` 的客户端行为。

## v0.11.2 — 2026-12-06

纯文档勘误，**无规范性变更**：协议行为、种子结构、NSFID 编码规则与 NSCL 字段全部沿用 v0.11.0，`filetype` 仍为 `"nscl/v0.11"`，路径版本仍为 `v011`，客户端与服务端无需任何改动。

- **示例域名迁移到 `nodest.one`**：官方站点与 Compass 源已从 `nodestone.asxz.one` 迁到 `nodest.one`，文档与示例中 `webseed.`、`compass.`、`tracker.`、`cdn.` 四个子域随之更新，仍是 6 处（协议规范 §3.3、§4 的 `latest.json` 示例、§4 附的 BT v2 Bencode 对照及其 Base64 前缀，服务端推荐实现第 3 节）。旧域名保留 301 跳转，已按旧地址部署的源可以继续工作，但新部署建议直接使用 `compass.nodest.one`。
- **文档标题与 README 的版本标识更新为 v0.11.2**。

## v0.11.1 — 2026-12-02

纯文档勘误，**无规范性变更**：协议行为、种子结构、NSFID 编码规则与 NSCL 字段全部沿用 v0.11.0，`filetype` 仍为 `"nscl/v0.11"`，路径版本仍为 `v011`，客户端与服务端无需任何改动。

- **修正示例域名**：文档与示例中的 `nodestone.io` 统一改为 `nodestone.asxz.one`，涉及 `webseed.`、`compass.`、`tracker.`、`cdn.` 四个子域，共 6 处（协议规范 §3.3、§4 的 `latest.json` 示例、§4 附的 BT v2 Bencode 对照及其 Base64 前缀，服务端推荐实现第 3 节）。`nodestone.io` 并非本项目持有的域名，上游 DHT/Tracker 若照抄会指向他域；已有实现若已按旧示例配置，应改用自身部署的域名，而非照搬示例值。

## v0.11.0 — 2026-12-02

在 v0.10.0 基础上做增量调整，重点是直出文件的容器化、URL 规范化的边界补全，以及可变种子成本的显式记录。

- **直出文件独立为 `assets.direct_file` 容器**：`assets.torrents` 只放 BT v2 种子（Key 为 InfoHash），新增 `assets.direct_file` 放直出单文件（Key 为整文件 SHA-256）。两者条目结构一致，都是 `{ delivery: { integrated?, url?, magnetic? } }`；`delivery.integrated` 不再带 `type` 字段，由所在容器决定载荷是 `.torrent` 还是文件本体。`assets.direct_file` 不支持 `magnetic`；同一 Hash 不得同时出现在两容器。
- **`assets.direct_file` 以整文件 SHA-256 为 Key**：入口索引文档的 `raw_kv` 以 `url:<Base64>` 把固定 URL 映射到文件的整文件 SHA-256，`assets.direct_file` 再以该 SHA-256 为 Key 给出投递方式。这样固定的兼容 URL 被映射到实际文件，尤其适合带 Query String 或 CDN 签名参数、无法表示为 `url:` 的下载地址（如 CurseForge / Modrinth 的 Mod 下载）。
- **顶层 `nsci` 收缩为单个指针**：`latest.json` 不再内联 `nsci.raw_kv`，改为 `"nsci": "sha256:<64-hex>"`，指向一条 `assets.direct_file` 条目；该条目投递的入口索引文档形如 `{ "raw_kv": { "NSFID": "Hash" } }`，客户端按 `delivery`（`integrated` 或 `url`）取回并校验整文件 SHA-256 后解析。索引层因此可外置、可换投递方式，新增投递方式或调整映射体积不必改动 NSCL 顶层结构。`sha256:<Hex>` 形式的 NSFID 目前只用于该指针，`raw_kv` 内部仍为 `url:<Base64>`。
- **NSCL 体积预算从约 20 KB 调整为约 500 KB**：`assets.direct_file` 的内嵌载荷计入清单体积，服务端应控制在 500 KB 量级以内。
- **新增 NCP-URL 规范化规则（协议规范 §3.4）**：只针对 URL 的路径与文件名部分做规范化（比 RFC 3986 §6.2.2 更严格），明确拒绝 userinfo、`%2F`/`%5C`/NUL、Windows 非法字符与保留设备名；Query/Fragment 不属于其范围，带 Query/签名参数的资源投递方式（打入种子或作为直出文件）由打包方自行选择。重编码保留集与 `libtorrent` 的 `escape_path` 对齐为 `A-Za-z0-9 - _ . ~ ! * ( )`。
- **修正 `escape_path` 保留集描述**：原文档误把 `; ? : @ = & , $` 列为 `escape_path` 的保留字符，实际那是 `escape_string` 的行为；`escape_path` 保留 `/ - _ . ~ ! * ( )` 与字母数字，其余（含 `%`、空格、上述符号）均转义。
- **明确 `url:` NSFID 的构造路径**：`info["file tree"]` 是 `url:` NSFID 的唯一事实来源，服务端须先写文件树、再从文件树重建 URL，不得直接规范化上游原始 URL（协议规范 §3.4 规则 7）；重编码必须统一输出**大写** `%HH`，不得复用输出小写 `%hh` 的 `escape_path`（规则 3）；WebSeed 传输层转义与标识层编码相互独立，不应为「对齐」而改动 BT 引擎（规则 8）。对仅含 `A-Za-z0-9 - _ . ~` 的路径，新旧保留集产物相同，既有种子与 `raw_kv` 无需重新生成；路径含 `! * ( )` 的资源只能按 v0.11 及之后的规则打包（规则 9）。
- **客户端新增本地轻量代理备用方案**（客户端推荐实现 §4.3）：无法修改 BT 引擎时，可在回环地址跑一个轻量 WebSeed 代理并注入 `url-list`，解码路径后 307 到官方/镜像源。它是次选兼容手段，不是协议合规必需。
- **服务端 307 网关明确为备用兼容路径**：普通 BT 客户端走顶层 `url-list` 的 307 网关只是兼容方案（只支持官方源、无法表达 `ns-mirrors`、流量全走网关），NCP 客户端不依赖；未部署则不写 `url-list`。
- **清单签名升级为 MUST 级要求**：客户端必须支持 minisign 的 **ED** 模式（Ed25519 签名 BLAKE2b-512 预哈希值），先验签再解析清单，签名缺失或校验失败即换源、不得降级；须校验 keynum、`global_sig` 与含 namespace 的 `trusted comment`（协议规范 §2）。
- **补充 `piece length` 约束**：必须为 2 的幂且不小于 16 KiB（BEP-52 硬性约束），NCP 推荐统一取 64 KiB（协议规范 §3.1、服务端推荐实现 §2）；种子示例与 P-5 的 `piece layers` 体积公式同步修正为 总大小 ÷ `piece length` × 32 字节。
- **`assets.direct_file` 标为必填**：`nsci` 指向的索引文档就存放在该容器内，缺席时清单无效；无其它直出文件时写空对象 `{}`。
- **记录可变大版本种子的 churn 成本**：见 [docs/PENDING.md](docs/PENDING.md) 的 P-1，含周期性回源风暴与 BEP-52 per-file merkle root 未被利用等未解问题。
- **路径版本号升到 `v011`**：清单路径为 `<源>/v011/<namespace>/latest.json`，`filetype` 固定为 `"nscl/v0.11"`。

## v0.10.0 — 2026-11-25

重新梳理种子目录结构与 WebSeed 拼接方式：新增镜像源映射字段，删掉本地代理方案，把打包颗粒度改回大版本全量包。

- 新增 `info["ns-mirrors"]` 镜像源映射（`dict<string, list<string>>`），与 `ns-schemes` 同放 `info` 内，受 InfoHash v2 保护，也能经 BEP-9 `ut_metadata` 传输。
- 移除 C-1 本地 307 代理，客户端统一走 C-2 引擎 URL 拼接层修改（v0.11 以次选备用形式部分恢复，见上）。
- 恢复大版本全量种子（`minecraft-1.20-full`、`minecraft-1.21-full`）与可变更新机制。
- 拉取 `latest.json` 即淘汰过期种子：删除 `nsci_cache` 与 `torrents_state` 中不在 `latest.assets.torrents` 里的记录，磁盘旧 `.torrent` 异步清理。
- 下载任意版本前必须先进版本 Manifest（`<version>.json` / `<asset_index>.json`）。
- 路径构造补上原因说明：文件树第一级为 `<host>[:<port>]`，后续为百分号解码后的原始 UTF-8 路径段。
- 路径版本号升到 `v010`，`filetype` 固定为 `"nscl/v0.10"`。
- 修正规范示例 SHA-256 为 `e64db0fde59206a0cf85c783e644f5e2ffd6a519dbf7d720cc9e5b0ace3d46a4`。

## v0.9.0 — 2026-11-22

打包颗粒度从「版本核心 + 大版本 Assets」收敛为每个游戏版本一个不可变种子，并把 URL 还原、WebSeed 桥接与本地缓存写成可实现规格。

- 打包颗粒度改为按游戏版本（`minecraft-version-<ver>`，`.torrent` 约 300 KB），取消大版本 Assets 聚合种子。
- `nsci.raw_kv` 精简为 `version_manifest_v2.json` 与各版本 `<version>.json` 两个入口。
- `raw_file` 不留历史副本，每次请求现场解码校验后交付。
- 明确路径转义规则：文件树第一级为主机名，后续为百分号解码后的原始 UTF-8；还原时 `quote(seg, safe="-._~")`。
- `ns-schemes` 移入 `info` 字典，受 InfoHash v2 保护。
- WebSeed 桥接升级为 307，本地代理路径 `/webseed/<torrenthash>/<info.name>/<rel_path>`。
- 标准种子必须提供 `delivery.url`，磁力链接为可选能力。
- 本地缓存落到 SQLite（`meta_state` / `torrents_state` / `nsci_cache`），展开与 `is_expanded = 1` 同事务提交。
- 路径版本号升到 `v09`，`filetype` 固定为 `"nscl/v0.9"`。

## v0.8.0 — 2026-11-21

- 可变 / 不可变分离的投递策略：`version_manifest_v2.json` 强制 `raw_file` 内嵌直出，不再生成种子。
- `ns-schemes` 取代 `url-list`，文件树第一级固定为官方主机名。
- NSFID 规范化收紧：URL 类型 NSFID 编码前必须执行 RFC 3986 §6.2.2 规范化。
- 交付类型显式化：`DeliveryResult::Torrent` / `DeliveryResult::DirectFile` 两种可辨识类型。
- 磁力链接强制携带 `&tr=`，并要求实现 BEP-52 `hash request` / `hashes`。
- 新增客户端与服务端两篇推荐实现文档。

## v0.7.0 Preview — 2026-11（预览）

首个公开预览版，确定 NSCL / NSCI / NSFID 的基本形状：一份签名清单 + 一张 `NSFID → Hash` 索引表 + BT v2 种子分发。工程细节在 v0.8.0 中补齐。
