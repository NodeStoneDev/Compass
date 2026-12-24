# 待解决问题（Pending）

本文件记录协议中已知但尚未解决的问题（各标题已注明状态），归档已否决或未纳入协议的设计与审查建议，并保留少量已定案背景；归档不是待办。凡未注明「已定案」或「已定」的条目不代表已定方案，只是把成本、候选方向与未采纳理由写清楚，避免在正式文档里假装已经解决。

## P-1 可变大版本种子的 churn 成本被低估（未解决）

v0.10.0 起恢复「大版本全量种子 + 可变更新」，但这一策略的周期性成本在文档里被低估了：

- **InfoHash 全变**：以 `minecraft-1.21-full` 为例，Mojang 每发布一个小版本（如 `1.21.3`），服务端就要把整个大版本目录树重新打包，生成全新的 InfoHash v2。做种节点必须重新下载或挂载新种子，旧 swarm 已积累的上传容量瞬间作废。
- **跨 InfoHash 无法复用**：客户端删掉旧缓存后，`1.21.1` 的文件在新种子里虽然内容完全相同，但 BT 引擎按 torrent 组织数据，跨 InfoHash 复用需要额外机制。协议目前没有定义 resume / 文件级复用如何跨 InfoHash 迁移。
- **周期性全网回源风暴**：对活跃大版本，每次小版本发布都可能触发一次全网重新下载，回源压力呈周期性尖峰。
- **BEP-52 能力未被利用**：BT v2 的 per-file merkle root（`pieces root`）本可支撑更细粒度的内容寻址复用，但协议尚未用它做种子间的文件级复用（`sha256:` NSFID 目前只用于 `nsci` 指针，尚未用于种子之间的文件级复用），浪费了 v2 的这一能力。

镜像表移出 `info` 后，改镜像不再触发 InfoHash 变化，churn 只剩内容变化；以上成本均来自上游文件变更，与镜像挂载调整无关。

候选方向（均未定案，也不宣称已解决）：

1. 建立文件级 merkle root 索引，做跨种子的内容寻址复用（相同 `pieces root` 的文件直接本地复用，无需重下）。
2. 引入增量种子：只对新增/变更文件生成新种子，旧文件走共享资产层。
3. 小版本使用不可变种子 + 共享大版本资产层，避免整包重打。

验收标准（若采纳上述方向）：小版本发布后，做种节点重下字节数应显著低于整包体积；客户端跨版本命中相同文件时不应重新下载。

## P-2 普通 BT 客户端无法使用 `web_seed_mirrors`

镜像表已上移到 NSCL 顶层 `web_seed_mirrors`，普通 BT 客户端仍读不到，需引擎侧支持挂载表展开。只有修改过 WebSeed 拼接层的引擎（NodeStone SDK）能读取并按 `subpath` 取最长 `from` 匹配的挂载项，展开 `to` 中各基地址的变量得到镜像 WebSeed。未修改的普通 BT 客户端只能走顶层 `url-list` 的 307 网关，且仅支持官方源，无法表达 BMCLAPI 等镜像映射。这是兼容路径的固有限制，暂不解决，仅在文档中标注为「备用兼容」。

## P-3 按源分片种子（已评估，否决）

曾评估过一条能同时满足「普通 BT 客户端原生 WebSeed」与「跨大版本共享 swarm」的路线：按官方源把种子切成多颗，让每颗种子只含一个主机，从而可以合法地写顶层 `url-list`。

方案轮廓：`piston-meta` / `piston-data` / `libraries.minecraft.net` / `resources.download.minecraft.net` / `launcher.mojang.com` 各成一族，文件多的大族再按哈希前缀（如 sha1 首位十六进制）分成 16 个桶；`info["file tree"]` 去掉第一级主机名，改为纯路径；每颗种子新增 `info["ns-host"]` 承载源主机，顶层 `url-list` 写成 `https://<ns-host>/`；NSCL 的 `assets.torrents` 每条再带一个桶号供客户端由 URL 反查。

在 libtorrent 上这条路确实能跑通（它拼 `<url-list>/<info.name>/<rel_path>`，去掉主机层后正好拼出 `https://<host>/<rel_path>`），但整体被否决，理由三条：

