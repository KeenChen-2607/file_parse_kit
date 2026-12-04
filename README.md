# xynx-file-parse

> 业务项目对接请看 **[对接文档 docs/integration.md](docs/integration.md)**。

**一个文件进，一棵结果树出。** 单文件解析库：把文件转成 Markdown，生成 L0（描述）/ L1（事实摘要）/ 关键词，所有产物上传到对象存储，返回每个节点的 URL。

库不写任何业务表、不做批次、不发通知。业务方拿到结果树，自己写进自己的表。

## 安装

```bash
uv add "xynx-file-parse[tos] @ git+<仓库地址>@v0.9.1"   # 或本地：uv add --editable ../file_parse_kit
```

系统依赖：解析 `.xls` 与导出 Excel 图表需要 LibreOffice（`soffice`）；没有时 `.xls` 会失败，图表会跳过。

## 用法

```python
from xynx_file_parse import FileParser, MinerUConverter, OpenAICompatLLM, TosStore

parser = FileParser(
    profile="profile.json",                                  # 项目级配置，所有文件共用
    store=TosStore.from_env(prefix="biz-a/parsed"),          # 或 TosStore.from_config({...})
    converter=MinerUConverter(base_url="http://.../api/v4", token="..."),
    llm=OpenAICompatLLM(api_base="https://.../v1", api_key="...",
                        models={"default": "model-a", "vision": "model-vl"}),
)

result = parser.parse("https://.../方案.docx")   # URL
result = parser.parse("/data/方案.docx")         # 本地路径
result = parser.parse(data, file_name="方案.docx")  # bytes 时 file_name 必填
result = parser.parse(url, language="en")        # 本次调用的输出语言，不传用 profile 的（默认 zh）
result = parser.parse(url, scope="studies/s1/files/f1")  # 按业务文件划定存储范围，成功后清理旧产物
result = parser.parse(url, use_llm=False)        # 只转正文，不生成描述、摘要、关键词
result = parser.parse(url, types={"protocol": "研究方案", "other": ""})  # 本次候选（可带说明）；types=[] 不识别类型
parser.discard("studies/s1/files/f1")            # 业务文件删除时清掉它的全部产物

for node in result.walk():
    save_to_my_table(node)   # 业务方自己的写入逻辑
```

`parse()` 是同步调用，内容问题不抛异常，结果写在 `status` / `error` 里。批次、重试、进度由业务方自己的任务系统负责。

命令行试跑（配置读环境变量，见 `.env.example`）：

```bash
uv run python -m xynx_file_parse ./方案.docx --profile examples/glp_preclinical/profile.json
```

## 入口：你要提供什么

| 何时 | 内容 |
|---|---|
| 创建解析器（一次） | `profile`、`store`、`converter`、`llm`；可选 `classifier`（类型判断改用 Jev，见下）、 `llm_concurrency`（该解析器所有调用共享的 LLM 并发上限，默认 32）、`max_threads`（单文件内并行单元上限，默认 64）、`soffice` 路径 |
| 每次调用 | `source`（URL / 路径 / bytes），`file_name` 仅 bytes 时必填；可选 `language`、`use_llm`、`types`（覆盖 profile） |

### store：TOS 配置

| 键 | 环境变量 | 说明 |
|---|---|---|
| `access_key` / `secret_key` | `TOS_ACCESS_KEY` / `TOS_SECRET_KEY` | 凭据 |
| `region` / `endpoint` | `TOS_REGION` / `TOS_ENDPOINT` | 如 `cn-beijing` / `tos-cn-beijing.volces.com` |
| `bucket` | `TOS_BUCKET` | 写入必填；只读时可省（URL 里带 bucket 的情况） |
| `public_base_url` | `TOS_PUBLIC_BASE_URL` | 写入必填，用于拼返回 URL；MinerU 通过它取文件，必须可访问 |
| `prefix` | `TOS_PREFIX` | 可选，所有对象放在这个前缀下，建议每个业务一个 |

