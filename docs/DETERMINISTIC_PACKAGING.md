# NCP 确定性打包规范（ncp-pack-policy/1）

本规范定义 NCP 种子打包的确定性约束，策略标识为 `ncp-pack-policy/1`；`piece length` 等策略参数随策略配置一同参与确定性定义。规范性措辞与 [协议规范](PROTOCOL_SPECIFICATION.md) 一致。

## 1 定义与适用范围

- **确定性**：给定同一份上游输入集合与同一份策略配置（`ncp-pack-policy/1` 及 `piece length` 等参数），任意实现、任意机器、任意时间打包产出的 `.torrent` 字节完全相同。
- **InfoHash 一致是推论**：BT v2 的 InfoHash 为 Bencode 编码后 `info` 字典的 SHA-256。`info` 字节一致，则 InfoHash 必然一致；规范直接约束的是字节，不反过来用 InfoHash 反推字节。
- **适用范围**：NCP 全部 BT v2（BEP-52）种子，含 `minecraft` 与各 modloader 命名空间。直出单文件（`assets.direct_file`）不属于种子打包，不适用本规范。
- 上游资源在纳入种子前按本节闭包固定；下载失败或字段缺失的条目视为不在闭包内，构建必须失败而非静默跳过。

## 2 输入闭包

打包范围由下表逐条固定。「纳入」指进入种子 `info["file tree"]`，「排除」指不进入种子。

| 条目 | 判定 | 说明 |
| :--- | :--- | :--- |
| `version_manifest_v2.json` | 排除（走 `assets.direct_file`） | 它是版本入口清单：URL 固定、内容随发版高频更新、自身无需展开下游子文件映射，按 NSCL 直出语义作为独立单文件投递；纳入种子会使入口随每次发版触发整包重打包。 |
| 每个纳入版本的 `<version>.json` | 纳入 | 需经种子 `file tree` 展开子文件映射，不能直出。 |
| 该版本 `assetIndex` 指向的 JSON | 纳入 | 同上；`objects` 依赖由此展开。 |
| `downloads.client` jar | 纳入（缺省） | 客户端运行所需。 |
| `downloads.server` | 排除（缺省） | 服务端运行产物，非客户端分发范围。 |
| `libraries[].downloads.artifact` | 全部纳入 | 每条依赖的主构件均纳入。 |
| `libraries[].downloads.classifiers.*` | 全部纳入 | 全部 classifier 构件均纳入。 |
| asset index 的 `objects[*]` | 去重后全部纳入 | 以内容 SHA-1 去重后全部纳入。 |
| `logging.client.file` | 纳入 | 客户端日志配置。 |
| `javaVersion` 的 JRE 组件 | 排除 | JRE 由用户自行安装，不属于资源分发闭包。 |
| 任何本地生成物 | 排除 | 如安装器 processor 生成的 `client.jar`、补丁产物、缓存临时文件；这类文件无上游固定 URL 与固定 SHA-1，无法进入确定性闭包。 |
| 同一 URL | 只入一条 | 以规范化后的 `url:` NSFID（由 `file tree` 重建）为键去重。 |
| 同一 SHA-1 | 只保留一条 | 内容相同的文件合并为一个 `file tree` 叶节点。 |

去重键同时施加于「规范化 URL」与「内容 SHA-1」两个维度：URL 相同视为同一资源，SHA-1 相同视为同一内容；任一维度命中即合并。

## 3 排序与去重

- `info["file tree"]` 各层字典键一律按 **UTF-8 原始字节序**排列，不依赖插入顺序或枚举顺序。
- 路径第一级为官方源主机名（小写；含非默认端口时为 `host:port`），其余各级为百分号解码后的**原始 UTF-8 字符串**，不预编码。
- **同路径冲突裁决**：两条来源映射到同一路径但内容不同（SHA-1 不同）时，保留内容 SHA-1 十六进制字典序最小者，其余丢弃；SHA-1 相同则直接合并。该裁决只依赖内容，与遍历、下载、并发完成顺序无关。
- 构建日志只用于诊断，不写入种子；不得把日志内容作为裁决输入。

## 4 Bencode 规范化