1. **churn 没有被解决，只是被摊开**：种子数从 1 颗涨到 4~9 颗，Mojang 每发布一个小版本要重打 4~9 颗，客户端要重新下载 4~9 个 `.torrent` 并重挂载。原来一次发版重打一颗的痛点变成了重打一组，同步与淘汰逻辑全部按分片组重写。
2. **分片键必须能由 URL 唯一确定，但桶号不是**：`nsci_cache` 的主键是 NSFID，客户端必须先用 URL 算出桶号才能查 `assets.torrents`。这意味着分片决策被编码进 NSCL 的映射表与客户端的 URL 解析逻辑，协议复杂度显著上升，而分片边界一调整就会让所有已发布 NSCL 失效。
3. **历史源不成比例**：`launcher.mojang.com` / `launchermeta.mojang.com` 等源文件极少，单独成族只多概念不省流量；且分片后被多个大版本共用的文件仍在不同 Infohash 下，跨大版本共享 swarm 的收益被「重打包即重下」这个更根本的病灶吃掉。

替代结论：不切片种子，改用 P-4 的「内容认领 + recheck」与部署侧的 `piece_length` 调参，用零协议改动换取同样的效果。

## P-4 重打包后的内容认领与 recheck（未解决）

`minecraft-<major>-full` 每次小版本发布都要整包重打，代价是可以避免的：重打包前后 `info.name`（如 `minecraft-1.21-full`）与 `info["file tree"]` 的相对路径完全一致，`piece layers` 也已经内嵌在 `.torrent` 里。只要新种子被挂到同一个 `<save_path>/minecraft-1.21-full/` 目录并做一次 recheck，引擎就只会为不匹配的 piece 发起下载，未变更的绝大部分内容可以直接认领。

协议目前没有写这件事，客户端因此把旧载荷当垃圾：BT 载荷按 Infohash 组织，新 Infohash 意味着整颗重下，`.nodestone/files/<sha256>` 那条按内容寻址的复用路径只服务 `direct_file`，覆盖不到种子载荷。

候选做法（未定案）：

- 客户端在 `torrents_state` 里记录每颗种子的 `save_path`；新 Infohash 的 `info.name` 与某颗已知种子相同时复用旧 `save_path`，展开完成后调用引擎的 `force_recheck`。
- CLIENT §5.3 的异步清理（磁盘 `.torrent` 与挂载任务）只删索引、`.torrent` 与挂载任务，不删已下载文件，否则认领无从谈起。

未定事项：recheck 本身有代价（1.2 GB 全量校验在低端机上耗时可观，且每次发版都要做一次）；是否需要额外记录「上次 recheck 的 Infohash」以免同一版本重复校验；`force_recheck` 在 BEP-52 piece layers 下的行为需要 SDK 侧实测；旧目录被用户清理后退化为整包下载，属可接受降级。

验收标准：小版本发布后，已安装过旧版本的客户端重下字节数应接近增量大小，而不是整包体积。

## P-5 `piece_length` 的推荐取值（部署项，已定案：仅推荐）

SERVER §2 与《协议规范》§3.1 现已要求 `piece length` 为 2 的幂且不小于 16 KiB（BEP-52 硬性约束），并把大版本全量种子的推荐取值定为 64 KiB。体积依据：BEP-52 的 `piece layers` 体积约等于种子总大小 ÷ `piece_length` × 32 字节（每个 piece 一条 32 字节哈希），16 KiB 时一个 1.2 GB 的大版本种子要背 ~2.4 MB 的 piece layers，64 KiB 时降到 ~585 KB，1 MiB 时 ~37 KB。

代价：piece 变粗后，只下载单个小文件时会按整个 piece 对齐，浪费的带宽随 `piece_length` 线性增长。64 KiB 是在「`piece layers` 体积可忽略」与「单文件对齐浪费可接受」之间实测得到的最优取值；大版本全量种子之外的小型种子（极小的种子、纯单文件种子）同样推荐 64 KiB，但不强制，部署方可按实际文件规模调整。直出文件不走种子打包，没有 `piece length`；`piece length` 属于策略参数，确定性比对要求双方采用相同取值。部署决策：modloader 命名空间固定取 `65536`（见 [命名空间与 ModLoader](NAMESPACES.md) 的 §9），以保留与 `minecraft` 种子共享库跨种子认领的可能。

## P-6 v0.11 与 v0.12 并存与迁移

`filetype` 不同：`nscl/v0.11` 与 `nscl/v0.12` 是两种清单类型；`/v011/` 与 `/v012/` 可并行发布，同一 Provider 同时提供两套路径。旧客户端不读 `web_seed_mirrors`，读取 v0.12 清单时退化为仅官方源 WebSeed（镜像加速不可用，但下载仍可完成）。建议设置双版本观察窗口：在窗口内同时发布两套清单，待旧客户端占比降至可忽略后再考虑下线 `/v011/`。