### profile：业务口径

```jsonc
{
  "name": "my_project",
  "use_llm": true,                                   // 默认 true：AI 生成描述(L0)、摘要(L1)、关键词；false 只转正文
  "types": ["contract", "doc", "other"],            // 文档分类候选；不写或为空 = 不识别类型（type 为 null）
  "type_descriptions": {"contract": "双方签署的合同"}, // 可选，帮助分类
  "prompts": {                                       // 可选，路径相对 profile 文件，或直接写文本
    "classify": "prompts/classify.md",
    "summarize": "prompts/summarize.md",
    "segment_summary": "prompts/segment_summary.md",
    "keywords": "prompts/keywords.md",
    "image": "prompts/image.md"
  },
  "keywords": {                                      // 开放式抽取：key 由模型按原文决定
    "enabled": true,
    "max": 30,
    "hints": ["编号", "日期"],                         // 可选，关注方向，不限定 key
    "by_type": {"contract": ["甲乙方", "金额"]}         // 可选，某类型额外关注
  },
  "segment": {"split_above": 15000, "min": 6000, "target": 8000},
  "language": "zh",                                  // 输出语言：zh / en / follow_source（库会自动在 system 提示词最前面前置严格语言要求）
  "normalize_math": true,                            // MinerU 的 LaTeX（$125\\mu \\mathrm{L}$）转成 125μL
  "excel": {"extract_charts": true}
}
```

分类在生成 L0/L1 之后进行，只看文件名和 L0（描述），从候选类型中选一个。默认用 `llm`；传 `classifier=JevClassifier(...)` 改由 Jev 决策模型做闭集选择，不再调用 LLM：

```python
from xynx_file_parse import JevClassifier

classifier = JevClassifier(api_base="https://decisionmodel.../v1", api_key="...", model="jev-latest")
# 默认只发文件名 + L0；include_file_info=True 时再带上 L1（截取前 4000 字）
parser = FileParser(..., classifier=classifier)
```

两个客户端默认发送 `Authorization: Bearer <key>`。经 APISIX 等要求 `X-API-Key` 的网关时，传入 `api_key_header="X-API-Key"`，库会发送原始 key，不再加 `Bearer`。

所有字段都可省略，省略即用库内通用默认值（`src/xynx_file_parse/prompts/`）。

`use_llm=false` 时不调文本模型，`llm` 可以不传；但图片和 Excel 里的图表只能靠视觉模型转出正文，仍会调用（不想要图表可关 `excel.extract_charts`）。GLP 临床前的完整配置见 [`examples/glp_preclinical/`](examples/glp_preclinical/)。

## 过程

```
读取 ─▶ 上传原文件（source 是 URL 时不重传）
  ├─ pdf/doc/docx/pptx ─▶ MinerU ─▶ Markdown ┐
  ├─ txt/md            ─▶ 直接解码          ├─▶ L0/L1 ─▶ 分类 ─▶ 关键词
  ├─ png/jpg/...       ─▶ 视觉模型          ┘   (≥ split_above 字：先分段，每段 L0/L1，再汇总)
  └─ xlsx/xlsm/xls/csv ─▶ 拆成单 sheet xlsx ─▶ 每个 sheet：MinerU ─▶ L0/L1 ─▶ 关键词(type=excel)
                                           └▶ 每张图表：视觉模型 ─▶ L0/L1
```

