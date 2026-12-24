# NCP 推荐镜像源（实测）

本文档记录 2026-12-07 对官方资源源与候选镜像的 `Range: bytes=0-1023` 探测结果，给出打包端可直接粘入 `latest.json` 的 `web_seed_mirrors` 配置。挂载表语法以 NCP-Mirror 为准；元数据源镜像属于 `provider.urls` 层，不在本文件范围内。

## 1. 判定标准

- 可作 WebSeed 镜像需同时满足：HTTP 状态 `206`、`Content-Range: bytes 0-1023/<total>`、`<total>` 与官方源同构件的 total 完全一致。
- 不可用：`200` 且 `Transfer-Encoding: chunked`、无 `Content-Length` 与 `Content-Range`；或 `200` 全文件响应用于 Range 请求且无 `Content-Range`；或 `403` / `404`。
- 需条件可用：满足 206 + CR + total，但依赖 UA 或 Cookie；客户端无法提供该条件时按不可用处理。
- 需剥前缀：官方 `subpath` 含镜像路径不接纳的段（如 `releases/`），须在挂载项用 `from` 前缀剥掉后才命中 206 + CR。
- 重定向：记录首跳状态与跳数；只有末跳满足 206 + CR + total 才判可用。末跳为官方主机则不计入分流收益。
- 限流：响应含 `X-RateLimit-*` 时记录阈值，高频 WebSeed 请求受该阈值约束。

## 2. 测量方法

测量时间：2026-12-07。官方 total 基准取自同一次测量的官方源响应。

curl 一行式（带 Cookie jar 与重定向跟踪，以 NJU 的 fabric-loader 为例）：

```bash
curl -sS -D - -o /dev/null -r 0-1023 -A 'Mozilla/5.0' -c jar.txt -b jar.txt -L --max-redirs 5 \
  'https://mirror.nju.edu.cn/bmclapi/net/fabricmc/fabric-loader/0.16.14/fabric-loader-0.16.14.jar'
```

python 批量脚本（stdlib，无需第三方依赖）：

```python
import http.client, ssl, urllib.parse

CTX = ssl.create_default_context()
TARGETS = [
    "https://piston-data.mojang.com/v1/objects/<hash>/client.jar",
    "https://mirror.nju.edu.cn/bmclapi/net/fabricmc/fabric-loader/0.16.14/fabric-loader-0.16.14.jar",
]

def probe(url, ua="", cookie=""):
    cur, hops = url, 0
    while True:
        p = urllib.parse.urlsplit(cur)
        conn = http.client.HTTPSConnection(p.hostname, context=CTX, timeout=20)
        h = {"Host": p.hostname, "Range": "bytes=0-1023", "Accept-Encoding": "identity"}
        if ua:
            h["User-Agent"] = ua
        if cookie:
            h["Cookie"] = cookie
        conn.request("GET", p.path, h)
        r = conn.getresponse()
        info = dict(
            status=r.status,
            cr=r.getheader("Content-Range"),
            cl=r.getheader("Content-Length"),
            host=p.hostname,
            cookie=[v for k, v in r.getheaders() if k.lower() == "set-cookie"],
            rate={k: v for k, v in r.getheaders() if k.lower().startswith("x-ratelimit")},
        )
        r.read(2048)
        loc = r.getheader("Location")
        conn.close()
        if 300 <= r.status < 400 and loc and hops < 5:
            hops += 1
            cur = urllib.parse.urljoin(cur, loc)
            continue
        return dict(info, redirects=hops, url=cur)

for u in TARGETS:
    for ua, ck in [("", ""), ("Mozilla/5.0", ""), ("", "bcheck=true"), ("Mozilla/5.0", "bcheck=true")]:
        print(u, ua or "-", ck or "-", probe(u, ua, ck))
```

判读方式：先看末跳状态码与 `Content-Range`，再比对 `<total>` 与官方基准；`302` 链记录跳数与末跳主机；`Set-Cookie: bcheck=true` 与浏览器式 UA 同时出现记为需 Cookie；`X-RateLimit-*` 单独记阈值。UA 维度取"无 UA"与 `Mozilla/5.0` 两次，另以 `libtorrent/2.0.11.0` 作客户端对照。

官方 total 基准：manifest 280945、client.jar 28335587、asset 9101、logging 15343、slf4j 69435、fabric-loader 1416842、forge installer 9111901、neoforge universal 3516015。

