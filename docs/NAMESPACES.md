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
- 清单路径遵循 `<provider>/v012/<namespace>/latest.json`。客户端 provider 列表示例：

```json
[
  {
    "namespace": "minecraft",
    "urls": ["https://compass.nodest.one/v012/minecraft/latest.json"]
  },
  {
    "namespace": "modloader_fabric",
    "urls": ["https://compass.nodest.one/v012/modloader_fabric/latest.json"]
  },
  {
    "namespace": "modloader_forge",
    "urls": ["https://compass.nodest.one/v012/modloader_forge/latest.json"]
  },
  {
    "namespace": "modloader_neoforge",
    "urls": ["https://compass.nodest.one/v012/modloader_neoforge/latest.json"]
  }
]
```

## 2 拆分理由

| 维度 | 说明 |
| :--- | :--- |
| 上游主机 | 原版资源在 `piston-meta.mojang.com`／`piston-data.mojang.com`／`libraries.minecraft.net`／`resources.download.minecraft.net`；Fabric 在 `meta.fabricmc.net`／`maven.fabricmc.net`；Forge 在 `maven.minecraftforge.net`；NeoForge 在 `maven.neoforged.net`。`file tree` 第一级主机名不同，拆分后各命名空间的镜像重写规则互不干扰。 |
| 版本节奏 | Mojang 按大版本发版；Fabric loader 按 MC 版本滚动且单 MC 版本数多；Forge 与 NeoForge 各有独立发布节奏。 |
| revision 独立 | 各命名空间 `latest.json.revision` 单调递增且互不依赖；一个命名空间发版不推高另一个的修订号。 |
| 体积与周期 | 原版大版本种子为 GB 级、按大版本更新；modloader 各种子为 MB 级、按 loader 版本更新。拆分避免小改动触发大种子重打包。 |

## 3 种子粒度

- 粒度为 `<loader>-<mc>-full`：`fabric-<mc>-full`、`forge-<mc>-full`、`neoforge-<mc>-full`。
- 每个 MC 版本一颗种子，内含该 MC 下纳入的全部 loader 版本。
- 理由：共享库占体积主体，同种子内按 URL 与 SHA-1 去重可摊薄重复；避免 Fabric 单 MC 255 个 loader 版本炸成 255 颗种子。
- 体积估算（去重后，量级值）：

| 命名空间 | 单 MC 种子典型构成 | 单 MC 量级 | 全集去重后 |
| :--- | :--- | :--- | :--- |
| `modloader_fabric` | profile JSON + 全部库 jar | profile 数 KB，约 1 MB 级 | 39 个 MC 最大 stable：profile 合计 111 KB、唯一库 41 个 23.7 MB，合计 23.8 MB |
| `modloader_forge` | installer + 全部库 jar | installer 9.1 MB + 唯一库 49 个 15.9 MB，约 25 MB | 41 个 recommended：installer 263 MB + 唯一库 221 MB，约 484 MB；maven 全量 5107 版约 30 GB |
| `modloader_neoforge` | installer + 全部库 jar | installer 7.2 MB + 唯一库 47 个 14.0 MB，约 21 MB | 14 个 MC 最大版本：installer 89.9 MB + 唯一库 146.6 MB，约 236.6 MB |

## 4 Fabric

- loader 版本列表端点：`https://meta.fabricmc.net/v2/versions/loader/<mc>`。
- 完整 profile 端点：`https://meta.fabricmc.net/v2/versions/loader/<mc>/<loader>/profile/json`。
- 纳入：profile JSON 与其中列出的全部库 jar。
- `net.fabricmc:intermediary` 与 `net.fabricmc:fabric-loader` 两条库无 `sha256`／`size` 字段，须自行下载后计算 SHA-256 与长度再纳入。
- `file tree` 第一级为 `meta.fabricmc.net`（profile JSON）与 `maven.fabricmc.net`（库 jar）。
- `meta.fabricmc.net` 官方单次请求耗时较长；可用镜像加速，镜像配置按 [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md) 实测结果写入 NSCL，不写进种子。

