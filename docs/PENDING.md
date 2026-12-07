# 待解决问题（Pending）

本文件记录协议中已知但尚未解决的问题。条目不代表已定方案，只是把成本与候选方向写清楚，避免在正式文档里假装已经解决。

## P-1 可变大版本种子的 churn 成本被低估（未解决）

v0.10.0 起恢复「大版本全量种子 + 可变更新」，但这一策略的周期性成本在文档里被低估了：

- **InfoHash 全变**：以 `minecraft-1.21-full` 为例，Mojang 每发布一个小版本（如 `1.21.3`），服务端就要把整个大版本目录树重新打包，生成全新的 InfoHash v2。做种节点必须重新下载或挂载新种子，旧 swarm 已积累的上传容量瞬间作废。
- **跨 InfoHash 无法复用**：客户端删掉旧缓存后，`1.21.1` 的文件在新种子里虽然内容完全相同，但 BT 引擎按 torrent 组织数据，跨 InfoHash 复用需要额外机制。协议目前没有定义 resume / 文件级复用如何跨 InfoHash 迁移。
- **周期性全网回源风暴**：对活跃大版本，每次小版本发布都可能触发一次全网重新下载，回源压力呈周期性尖峰。
- **BEP-52 能力未被利用**：BT v2 的 per-file merkle root（`pieces root`）本可支撑更细粒度的内容寻址复用，但协议尚未用它做种子间的文件级复用（`sha256:` NSFID 目前只用于 `nsci` 指针，尚未用于种子之间的文件级复用），浪费了 v2 的这一能力。

镜像表移出 `info` 后，改镜像不再触发 InfoHash 变化，churn 只剩内容变化；以上成本均来自上游文件变更，与镜像规则调整无关。

候选方向（均未定案，也不宣称已解决）：

1. 建立文件级 merkle root 索引，做跨种子的内容寻址复用（相同 `pieces root` 的文件直接本地复用，无需重下）。
2. 引入增量种子：只对新增/变更文件生成新种子，旧文件走共享资产层。
3. 小版本使用不可变种子 + 共享大版本资产层，避免整包重打。

验收标准（若采纳上述方向）：小版本发布后，做种节点重下字节数应显著低于整包体积；客户端跨版本命中相同文件时不应重新下载。

## P-2 普通 BT 客户端无法使用 `web_seed_mirrors`

镜像表已上移到 NSCL 顶层 `web_seed_mirrors`，普通 BT 客户端仍读不到，需引擎侧支持规则展开。只有修改过 WebSeed 拼接层的引擎（NodeStone SDK）能读取并按 `subpath` 匹配、`priority` 排序展开为镜像 WebSeed。未修改的普通 BT 客户端只能走顶层 `url-list` 的 307 网关，且仅支持官方源，无法表达 BMCLAPI 等镜像映射。这是兼容路径的固有限制，暂不解决，仅在文档中标注为「备用兼容」。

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
- CLIENT §5.2 的清理只删索引、`.torrent` 与挂载任务，不删已下载文件，否则认领无从谈起。

未定事项：recheck 本身有代价（1.2 GB 全量校验在低端机上耗时可观，且每次发版都要做一次）；是否需要额外记录「上次 recheck 的 Infohash」以免同一版本重复校验；`force_recheck` 在 BEP-52 piece layers 下的行为需要 SDK 侧实测；旧目录被用户清理后退化为整包下载，属可接受降级。

验收标准：小版本发布后，已安装过旧版本的客户端重下字节数应接近增量大小，而不是整包体积。

## P-5 非大版本种子与直出清单的 `piece_length` 取值（部署项，部分定案）

SERVER §2 与《协议规范》§3.1 现已要求 `piece length` 为 2 的幂且不小于 16 KiB（BEP-52 硬性约束），并把大版本全量种子的推荐取值定为 64 KiB。体积依据：BEP-52 的 `piece layers` 体积约等于种子总大小 ÷ `piece_length` × 32 字节（每个 piece 一条 32 字节哈希），16 KiB 时一个 1.2 GB 的大版本种子要背 ~2.4 MB 的 piece layers，64 KiB 时降到 ~585 KB，1 MiB 时 ~37 KB。

代价：piece 变粗后，只下载单个小文件时会按整个 piece 对齐，浪费的带宽随 `piece_length` 线性增长。64 KiB 是在「`piece layers` 体积可忽略」与「单文件对齐浪费可接受」之间实测得到的最优取值；大版本全量种子之外的场景（极小的直出清单、纯单文件种子）是否统一沿用 64 KiB，仍需按实际文件规模实测后定案，暂不作为协议约束。

## P-6 v0.11 与 v0.12 并存与迁移

`filetype` 不同：`nscl/v0.11` 与 `nscl/v0.12` 是两种清单类型；`/v011/` 与 `/v012/` 可并行发布，同一 Provider 同时提供两套路径。旧客户端不读 `web_seed_mirrors`，读取 v0.12 清单时退化为仅官方源 WebSeed（镜像加速不可用，但下载仍可完成）。建议设置双版本观察窗口：在窗口内同时发布两套清单，待旧客户端占比降至可忽略后再考虑下线 `/v011/`。

未定事项：观察窗口的具体时长；同一 Provider 是否共用签名密钥；`provider.urls` 是否需要在两套清单间保持一致；是否已安装客户端的自动升级策略由谁负责。

验收标准：窗口期内 v0.11 客户端从 `/v011/` 取清单仍可完成完整下载；v0.12 客户端从 `/v012/` 取清单能读 `web_seed_mirrors` 并展开 `${VAR}`；两套 `latest.json` 的签名各自校验通过；关闭 `/v011/` 前已确认无活跃旧客户端。