## 3. 实测结果

表中 CR 列的数字为 `Content-Range` 中的 `<total>`；标记"一致"表示与官方基准一致。UA 列中"非浏览器直 206"指无 UA 与 `libtorrent/2.0.11.0` 均直接 206。

| 构件 | 镜像 | 状态码 | Content-Range | 重定向 | Cookie | UA | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| version_manifest_v2.json | 官方 piston-meta | 206 | bytes 0-1023/280945 一致 | 0 | 无 | 无要求 | 基准 |
| version_manifest_v2.json | bmclapi2 同路径 | 无 UA：200 chunked；Mozilla/libtorrent：206 | 无 UA 无 CR；有 UA bytes 0-1023/280945 一致 | 1 | 无 | 需非浏览器 UA | 需条件 |
| version_manifest_v2.json | NJU `/bmclapi/mc/game/...` | 404 | — | 0 | 带 Cookie 仍 404 | — | 不可用 |
| version_manifest_v2.json | cernet `/bmclapi/mc/game/...` | 403；Mozilla 302→403 | — | 0/1 | 无效 | — | 不可用 |
| client.jar | 官方 piston-data | 206 | bytes 0-1023/28335587 一致 | 0 | 无 | 无要求 | 基准 |
| client.jar | bmclapi2 同路径 | 302→官方 206 | bytes 0-1023/28335587 一致 | 1 | 无 | 无要求 | 206 但末跳官方，不减负 |
| client.jar | NJU `/bmclapi/v1/objects/...` | 404 | — | 0 | 带 Cookie 仍 404 | — | 不可用 |
| client.jar | cernet `/bmclapi/v1/objects/...` | 403 | — | 0 | 无效 | — | 不可用 |
| asset `icons/icon_128x128.png` | 官方 resources | 206 | bytes 0-1023/9101 一致 | 0 | 无 | 无要求 | 基准 |
| asset | bmclapi2 `/assets/<ab>/<hash>` | 302→bmclapi CDN 206 | bytes 0-1023/9101 一致 | 1 | 无 | 无要求 | 可用（带 X-RateLimit） |
| asset | NJU `/bmclapi/assets/...` 与 `/bmclapi/<ab>/...` | 404 | — | 0 | 带 Cookie 仍 404 | — | 不可用 |
| asset | cernet `/bmclapi/assets/...` | 403 | — | 0 | 无效 | — | 不可用 |
| logging-1.1.1.jar | 官方 libraries | 206 | bytes 0-1023/15343 一致 | 0 | 无 | 无要求 | 基准 |
| logging-1.1.1.jar | bmclapi2 `/maven/com/mojang/...` | 302→bmclapi CDN 206 | bytes 0-1023/15343 一致 | 1 | 无 | 无要求 | 可用（命中缓存，带 X-RateLimit） |
| logging-1.1.1.jar | NJU `/bmclapi/com/mojang/...` | 404 | — | 0 | 带 Cookie 仍 404 | — | 不可用 |
| logging-1.1.1.jar | cernet `/bmclapi/com/mojang/...` | 403 | — | 0 | 无效 | — | 不可用 |
| logging-1.1.1.jar | Maven Central | 404 | — | 0 | 无效 | — | 不可用 |
| logging-1.1.1.jar | Google Maven | 404 | — | 0 | 无效 | — | 不可用 |
| slf4j-api-2.0.16.jar | 官方 libraries | 206 | bytes 0-1023/69435 一致 | 0 | 无 | 无要求 | 基准 |
| slf4j-api-2.0.16.jar | bmclapi2 `/maven/org/...` | 302→cernet→USTC 200 全文件 | 无 CR | 2 | 无 | libtorrent UA 得 200 全文件；Mozilla 403 | 不可用 |
| slf4j-api-2.0.16.jar | NJU `/bmclapi/org/...` | 206 | bytes 0-1023/69435 一致 | 0 | Mozilla UA 需 `bcheck=true` | 非浏览器直 206 | 可用（需条件） |
| slf4j-api-2.0.16.jar | cernet `/bmclapi/org/...` | 403；libtorrent UA 200 全文件 | 无 CR | 1 | 无效 | libtorrent UA 得 200 全文件 | 不可用 |
| fabric-loader-0.16.14.jar | 官方 maven.fabricmc | 206 | bytes 0-1023/1416842 一致 | 0 | 无 | 无要求 | 基准 |
| fabric-loader-0.16.14.jar | bmclapi2 `/maven/net/fabricmc/...` | 302→cernet→USTC 200 全文件 | 无 CR | 2 | 无 | libtorrent UA 得 200 全文件；Mozilla 403 | 不可用 |
| fabric-loader-0.16.14.jar | NJU `/bmclapi/net/fabricmc/...` | 206 | bytes 0-1023/1416842 一致 | 0 | Mozilla UA 需 `bcheck=true` | 非浏览器直 206 | 可用（需条件） |
| fabric-loader-0.16.14.jar | cernet `/bmclapi/net/fabricmc/...` | 403；libtorrent UA 200 全文件 | 无 CR | 1 | 无效 | libtorrent UA 得 200 全文件 | 不可用 |
| forge-1.21.4-54.1.22-installer.jar | 官方 maven.minecraftforge | 206 | bytes 0-1023/9111901 一致 | 0 | 无 | 无要求 | 基准 |
| forge installer | bmclapi2 `/maven/net/minecraftforge/...` | 302→cernet→USTC 200 全文件 | 无 CR | 2 | 无 | libtorrent UA 得 200 全文件；Mozilla 403 | 不可用 |
| forge installer | NJU `/bmclapi/net/minecraftforge/...` | 206 | bytes 0-1023/9111901 一致 | 0 | Mozilla UA 需 `bcheck=true` | 非浏览器直 206 | 可用（需条件） |
| forge installer | cernet `/bmclapi/net/minecraftforge/...` | 403；libtorrent UA 200 全文件 | 无 CR | 1 | 无效 | libtorrent UA 得 200 全文件 | 不可用 |
| neoforge-21.4.161-universal.jar（含 `releases/`） | 官方 maven.neoforged | 206 | bytes 0-1023/3516015 一致 | 0 | 无 | 无要求 | 基准 |
| neoforge universal | bmclapi2 `/maven/releases/...` | 404 | — | 0 | 无效 | — | 不可用 |
| neoforge universal | bmclapi2 `/maven/net/neoforged/...`（剥 `releases/`） | 302→cernet→USTC 200 全文件 | 无 CR | 2 | 无 | libtorrent UA 得 200 全文件 | 不可用 |
| neoforge universal | NJU `/bmclapi/releases/...`（含 `releases/`） | 404 | — | 0 | 无效 | — | 不可用 |
| neoforge universal | NJU `/bmclapi/net/neoforged/...`（剥 `releases/`） | 206 | bytes 0-1023/3516015 一致 | 0 | Mozilla UA 需 `bcheck=true` | 非浏览器直 206 | 可用（挂载项 `from: "releases/"`） |
| neoforge universal | cernet `/bmclapi/net/neoforged/...` | 403；libtorrent UA 200 全文件 | 无 CR | 1 | 无效 | libtorrent UA 得 200 全文件 | 不可用 |
| meta `v2/versions/loader/1.21.4` | 官方 meta.fabricmc | 200 chunked | 无 CL、无 CR | 0 | 无 | 无要求 | 不可用（元数据） |
| meta `v2/versions/loader/1.21.4` | bmclapi2 `/fabric-meta/...` | 200 | CL 403856，无 CR | 0 | 无 | 无要求 | 不可用（元数据） |
| meta `v2/versions/loader/1.21.4/0.16.14/profile/json` | 官方 meta.fabricmc | 200 chunked（忽略 `Range`） | 无 CL、无 CR | 0 | 无 | 无要求 | 不可用（元数据） |
| meta `v2/versions/loader/1.21.4/0.16.14/profile/json` | bmclapi2 `/fabric-meta/...` | 200（CL 2849，忽略 `Range`） | 无 CR | 0 | 无 | 无要求 | 不可用（元数据） |

