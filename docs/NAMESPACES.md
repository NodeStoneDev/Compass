# NCP 命名空间与 ModLoader 打包策略

本文件定义 NCP 的命名空间划分与 Fabric、Forge、NeoForge 的种子打包策略。种子字节层面的约束见 [确定性打包](DETERMINISTIC_PACKAGING.md)。

## 1 命名空间划分

| 命名空间 | 内容 | Provider 数量 | 命名约定 |
| :--- | :--- | :---: | :--- |
| `minecraft` | Mojang 原版全量种子 | 一个 | 固定名 |
| `modloader_fabric` | Fabric loader 版本与库 | 一个 | `modloader_<loader>` |
| `modloader_forge` | Forge installer 与库 | 一个 | `modloader_<loader>` |
| `modloader_neoforge` | NeoForge installer 与库 | 一个 | `modloader_<loader>` |

- 一个 `latest.json` 只服务一个命名空间；命名空间值须与该 Provider 预配置值一致。
- 每个命名空间对应一个 Provider，所有 Provider 共用一个 Client。
- modloader 命名空间统一采用 `modloader_<loader>` 命名，loader 取小写 `fabric`／`forge`／`neoforge`。
- 清单路径遵循 `<provider-root>/v012/<namespace>/latest.json`。客户端 provider 列表示例（`urls` 为 Provider 根地址，客户端自行追加版本与命名空间路径）：

```json
[
  {
    "namespace": "minecraft",
    "urls": ["https://compass.nodest.one"]
  },
  {
    "namespace": "modloader_fabric",
    "urls": ["https://compass.nodest.one"]
  },
  {
    "namespace": "modloader_forge",
    "urls": ["https://compass.nodest.one"]
  },
  {
    "namespace": "modloader_neoforge",
    "urls": ["https://compass.nodest.one"]
  }
]
```

## 2 拆分理由

| 维度 | 说明 |
| :--- | :--- |
| 上游主机 | 原版资源在 `piston-meta.mojang.com`／`piston-data.mojang.com`／`libraries.minecraft.net`／`resources.download.minecraft.net`；Fabric 在 `meta.fabricmc.net`／`maven.fabricmc.net`；Forge 在 `maven.minecraftforge.net`；NeoForge 在 `maven.neoforged.net`。`file tree` 第一级主机名不同，拆分后各命名空间的镜像挂载表按主机分别配置，互不干扰。 |
| 版本节奏 | Mojang 按大版本发版；Fabric loader 按 MC 版本滚动且单 MC 版本数多；Forge 与 NeoForge 各有独立发布节奏。 |
| revision 独立 | 各命名空间 `latest.json.revision` 单调递增且互不依赖；一个命名空间发版不推高另一个的修订号。 |
| 体积与周期 | 原版大版本种子为 GB 级、按大版本更新；modloader 各种子为 MB 级、按 loader 版本更新。拆分避免小改动触发大种子重打包。 |

## 3 种子粒度

- 粒度为 `<loader>-<mc>-<ver>`：`fabric-<mc>-<loader>`、`forge-<mc>-<ver>`、`neoforge-<mc>-<ver>`，即一个 (MC 版本, 加载器版本) 一颗种子；只收录该版本的闭包，不把多个加载器版本打进同一颗种子。
- **只做热门**：只对当前热门版本出一颗种子（范围见第 8 节），不回溯打包历史版本。
- 热门集合随上游更新：某条线的当前版本变化（Fabric 新 stable loader、Forge/NeoForge 的 recommended/latest 更新）时，撤销该线的旧种子、发布新种子，种子数保持恒定；旧版本转入长尾（第 10 节）。
- 长尾（未纳入热门的版本）不做种子、不进入 NSCL，交付方式见第 10 节。
- 体积（实测）：

| 命名空间 | 首批种子数 | 单颗构成 | 单颗量级 | 说明 |
| :--- | :---: | :--- | :--- | :--- |
| `modloader_fabric` | 50 | profile JSON + 6 个共享库 + intermediary + loader jar | 3.99–4.42 MB（1.21.4 / 0.20.1 实测 4.34 MB） | 每个 stable MC 一颗；50 颗去重后载荷 23.2 MB |
| `modloader_forge` | 64 | installer + 该版本库（version.json 与 install_profile.json 的并集） | 约 24 MB（1.21.4 / 54.1.22 实测 24.12 MB：installer 8.69 MB + 58 库 15.43 MB） | 每条有 installer 的线一颗；64 颗 installer 合计 392.1 MB |
| `modloader_neoforge` | 24 | installer + 该版本库 | 约 32 MB（1.21.4 / 21.4.161 实测 32.18 MB：installer 6.89 MB + 70 库 25.29 MB） | 14 条稳定线 + 10 条 beta-only 线各一颗；24 颗 installer 合计 152.9 MB |

## 4 Fabric