## 5 Forge

- installer 入口 URL：`https://maven.minecraftforge.net/net/minecraftforge/forge/<mc>-<ver>/forge-<mc>-<ver>-installer.jar`。
- 版本选择用 `https://files.minecraftforge.net/net/minecraftforge/forge/promotions_slim.json` 的 `<mc>-latest` 或 `<mc>-recommended`，不使用 maven-metadata 的 `latest`。
- 纳入：`version.json` 与 `install_profile.json` 中列出的库均纳入。
- **必须排除** `net.minecraftforge:forge:<v>:client`：其 `downloads.artifact.url` 为空串，文件由官方安装器在本地生成，不存在可纳入种子闭包的上游固定 URL。
- `file tree` 第一级为 `maven.minecraftforge.net`。
- 部分老版本目录名带 MC 后缀（如 `1.7.10-10.13.4.1614-1.7.10`），拼接 installer URL 时应查 `maven-metadata.xml` 取最长前缀匹配的目录名，不得直接以 `<mc>-<ver>` 拼接。

## 6 NeoForge

- installer 入口 URL：`https://maven.neoforged.net/releases/net/neoforged/neoforge/<ver>/neoforge-<ver>-installer.jar`。
- 版本号 `A.B.C` 映射到 MC `1.<A>.<B>`，例如 `21.4.161` 对应 MC `1.21.4`。
- `neoform` zip 只在 `maven.neoforged.net`，随该命名空间纳入。
- 同样**必须排除** `net.minecraftforge:forge:<v>:client` 一类本地生成构件。
- `file tree` 第一级为 `maven.neoforged.net`。
- maven-metadata 的 `latest` 并非实际最大版本（如 `21.1.268`），按 MC 版本查找 `<mc_minor>.*` 的最大版本作为候选。

## 7 跨命名空间不去重

- 共享库（如 `libraries.minecraft.net` 上的 Mojang 库）在各命名空间、各种子中各存一份，不做跨命名空间去重。
- 这是协议层缺少命名空间级内容去重的已知代价，见 [PENDING](PENDING.md) 的 P-1；同名内容在不同 InfoHash 下无法互相复用。
- 同一命名空间、同一 MC 种子内部仍按 [确定性打包](DETERMINISTIC_PACKAGING.md) 的 URL 与 SHA-1 去重规则处理。

## 8 版本选择与体积控制

| 命名空间 | 建议纳入范围 | 理由 |
| :--- | :--- | :--- |
| `modloader_fabric` | 可全量（每 MC 全部 loader 版本） | 单版本体积小、共享库占主体；单 MC 255 个 loader 在种子内去重后增量有限 |
| `modloader_forge` | 仅 promo 与近若干版本 | maven 全量 5107 版 installer 约 30 GB，远超分发预算 |
| `modloader_neoforge` | 仅 promo 与近若干版本 | 无 promotion，按 MC 版本取 `<mc_minor>.*` 最大版本及近若干 |

`latest.json` 条目数量级：每个 modloader 命名空间的 `assets.torrents` 约 10^1～10^2 条（对 MC 版本数：Fabric 约 39、Forge 约 41、NeoForge 约 14，外加各自近若干版本），远低于 `minecraft` 的入口映射条目数；`nsci` 索引文档外置后，`latest.json` 体积按 500 KB 量级控制。

## 9 确定性

- 各命名空间种子同样受 [确定性打包](DETERMINISTIC_PACKAGING.md) 约束，策略标识 `ncp-pack-policy/1`。
- 镜像表写在各自 NSCL 的 `web_seed_mirrors`，不写进种子 `info`；改镜像不改 InfoHash。
- `file tree` 第一级主机名即 `web_seed_mirrors` 的 Key，各命名空间按本节所列官方源主机分别配置。