三类结论归纳：

- 可用（无条件）：官方源 8 个构件全部满足 206 + CR + total；bmclapi2 `/assets/<ab>/<hash>` 与 bmclapi2 `/maven/com/mojang/...`（缓存命中）满足 206 + CR + total，响应带 `X-RateLimit-*`。
- 需条件：NJU 的 slf4j、fabric-loader、forge installer、neoforge universal 四个构件满足 206 + CR + total；非浏览器 UA 直接命中，浏览器式 UA 触发 `bcheck=true` 挑战，带该 Cookie 后恢复 206。NeoForge 另需剥掉 `releases/`。bmclapi2 的 manifest 需非浏览器 UA；其 client.jar 仅 302 回官方。
- 不可用：cernet 各路径为 403 或 200 全文件（无 CR）；NJU 的 `com/mojang/`、assets、piston 路径为 404；Maven Central 与 Google Maven 的 `com/mojang` 为 404；bmclapi2 `/maven/` 多数构件经 cernet→USTC 得到 200 全文件；bmclapi2 piston-meta 无 UA 时为 200 chunked；四处 fabric meta（loader 版本列表与 profile JSON，官方与 bmclapi2）均为 200 且忽略 `Range`、无 CR。

## 4. 各命名空间的推荐配置

下列 JSON 为 `web_seed_mirrors` 的值，可直接粘入对应命名空间的 `latest.json`。官方源始终保留，镜像作为附加 WebSeed。下列配置只使用挂载项的 `from`（省略即 `""`，匹配全部 `subpath`）、`to`、`note` 字段：每个文件按 `subpath` 取最长 `from` 匹配的唯一挂载项；`to: []` 明确不镜像；不使用正则、字符串简写、优先级或排除规则。