| 规则 | 规定做法 |
| :--- | :--- |
| 字典键排序 | 所有字典（含嵌套）按键的原始字节序排序；排序在写入长度前缀之前完成。 |
| 整数形式 | 最简十进制，无前导零、无 `+` 号，`0` 不写作 `-0`。 |
| 字符串形式 | `<len>:<bytes>`，字节为原始 UTF-8，不加填充、不加终止符。 |
| 无用字段 | 不写空字符串值字段与未约定的可选字段；规范要求必写的空字典（如 `piece layers`）仍须写出。 |
| `piece layers` 排序 | 其键为各文件的 `pieces root`（32 字节 SHA-256 Merkle 根，与 InfoHash 同属内容寻址摘要），一律按原始字节序排序；跨种子聚合场景下若以 InfoHash 为键，同样按原始字节序。 |
| 文件名编码 | 文件名与目录段以原始 UTF-8 存入 `file tree`，不做百分号预编码（预编码会被 BT 客户端 WebSeed 二次转义）。 |
| 结构固定 | 字段集合由 policy 固定，实现不得增删 `info` 键；`announce` 等顶层字段同样固定。 |

## 5 禁止的非确定性来源

| 字段／行为 | 为什么破坏确定性 | 规定做法 |
| :--- | :--- | :--- |
| `creation date` | 记录打包时刻，同一输入在不同时间产出不同字节 | 不写该字段 |
| `created by` | 若含版本号、构建号或机器名，跨实现与跨构建不同 | 固定常量 `NodeStone Packer`，不带版本号 |
| `comment` | 自由文本，各实现写法不一 | 不写 |
| `publisher` | 自由文本 | 不写 |
| `publisher-url` | 自由文本 | 不写 |
| `md5sum` | 可选字段，实现是否写入与计算口径不一 | 不写 |
| `encoding` | 编码声明写法依实现而异，与原始 UTF-8 存储冲突 | 不写 |
| 顶层 `url-list` | provider 相关，随部署环境变化 | 打包器不写；发布环节可在策略产物之外注入（不参与确定性比对） |
| 文件系统枚举顺序 | `readdir`／`os.listdir` 顺序依文件系统与平台而异，直接决定 `file tree` 键序 | 收集全部条目后按 UTF-8 字节序显式排序 |
| 绝对路径 | 含构建机目录与用户名，跨机器不同 | `file tree` 只存第一级目录（`host` 或 `host:port`）与相对路径段 |
| 主机名 | 构建机 hostname 若写入字段会随机器变化 | 只写来自上游 URL 的官方源主机（含非默认端口时为 `host:port`），不写构建机标识 |
| 用户名 | 家目录、用户目录路径泄露构建环境 | 不写入任何字段 |
| locale | 排序与大小写折叠受 locale 影响（如 Turkish `i`） | 一律按原始字节序比较，不用 locale 相关排序 |
| 大小写折叠 | `str.lower()` 等依赖 Unicode 版本与实现 | 主机名按 ASCII 规则固定转小写，其余字符串原样保留 |
| 并发顺序抖动 | 多线程下载／哈希完成顺序不固定，影响插入顺序 | 结果与完成顺序解耦：全部收集后统一排序、统一裁决 |

## 6 策略常量与参数

| 项 | 值 |
| :--- | :--- |
| `piece length` | 策略参数，推荐 `65536`（64 KiB），不强制；确定性比对要求实现采用相同取值 |
| `meta version` | `2` |
| `announce` | `https://tracker.nodest.one/announce`（固定常量） |
| `announce-list` | 写；单层列表，含上述 `announce` |
| `created by` | `NodeStone Packer`（固定常量，不带版本号） |
| `creation date` | 不写 |
| 顶层 `url-list` | 打包器不写；发布环节可在策略产物之外注入（不参与确定性比对） |
| `info["ns-schemes"]` | 缺省 `["https://"]`，写入 `info` |
| `info["ns-mirrors"]` | 不写；镜像表放在 NSCL `web_seed_mirrors` |
| 顶层 `piece layers` | 必写；无大于 `piece length` 的文件时写空字典 |

`piece layers` 的体积依据与 `piece length` 取舍见 [PENDING](PENDING.md) 的 P-5。

## 7 校验与回归

- 打包器**必须**提供 `--print-infohash`：以十六进制小写输出 64 位 InfoHash。
- 打包器**必须**提供 `--verify <torrent>`：重建 `info` 字节、校验 InfoHash 与 `piece layers` 完整性，报告通过或失败。
- 跨实现一致性测试：同一 fixture 与同一策略参数在两套实现各跑一次，比对 (a) InfoHash 字符串相等；(b) `.torrent` 文件 SHA-256 相等。两项同时相等才判定一致。
- 跨实现比对范围是 `ncp-pack-policy/1` 产出的字节；若发布环节在产物之外注入了顶层 `url-list`，比对须在注入前进行，或排除该字段。
- 最小 2 文件 fixture 的构造方法（内容直接取字节字面量，无需下载）：

| 文件（`file tree` 路径） | 内容 | 长度（字节） | SHA-256 |
| :--- | :--- | ---: | :--- |
| `example.invalid/a.txt` | `b"hello\n"` | 6 | `5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03` |
| `example.invalid/b.txt` | `b"world\n"` | 6 | `e258d248fda94c63753607f7c4494ee0fcbe92f1a76bfdac795c9d84101eb317` |