未定事项：观察窗口的具体时长；同一 Provider 是否共用签名密钥；是否已安装客户端的自动升级策略由谁负责。已定：`provider.urls` 统一为 Provider 根地址，两版客户端分别追加 `/v011/` 与 `/v012/`，同一 Provider 可共用同一组根地址。

验收标准：窗口期内 v0.11 客户端从 `/v011/` 取清单仍可完成完整下载；v0.12 客户端从 `/v012/` 取清单能读 `web_seed_mirrors` 并展开 `${VAR}`；两套 `latest.json` 的签名各自校验通过；关闭 `/v011/` 前已确认无活跃旧客户端。

## P-7 旧版镜像规则集（已否决）

v0.12 草案早期把 `web_seed_mirrors` 定义为一个可执行规则集：`host -> list<rule>`，其中 rule 可为字符串前缀简写或对象；对象分两类，Kind A 使用 `url`（可选 `strip`、`exclude`、`priority`、`note`），Kind B 使用 `match`/`replace`（正则全串匹配并替换 `subpath`，同样可选 `exclude`、`priority`、`note`）。当时要求客户端按 `priority` 降序、同优先级按数组顺序依次求值，`strip` 按段剥前缀、`exclude` 按字面开头排除；所有命中且未被排除的规则结果都作为附加 WebSeed；客户端必须支持 Kind A 与 Kind B 的部分可编译子集，其它 Kind B 规则无法求值时可忽略。

该方案已被否决，由协议 §3.5 的按主机最长 `from` 前缀挂载表（`from`/`to`/`note`）整体取代：

- 多条规则叠加、`priority` 排序与 `exclude` 形成的结果依赖完整规则集；挂载表对每个 `subpath` 只命中一个最长的 `from`，异常子树用更长前缀、多个镜像放同一 `to`、明确不镜像用 `to: []` 表达，语义唯一且不依赖多数实现不写的正则。
- Kind B 仅强制支持可编译子集，不同客户端可以忽略不同规则，跨实现一致性无法只靠协议保证；挂载表不需要正则引擎，也不保留字符串简写、`url`/`strip`/`exclude`/`priority`/`match`/`replace` 字段。
- 推荐镜像配置中实际使用的映射（默认挂载、剥 `releases/`、排除 `com/mojang/`）均可用挂载表表达，没有必须依赖中段正则替换的镜像。

旧规则集不进入 v0.12，`from`/`to`/`note` 与 §3.5 的匹配、拼接、legacy 回退规则才是当前口径；本项只作历史记录，不构成待办。

## P-8 v0.12 冻结前审查中未采纳的建议（已否决／未纳入）

以下建议来自 v0.12 冻结前审查，均未进入 v0.12 协议正文。明确决定不做的标为「已否决」，没有采纳、也未决定将来是否做的标为「未纳入」。两者都不是 v0.12 待办，也不表示问题已经解决。已采纳的 `provider.urls` 根地址语义、URL 变量范围与展开规则、`direct_file` 的可选 `size` 字段，以及允许 `file tree` 第一级 `host:port` 不在此列。