- loader 版本列表端点：`https://meta.fabricmc.net/v2/versions/loader/<mc>`。
- 完整 profile 端点：`https://meta.fabricmc.net/v2/versions/loader/<mc>/<loader>/profile/json`。
- 热门：每个 stable MC 的当前 stable loader（`loader` 列表里 `stable=true` 的最新一项，当前为 0.20.1）一颗种子；其余 loader 版本不做种子（第 10 节）。
- 纳入：该版本的 profile JSON 与其中列出的 6 个共享库 jar、`net.fabricmc:intermediary`、`net.fabricmc:fabric-loader`（每颗 9 个文件，实测 3.99–4.42 MB）。
- `net.fabricmc:intermediary` 与 `net.fabricmc:fabric-loader` 两条库无 `sha256`／`size` 字段，须自行下载后计算 SHA-256 与长度再纳入。
- `file tree` 第一级为 `meta.fabricmc.net`（profile JSON）与 `maven.fabricmc.net`（库 jar）。
- `meta.fabricmc.net` 官方单次请求耗时较长；但实测官方与 bmclapi2 `/fabric-meta/` 对 profile JSON 均返回 200 且忽略 `Range`（无 206、无 `Content-Range`），不可作 WebSeed，镜像加速不适用，该文件只能通过 BT P2P 获取；镜像配置按 [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md) 实测结果写入 NSCL，不写进种子。
- 新 stable loader 发布：撤销旧 stable 的 50 颗种子，按新 stable 重打 50 颗；旧 stable 版本转入长尾（第 10 节）。

## 5 Forge

- installer 入口 URL：`https://maven.minecraftforge.net/net/minecraftforge/forge/<mc>-<ver>/forge-<mc>-<ver>-installer.jar`。
- 热门：每条有 installer 的线的当前版本一颗种子（共 64 条：41 条有 `-recommended`，23 条仅有 `-latest`）。版本选择用 `https://files.minecraftforge.net/net/minecraftforge/forge/promotions_slim.json` 的 `<mc>-recommended`，缺失时回退 `<mc>-latest`，不使用 maven-metadata 的 `latest`。无 installer 的老线（1.1–1.5.1，只有 client.zip／universal.zip）不做种子。
- 纳入：该版本的 installer、`version.json` 与 `install_profile.json` 中列出的库并集。
- **必须排除** `net.minecraftforge:forge:<v>:client`：其 `downloads.artifact.url` 为空串，文件由官方安装器在本地生成，不存在可纳入种子闭包的上游固定 URL。
- `file tree` 第一级为 `maven.minecraftforge.net`（库 jar）与 `libraries.minecraft.net`（共享库）。
- 部分老版本目录名带 MC 后缀（如 `1.7.10-10.13.4.1614-1.7.10`），拼接 installer URL 时应查 `maven-metadata.xml` 取最长前缀匹配的目录名，不得直接以 `<mc>-<ver>` 拼接。
- 热门变化：某条线的 recommended/latest 更新时撤销旧种子、发布新种子，种子数保持 64。
- 上游镜像清单：`install_profile.json` 的 `mirrorList` 为 `https://files.minecraftforge.net/mirrors-2.0.json`，客户端可选读取作为镜像来源补充（与 NSCL 挂载表互补）。
- 上游 `_comment`：`install_profile.json` 与 `version.json` 带官方提示「Please do not automate the download and installation of Forge.」；长尾直连官方源（第 10 节）的取舍由应用层决定。

## 6 NeoForge

- installer 入口 URL：`https://maven.neoforged.net/releases/net/neoforged/neoforge/<ver>/neoforge-<ver>-installer.jar`。
- 版本号与 MC 的映射：三段式 `A.B.C`（如 `21.4.161`）→ MC `1.<A>.<B>`，`B=0` 时省略补丁号（`21.0.x` → `1.21`）；`26` 起的四段式 `26.<A>.<B>.<C>`（如 `26.3.0.119`）→ MC `26.<A>`（`B=0`）或 `26.<A>.<B>`（`B>0`），末段为构建号；`-beta` 后缀与 `+snapshot-*` 构建元数据不参与映射。无法映射的快照版本（如 `0.25w14craftmine.*`）不纳入。
- 热门：每条有 installer 的线的当前版本一颗种子（共 24 条：14 条稳定线 + 10 条 beta-only 线）。
- 纳入：该版本的 installer、`version.json` 与 `install_profile.json` 中列出的库并集（含 `neoform` zip，只在 `maven.neoforged.net`）。
- 同样**必须排除** `net.minecraftforge:forge:<v>:client` 一类本地生成构件。
- `file tree` 第一级为 `maven.neoforged.net`（库 jar）与 `libraries.minecraft.net`（共享库）。
- maven-metadata 的 `latest`／`release` 不可作为版本选择依据（当前 `<latest>` 指向 `-beta` 版本）；按 MC 版本查找 `<mc_minor>.*` 的最大版本作为当前候选。
- 热门变化：某条线的当前版本更新时撤销旧种子、发布新种子，种子数保持 24。
- 上游镜像清单：`install_profile.json` 的 `mirrorList` 为 `https://mirrors.neoforged.net`，客户端可选读取。