上游自维护的镜像清单可供客户端可选读取（与本节挂载表互补）：Forge `install_profile.json` 的 `mirrorList` 为 `https://files.minecraftforge.net/mirrors-2.0.json`；NeoForge 为 `https://mirrors.neoforged.net`。

`minecraft`：

```json
{
  "libraries.minecraft.net": [
    {
      "from": "com/mojang/",
      "to": [],
      "note": "NJU 对 com/mojang 组返回 404，明确不镜像；仅用官方源"
    },
    {
      "from": "",
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "其余库实测 206 且 total 与官方一致；浏览器式 UA 需 bcheck=true Cookie"
    }
  ],
  "resources.download.minecraft.net": [
    {
      "to": ["https://bmclapi2.bangbang93.com/assets"],
      "note": "assets 对象 302 到 bmclapi CDN 后 206，total 9101 与官方一致；响应带 X-RateLimit"
    }
  ]
}
```

理由：`libraries.minecraft.net` 的 `com/mojang/` 组在 NJU 为 404，故用更长的 `from` 挂载项配 `to: []` 明确不镜像，其余路径由空 `from` 挂到 NJU；assets 仅 bmclapi2 命中。piston 类镜像末跳回官方或 chunked，不配置。

`modloader_fabric`：

```json
{
  "maven.fabricmc.net": [
    {
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "fabric-loader-0.16.14.jar 实测 206，total 1416842 与官方一致；同 host 同路径族覆盖其余库，未逐一复测"
    }
  ],
  "libraries.minecraft.net": [
    {
      "from": "com/mojang/",
      "to": [],
      "note": "NJU 对 com/mojang 组返回 404，明确不镜像；仅用官方源"
    },
    {
      "from": "",
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "共享库，配置同 minecraft 命名空间"
    }
  ]
}
```

理由：fabric-loader 在 bmclapi2 `/maven/` 经 cernet→USTC 得 200 全文件（无 CR），NJU 直接 206，故选 NJU。`meta.fabricmc.net` 的 profile JSON 虽在种子 `file tree` 内，但官方与 bmclapi2 `/fabric-meta/` 对它均返回 200 且忽略 `Range`（无 206、无 `Content-Range`），不可作 WebSeed，故不配置镜像；该文件只能通过 BT P2P 获取。

`modloader_forge`：

```json
{
  "maven.minecraftforge.net": [
    {
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "forge-1.21.4-54.1.22-installer.jar 实测 206，total 9111901 与官方一致"
    }
  ],
  "libraries.minecraft.net": [
    {
      "from": "com/mojang/",
      "to": [],
      "note": "NJU 对 com/mojang 组返回 404，明确不镜像；仅用官方源"
    },
    {
      "from": "",
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "共享库，配置同 minecraft 命名空间"
    }
  ]
}
```

理由：forge installer 在 bmclapi2 `/maven/` 得 200 全文件（无 CR），NJU 206；安装器本地生成的 `downloads.artifact.url` 为空串，不在文件树内。

`modloader_neoforge`：