1. **WebSeed 端点合格性升格为 MUST（已否决）**：未把「对 `Range` 返回 `206` + `Content-Range` + `Content-Length`、镜像与官方同文件字节一致、打包端发布前抽样探测、客户端记录并隔离失败主机、307/206 网关透传」写入协议。相关实测判读与操作建议仅保留在 [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md)；协议不规定打包端探测、客户端失败隔离、回退顺序或原因记录。
2. **路径可移植性与 `ns-schemes` 规范化升格为强制（已否决）**：未强制打包端拒绝或规范化特殊字符、Windows 保留名、大小写碰撞文件、尾部空格或点，也未把 Unicode 规范化、路径深度/字节上限、重复路径裁决写成 MUST。NCP-URL §3.4 规则 5 的可移植性约束仍只是提示：除规则 5 已明确不合格的 `%2F`、`%5C` 与 NUL 外，不禁止其它无法在 Windows 落盘的路径。`ns-schemes` 的 trim、大小写、末尾 `/` 处理与非法项规范化未写成协议规则，仅作为客户端推荐实现中的处理方式。
3. **清单结构、类型与资源上限的额外硬化（已否决）**：未把 `delivery.url` 放宽为字符串或数组（协议仍为 `list<string>`）；未把 JSON 重复键、未知字段、Base64 编码形式、十六进制大小写、revision 位数、条目数、URL 数量、路径长度等额外拒绝条件写入协议；未把 `latest.json` 32 MiB、`nsci` 16 MiB 等清单大小上限写入协议。清单大小、缓存、刷新与回退策略属于 SDK 自身（另见第 6 项）。
4. **按 revision 的签名运维细则（已否决）**：未规定签名文件最短保留窗口或清理规则，未要求 `trusted comment` 必须包含并校验 `revision:<n>`，未在协议中设计密钥轮换或撤销；协议只要求当前最新 `latest.json` 对应的签名文件可获取，历史 revision 的签名保留与发布次序由实现自行决定。`trusted comment` 必须包含命名空间等既有约束不变。
5. **`piece length` 强制固定值（已否决）**：未强制所有种子固定 65536，也未按种子类别强制其它常量；仅保留 64 KiB 推荐值以及「2 的幂且不小于 16 KiB」的 BEP-52 约束。确定性比对要求参与双方采用相同的策略参数，具体参见 P-5。
6. **缓存、刷新、多源与回退语义写进协议（已否决）**：未把 60 秒冷却、多源排序、最高有效 revision 选择、签名/清单缓存策略、429/5xx 重试与退避、401/403/404/410 刷新、回滚状态范围等写成协议要求，全部留给 SDK 或部署实现。
7. **引擎职责边界与旧正则规则（未纳入；旧规则设计见 P-7）**：原建议删除 Kind B 只保留 Kind A，并在协议中写清 SDK 核心与 `libtorrent` fork 的职责边界。Kind A/Kind B 规则集已被挂载表整体取代（P-7）；协议只规定挂载表的数据语义与客户端结果，SDK 核心解析并注入文件 WebSeed、引擎负责 URL 组装/请求/去重的分工仅保留在《客户端推荐实现》§4.2，不是协议 MUST。
8. **P-1/P-4 的内容复用与 recheck 写入协议（未纳入）**：未把跨 InfoHash 的内容认领、`force_recheck`、旧载荷清理等写进 v0.12 协议；相关问题仍在 P-1、P-4 中未解决，不因本项而关闭。
9. **机器可读 schema、conformance fixture 或测试向量作为冻结条件（未纳入）**：未把 schema、fixture 或测试向量设为 v0.12 冻结门槛；SDK 与文档测试可自行按需维护，但不是协议冻结前提。

## P-9 ModLoader 种子粒度与长尾交付（已定）

2026-12-23 定案，替换 v0.12 草案早期的 `<loader>-<mc>-full` 粒度与「每 MC 全量 loader 版本」范围：

- 种子粒度改为 `<loader>-<mc>-<ver>`，只做热门：Fabric 50 颗（每个 stable MC 的当前 stable loader）、Forge 64 颗（每条有 installer 的线的当前版本）、NeoForge 24 颗（14 条稳定线 + 10 条 beta-only 线的当前版本），合计 138 颗。热门集合变化（新 stable loader、recommended/latest 更新）时撤销旧种子、发布新种子，种子数保持恒定。理由：玩家只用当前版本，打包多版本只会造成过度下载（按 MC 全量时约 36–57 倍）与做种重复计费；installer 型加载器玩家不会保留全部安装文件，做种留存不可控，因此不回溯历史版本。
- 长尾（未纳入热门的版本）不做种子、不进入 NSCL（`assets.torrents` 与 `assets.direct_file` 都不写）；由应用层按上游元数据拼 URL、经普通 HTTP 下载。SDK 对「非一等」只作为普通 HTTP 下载器；完整性校验归应用层（Forge/NeoForge 用 `sha1`，Fabric 的 `fabric-loader`/`intermediary` 上游无哈希，TOFU 或应用层自管）。镜像仍按 NSCL `web_seed_mirrors` 挂载表展开，直连官方 maven 可接受。
- `assets.direct_file` 只服务极少数必须快速分发的小文件（`nsci` 索引文档与 profile/version 等 manifest 小清单）。
- 上游自维护的镜像清单可供客户端可选读取：Forge `https://files.minecraftforge.net/mirrors-2.0.json`、NeoForge `https://mirrors.neoforged.net`（均来自各自 installer 的 `install_profile.json` 的 `mirrorList` 字段）。
- 代价与边界：首批 138 颗的 `latest.json` 条目约 41 KB，在 500 KB 预算内；共享库在每颗种子中各带一份（同一命名空间不同种子之间不去重，跨种子 pieces root 认领仍见 P-1、P-4）。