两文件均小于 `piece length`，故 `piece layers` 为空字典。下表期望值由第 8 节参考实现现场算出（复算命令见该节），用于跨实现比对：

| 量 | 值 |
| :--- | :--- |
| InfoHash | `eff268a944a43a1a9e1235f4fc37bc342f8ac6f0c8f03fd242953ad511982633` |
| `.torrent` 字节数 | `429` |
| `.torrent` SHA-256 | `d067b04775eb4bf45403d9e8762bfdc6f4856e775ae431da7a9a78ea7a92575a` |

- 回归集还应覆盖路径含 `! * ( )`、空格、非 ASCII、大小写混合，以及输入 URL 带 `%HH` 预编码的用例。

## 8 参考实现

以下为自包含 Python 标准库实现，演示 Bencode 编码、BT v2 `info` 构造与 SHA-256 计算；其 `main` 即 `--print-infohash` 的最小形态。`pieces_root` 仅处理单块文件，与本 fixture 匹配；大于 `piece length` 的文件需实现完整多层 Merkle 并写入 `piece layers`。

```python
# ncp_fixture.py —— ncp-pack-policy/1 最小 fixture 参考实现（仅标准库）
import hashlib

BLOCK = 16384               # BEP-52 固定块大小
PIECE_LENGTH = 65536        # 推荐值；确定性比对要求双方参数相同
FILES = {                   # 最小 2 文件 fixture
    "a.txt": b"hello\n",
    "b.txt": b"world\n",
}
HOST = "example.invalid"    # fixture 占位主机名


def sha256(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()


def bencode(x):
    if isinstance(x, bool):
        raise TypeError("bool is not a Bencode type")
    if isinstance(x, int):
        return b"i" + str(x).encode("ascii") + b"e"
    if isinstance(x, str):
        x = x.encode("utf-8")
    if isinstance(x, bytes):
        return str(len(x)).encode("ascii") + b":" + x
    if isinstance(x, (list, tuple)):
        return b"l" + b"".join(bencode(v) for v in x) + b"e"
    if isinstance(x, dict):
        pairs = [(k.encode("utf-8") if isinstance(k, str) else k, v)
                 for k, v in x.items()]
        pairs.sort(key=lambda kv: kv[0])          # 字典键按原始字节序
        return b"d" + b"".join(bencode(k) + bencode(v) for k, v in pairs) + b"e"
    raise TypeError(type(x))


def pieces_root(data: bytes) -> bytes:
    """BEP-52 单块文件 Merkle 根；本 fixture 两文件均小于块大小。"""
    return sha256(data)                            # 单叶即根；短块不补数据


def build_info():
    tree = {HOST: {}}
    for name, data in sorted(FILES.items()):      # 按 UTF-8 字节序显式排序
        tree[HOST][name] = {
            "": {
                "length": len(data),
                "pieces root": pieces_root(data),
            }
        }
    return {
        "file tree": tree,
        "meta version": 2,
        "name": "ncp-fixture",
        "ns-schemes": ["https://"],
        "piece length": PIECE_LENGTH,
    }


def build_torrent(info):
    return {
        "announce": "https://tracker.nodest.one/announce",
        "announce-list": [["https://tracker.nodest.one/announce"]],
        "created by": "NodeStone Packer",          # 固定常量，不带版本号
        "info": info,
        "piece layers": {},                        # 两文件均 <= piece length
    }


if __name__ == "__main__":
    info = build_info()
    torrent_bytes = bencode(build_torrent(info))
    for name, data in sorted(FILES.items()):
        print(f"{name} length={len(data)} sha256={sha256(data).hex()}")
    print("infohash=" + sha256(bencode(info)).hex())
    print("torrent_sha256=" + sha256(torrent_bytes).hex())
```

**复算命令**：将本节代码块保存为 `ncp_fixture.py`，执行 `python ncp_fixture.py`；输出的 `infohash` 与 `torrent_sha256` 应与第 7 节期望值一致。`--verify <torrent>` 的实现为：读取 `.torrent`、按同一 `bencode` 重建顶层字典、取 `info` 重新编码算 InfoHash，并与输入种子比对字节与 `piece layers`。

## 9 与镜像的关系

镜像表放在 NSCL 顶层 `web_seed_mirrors`、不写进种子 `info`，修改镜像不改变 InfoHash（见 [协议规范](PROTOCOL_SPECIFICATION.md) 第 2、3 节与 [推荐镜像源](mirrors/RECOMMENDED_MIRRORS.md)）。