- 分段按长度切，不切断表格和图片；每段单独存一份 Markdown。
- 存储前把 MinerU 输出的行内 LaTeX 转成普通文本（μ、°、×、下标/上标等）。
- 图片以 base64 内嵌发给视觉模型，不依赖模型能访问 bucket。
- 并行：分段、sheet、图表彼此独立并行；同一节点的摘要与关键词也并行。所有 LLM 请求受 `llm_concurrency` 统一限流。
- Excel 图表由 LibreOffice 渲染，按导出 HTML 中的 sheet 标题归属到对应 sheet。去掉边缘后几乎只有一种颜色的空白图（常见于嵌入对象的占位图）直接跳过，不调视觉模型。
- 关键词是开放式 key:value 抽取（根文件、图片、sheet；分段与图表不抽）。模型需给出原文证据，校验证据确实出现在原文、且支持该值，不合格的丢弃。
- 存储路径：`<prefix>/[<scope>/]<sha256前16位>-<文件名>/`；Markdown 文件名带自身内容 hash，同一 URL 永远是同一内容。
- 清理：解析成功后删除 scope（无 scope 时为本次目录）下本次没写的对象；`discard(scope)` 删除整个范围。

## 出口：结果树

每个节点结构相同：

```jsonc
{
  "name": "方案.docx",
  "role": "root",              // root | sheet | chart | segment
  "type": "protocol",          // 文档取自 types，未配置 types 或 use_llm=false 时为 null；表格/图表为 excel；图片为 image
  "status": "success",         // success | failed | unsupported
  "description": "...",        // L0
  "file_info": "...",          // L1
  "keywords": [{"key": "研究编号", "value": "..."}],
  "file_url": "https://...",   // 本节点自己的文件（原文件 / 拆出的 sheet / 图表图片）
  "content_url": "https://...",// 解析出的 Markdown（L2）
  "content": null,             // parse(..., include_content=True) 时直接带回 Markdown，免得再下载
  "meta": {},                  // 位置信息：segment 有 segment_no/segment_total/char_start/char_end/prefix_chars/heading_path；
                               //          sheet 有 sheet_name/sheet_index/source_locator；chart 有 sheet_name/chart_index/source_locator
  "error": null,
  "children": []
}
```

| 文件 | 树 | file_url / content_url |
|---|---|---|
| 短文档、图片 | 只有 root | 原文件 / 全文 md |
| 长文档 | root → segment × N | root：原文件 / 全文 md；segment：— / 本段 md |
| Excel | root → sheet → chart | root：原文件 / —（容器）；sheet：拆出的 xlsx / 本表 md；chart：图片 / 识别 md |

子节点失败只标记自己，不影响父节点和兄弟节点。

## 读取：按 URL 取回 Markdown

解析结果不想存进数据库时，表里只存 URL，用 `ContentReader` 按需读取。密钥配置一次，之后只传 URL：

```python
from xynx_file_parse import ContentReader, ObjectNotFoundError

reader = ContentReader.from_env()          # 或 ContentReader.from_config({...})，只需 access_key/secret_key/region/endpoint

text  = reader.read(url)                   # 一个
texts = reader.read_many(urls, missing="none")   # 批量并发，按输入顺序返回；缺失的给 None（或 "empty" / 默认 raise）
part  = reader.read_segment(parent_url, segment_info)  # 按 char_start/char_end 从全文截出分段
```

- 读取用配置的密钥签名，**私有 bucket 也能读**；跨地域的 bucket 自动用对应地域的 endpoint。
- 支持的 URL：`https://<bucket>.tos-<region>.volces.com/<key>`、`https://tos-<region>.volces.com/<bucket>/<key>`、`tos://<bucket>/<key>`、`<public_base_url>/<key>`、`/tos-file/<key>`（后两种用配置的 `bucket`）；其他 http(s) 地址匿名下载。
- 进程内 LRU 缓存（默认 256 份，`cache_size=0` 关闭）。解析产物写入后不再覆盖，缓存不会读到旧内容。
- 对象不存在抛 `ObjectNotFoundError`，网络等其他错误原样抛出。

## 开发

```bash
uv sync --extra dev
uv run pytest
uv run ruff check src tests
```

`text/chunking.py`、`text/context_index.py`、`text/evidence.py` 原样取自 file_ingest_service，其余为重写。