```json
{
  "maven.neoforged.net": [
    {
      "from": "releases/",
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "官方 subpath 含 releases/，NJU 镜像路径不含；剥掉后实测 206，total 3516015 与官方一致"
    }
  ],
  "libraries.minecraft.net": [
    {
      "from": "com/mojang/",
      "to": [],
      "note": "NJU 对 com/mojang 组返回 404，明确不镜像；仅用官方源"
    },
    {
      "from": "",
      "to": ["https://mirror.nju.edu.cn/bmclapi"],
      "note": "共享库，配置同 minecraft 命名空间"
    }
  ]
}
```

理由：不剥 `releases/` 时 bmclapi2 与 NJU 均 404；剥掉后仅 NJU 命中 206。`maven.neoforged.net` 仅匹配 `releases/` 前缀，其它路径没有匹配项，不产生镜像 URL。neoform zip 同 host 路径族未逐一复测。

## 5. 已知缺口

- **NJU Cookie 挑战与 libtorrent WebSeed 无 Cookie jar**：浏览器式 UA 触发 302 自重定向（6 次后终止）并下发 `Set-Cookie: bcheck=true`；无 UA 与 `libtorrent/2.0.11.0` 直接 206。影响：若客户端改用浏览器式 UA 且无 Cookie jar，会陷入 302 环，WebSeed 失败。建议：客户端保留非浏览器 UA；需要浏览器式 UA 时经自建网关携带 `bcheck=true`，或由引擎提供 Cookie 支持。
- **NJU 缺 `com/mojang`**：`com/mojang/logging/1.1.1/logging-1.1.1.jar` 在 NJU 正确路径下仍为 404，Maven Central 与 Google Maven 同为 404。影响：该组只有官方源可稳定提供，bmclapi2 缓存命中为附加项。建议：以官方源为主，不把该组挂到 NJU；配置中用 `from: "com/mojang/"` 且 `to: []` 的挂载项覆盖同 host 的空 `from` 兜底项，如需附加镜像，单独评估 bmclapi2 `/maven/` 的缓存命中可用性。
- **bmclapi2 piston-meta chunked**：`bmclapi2/mc/game/version_manifest_v2.json` 无 UA 时为 200 chunked、无 CL/CR；有 UA 时为 206。影响：无 UA 请求不能作为 WebSeed。建议：不把 manifest 放进 WebSeed 配置；元数据源镜像在 `provider.urls` 层处理。
- **bmclapi2 `/maven/` 仅 302 到 cernet，限流取决于对端**：首跳 302 到 `mirrors.cernet.edu.cn/bmclapi/...`，再 302 到 `chinanet.mirrors.ustc.edu.cn`；无 UA/Mozilla UA 得 403，`libtorrent/2.0.11.0` 得 200 全文件（无 CR）。影响：不能作为满足 206 + CR 的镜像；对端状态决定成功率。建议：maven 组优先用 NJU；bmclapi2 `/maven/` 只作为观测项，不写入推荐配置。
- **限流阈值**：bmclapi2 响应带 `X-RateLimit-Limit-short: 10`、`X-RateLimit-Reset-short: 60`、`X-RateLimit-Limit-long: 1000`、`X-RateLimit-Reset-long: 3600`（本次测得 `Remaining-short` 9、`Remaining-long` 999）。影响：高频 WebSeed 请求会触及短窗 10 次/60 秒限制。建议：每 host 的 `to` 只保留 1 个基地址，官方源为主，不把多个命中同一后端的镜像同时展开。

## 6. 复测方法

- 重跑：按第 2 节的 curl 一行式或 python 脚本，逐条替换 `TARGETS` 为本文件第 3 节表格中的 URL；同时测官方源取新 total。记录状态码、`Content-Range`、重定向跳数、Set-Cookie、`X-RateLimit-*`、最终主机。
- 更新：任一镜像的状态码、CR 或 total 发生变化即更新第 3 节表格；total 以官方源为准，镜像 total 不一致时判不可用并调整第 4 节挂载项。新增命名空间或 loader 版本时按同法测量后再加入配置。
- 频率：每次版本发布前复测；收到可用性反馈或上游公告后立即复测；例行按月复测。
- 引用：引用本文件配置前先按上述方法复测，不直接沿用历史结论。

本文档的可用性结论随上游变化，引用前请复测。