## 7 跨命名空间不去重

- 共享库（如 `libraries.minecraft.net` 上的 Mojang 库）在各命名空间、各种子中各存一份，不做跨命名空间去重。
- 同一命名空间的不同种子之间同样不去重：种子按单版本拆分后，共享库与 loader jar 在每颗种子中各带一份，BT 按种子计费；跨种子 pieces root 认领仍见 [PENDING](PENDING.md) 的 P-1、P-4。
- 这是协议层缺少命名空间级内容去重的已知代价，见 [PENDING](PENDING.md) 的 P-1；同名内容在不同 InfoHash 下无法互相复用。
- 同一种子内部仍按 [确定性打包](DETERMINISTIC_PACKAGING.md) 的 URL 与 SHA-1 去重规则处理。

## 8 版本选择与体积控制

| 命名空间 | 热门种子范围 | 数量 | 理由 |
| :--- | :--- | :---: | :--- |
| `modloader_fabric` | 每个 stable MC 的当前 stable loader | 50 | 单颗 4.34 MB；其余 loader 版本 × MC 的二维长尾不做种，走第 10 节 |
| `modloader_forge` | 每条有 installer 的线的当前版本（recommended 优先，缺失取 latest） | 64 | maven 全量 4532 版 installer 25.98 GB，远超分发预算 |
| `modloader_neoforge` | 每条有 installer 的线的当前版本（按 MC 取 `<mc_minor>.*` 最大） | 24 | 全量 1902 版 installer 13.04 GB；14 条稳定线 + 10 条 beta-only 线 |

- 只做热门：不回溯打包历史版本（installer 型加载器的版本量线性增长，且玩家不会保留全部安装文件，做种留存不可控，历史版本没有种子收益；见 P-9）。
- 首批 138 颗，`latest.json` 的 `assets.torrents` 条目约 41 KB（按 300 B/条估算），在 500 KB 预算内；首批之外的条目随热门变化替换，不累积。

## 9 确定性

- 各命名空间种子同样受 [确定性打包](DETERMINISTIC_PACKAGING.md) 约束，策略标识 `ncp-pack-policy/1`。
- 镜像表写在各自 NSCL 的 `web_seed_mirrors`，不写进种子 `info`；改镜像不改 InfoHash。
- `file tree` 第一级目录（`host` 或 `host:port`）即 `web_seed_mirrors` 的 Key，各命名空间按本节所列官方源主机分别配置。
- `piece length`：modloader 命名空间的打包策略固定取 `65536`（64 KiB）。协议只要求 2 的幂且不小于 `16384`（见 [PENDING](PENDING.md) 的 P-5），本项是部署决策：与 `minecraft` 命名空间保持相同 `piece length`，共享库（如 `libraries.minecraft.net` 上的 guava、slf4j、log4j）的 pieces root 才相同，跨种子内容认领才有可能；取值不同则该可能永久失去。
- 单版本种子互不影响：热门变化只新增/替换对应版本的一颗种子，不重打也不删除其它版本的种子字节。

## 10 长尾交付（非热门版本）

- 长尾版本（未纳入第 8 节热门的加载器版本及其文件）**不做种子、不进入 NSCL**：不写入 `assets.torrents`，也不写入 `assets.direct_file`。
- 交付路径：应用层（启动器）从上游元数据（Fabric profile JSON、Forge/NeoForge 的 version.json 与 install_profile.json）拼出文件 URL，经 SDK 的普通 HTTP 下载能力或启动器自身的 HTTP 客户端获取；SDK 对「非一等」（没有本地种子/缓存命中的文件）只作为普通 HTTP 下载器，不做种子协议处理。
- 镜像：长尾文件的镜像映射沿用 NSCL 的 `web_seed_mirrors` 挂载表（按 host 给出镜像基地址），由应用层按挂载表展开；未配置镜像或镜像不可用时直连官方源。直连官方 maven 可接受：没有 NodeStone 时这部分流量本来就全部落在官方源。
- 完整性校验归应用层：Forge/NeoForge 用上游元数据里的 `sha1`（artifact 只有 `path`/`sha1`/`size`/`url`，没有 `sha256`）；Fabric 的 `fabric-loader` 与 `intermediary` 在上游 profile JSON 中无任何哈希字段，由应用层自行决定校验策略（例如首次下载后按 TOFU 记录）。
- `assets.direct_file` 只用于极少数必须快速分发的小文件：`nsci` 索引文档，以及 profile JSON / `<version>.json` 等 manifest 小清单；不承载长尾载荷。
- 上游自维护的镜像清单（可选读取，与 NSCL 挂载表互补）：Forge `install_profile.json` 的 `mirrorList` 为 `https://files.minecraftforge.net/mirrors-2.0.json`；NeoForge 为 `https://mirrors.neoforged.net`。
