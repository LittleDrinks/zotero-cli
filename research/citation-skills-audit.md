# 论文检索与双向引文 skills：源码核对补充

核对日期：2026-10-11。范围：8 个指定仓库，包含 11 份 SKILL.md（dsebastien 3 份，openags CLI/MCP 两个适配形态，其余各 1 份）。直接读取原始 SKILL.md、仓库文件目录和下述核心代码；未安装或运行第三方代码，结果属于静态能力核查，不能等同于可用率实测。源码读取 HEAD，GitHub API 后续触发匿名速率限制，除 lab-dados 外未固定提交 SHA。此表不主张覆盖全部互联网技能。

## 先说结论

1. **真正的双向引文源主要仍是 OpenAlex。** 搜索来源数量不是引文来源数量。openags 搜索 20+ 平台，但目前新加入的 `get_citing_papers` / `get_referenced_papers` 都读取 OpenAlex。
2. **最适合借鉴小型引用适配器：dsebastien/scholar-citations 和 ultimatile/citation-survey。** 前者 forward 有 cursor，后者双向都 cursor；它们均有明确数量上限，且均没有施引句子、引用意图或全文证据关系。
3. **paper-search-pro 是较完整的主题收集工作流，而非引用全集工具。** 有多检索策略、去重、相关性筛选、引文扩张和日志；默认是限定数量的一到两跳，S2 作为 OpenAlex 故障 fallback 并非默认两库全量并集。
4. **存在说明与实现不一致。** ykdojo 把 `related_works` 当 citation graph，实际那是相关文献而非明确引用边；ZJunCher 说明中的 `author` / `deep` / `--download-pdf` 等在所读脚本 parser 中不存在。
5. **OpenAlex 工具说明分代明显。** dsebastien/ykdojo/oksure 仍写 mailto polite-pool / 无 key / metadata-only；lab-dados 文档已经写 2026 新 API 预算、缓存全文与官方 CLI。应以当前官方文档确定 API 政策；旧 skill 不应作为配额和全文能力的权威来源。

当前官方校准：认证页允许轻量匿名使用、key有更高预算；旧mailto无额外预算。另deprecations页仍写需key，文档存在不完全一致，应优先以当前认证页和实际API错误处理为准。分页当前per_page最大100，200属旧用法；多个skill仍固定200，兼容性需要运行验证。[认证](https://help.openalex.org/api/authentication/)、[分页](https://help.openalex.org/api/paging/)、[弃用说明](https://help.openalex.org/api/deprecations/)、[全文](https://help.openalex.org/access/fulltext/)。

## 总表

| 仓库 / skill | 实际实现与上游 | 他引用的 references | 引用他的 citations | 分页与截断 | 全文 / 上下文 | 适合借鉴 |
|---|---|---|---|---|---|---|
| dsebastien `scholar-search` | Python stdlib → OpenAlex works/search | 无独立追踪 | 无独立追踪 | 一次 search，只取一页，limit 1–200，默认25 | 返回 abstract/OA链接，不下载；OA URL 直接标成 open_access_pdf 存在落地页混淆 | 轻量 metadata 统一结构 |
| dsebastien `scholar-citations` | Python stdlib → OpenAlex works | 种子 `referenced_works`，先截 `ids[:limit]`，50 IDs一批解析 | `/works?filter=cites:W...`，cursor=`*`→next_cursor | 默认每方向100；forward 真 cursor，但止于 limit | 仅 abstract+oa_url，无 citation sentence | 最简双向适配器 |
| dsebastien `literature-review` | 本地会话状态机→兄弟 scholar-search；可选 arxiv-search | 脚本不自动调用 scholar-citations | 同左 | 默认搜索50，建议shortlist10–25 | `fetch` 只写 fetch_plan，实际读取交给 agent/arxiv-analyze | 可恢复会话与筛选理由 |
| ultimatile `citation-survey` | httpx→OpenAlex | `/works?filter=cited_by:W...` | `/works?filter=cites:W...` | 双向 cursor；每页200，默认max2000，达到即截断 | 重建abstract，不下载PDF，无施引上下文 | 双向分页；但身份解析需修 |
| openags `paper-search` CLI/MCP | 实体多源搜索、统一Paper结构、去重；API+部分网页抓取混合 | OpenAlex `cited_by:W` | OpenAlex `cites:W` | bounded单跳：默认10，硬上限500/5页/8请求/60秒；返回total_available/truncated/stop_reason | 支持原站PDF→仓储→Unpaywall；无citation sentence提取；可按标题启发式拆PDF章节 | 多源检索与显式截断合同 |
| ykdojo `paper-search` | curl+jq→OpenAlex | 未实现，`paper.sh`展示的是 related_works[:5] | 未实现 | search可以手动传page，默认10，无自动全量循环 | OA链接、abstract；不下载 | 极简搜索入口，不适合谱系 |
| O0000-code `paper-search-pro` | OpenAlex主检索；SS/Crossref/PubMed/arXiv/OpenReview/中文NSSD+yiigle补充 | OpenAlex referenced_works截数量后批量解析；故障时S2 references | OpenAlex cites分页；故障时S2 citations | helper默认refs50/citing100，工作流示例各25；S2每方向一次请求最多1000，不跟next/offset | 本身明确不承担PDF下载；元数据分类，不提取施引句子 | 查询计划、同义词、去重、相关性扩张、PRISMA-S |
| ZJunCher `research-papers` | requests→OpenAlex + DOI→Unpaywall | referenced_works[:limit]逐条查 | cites过滤单页，最多50 | 默认10；无cursor/page循环 | 脚本只提供OA/PDF URL，文档下载开关未实现；citation context只是邻居元数据 | 简单检索+OA解析；不宜直接采用 |
| oksure `openalex` skill | bundled Python CLI→OpenAlex；同仓MCP为另一能力面 | CLI `work --refs`只输出referenced_works IDs | CLI `cites`单页 | CLI默认10，未分页；MCP支持page手动推进，network亦为一跳限量 | 元数据；无全文读取实现 | 精简字段与DOI解析，勿把MCP功能算给CLI skill |
| lab-dados `openalex` | 指令+API示例+外部官方openalex-official CLI，无仓库内检索脚本 | 示例cited_by过滤+cursor | 示例cites过滤+cursor | 文档提供遍历至next_cursor空的示例；外部CLI具checkpoint/resume | `content.openalex.org/works/W.pdf` / `.grobid-xml`；TEI可用于后续引用语境解析，但skill未实现语义抽取 | 当前OpenAlex API/内容获取文档入口 |

## 每项原始证据与值得注意的问题

### 1. dsebastien/ai-skill-scholar

原始技能：[scholar-search](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/scholar-search/SKILL.md)、[scholar-citations](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/scholar-citations/SKILL.md)、[literature-review](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/literature-review/SKILL.md)。

对应核心源码：[scholar_search.py](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/scholar-search/scripts/scholar_search.py)、[scholar_citations.py](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/scholar-citations/scripts/scholar_citations.py)、[literature_review.py](https://github.com/dsebastien/ai-skill-scholar/blob/HEAD/skills/literature-review/scripts/literature_review.py)。

`scholar-search` 名字并不表示 Google Scholar：它只请求 `api.openalex.org/works`。search使用单页 `per_page=min(200,limit)`，无cursor。摘要从 inverted index重建。OA标志是is_oa，不保证直链PDF，代码将 `open_access.oa_url` 放到 `open_access_pdf`，因此不能把这个字段当验证过的PDF。

`scholar-citations` 的 `fetch_references`先读取种子work，再截 `referenced_works[:limit]`，以 `filter=openalex_id:W1|W2` 批量解析，按原引用顺序还原。`fetch_citations`按 `cites:seed`＋被引量降序，cursor分页至limit。`--min-year`与`--min-citations`在取回以后本地过滤：返回很少不等于已经把符合条件的全集找完。HTTP异常路径可能返回空或部分数据，没有openags那样的显式truncated合同。

`literature-review` 的搜索阶段没有自动双向扩图。SKILL部分旧表述仍写Semantic Scholar，真实脚本调用兄弟 scholar-search，所以实际上是OpenAlex。`cmd_fetch`只决定arxiv-analyze / open-access-pdf / abstract-only，生成计划JSON，不请求PDF内容。它的强项是可恢复的init→search→screen→fetch状态，而不是实现一个完整的系统综述或引用穷尽算法。

### 2. ultimatile/citation-survey-skill

[SKILL](https://github.com/ultimatile/citation-survey-skill/blob/HEAD/SKILL.md)、[核心脚本](https://github.com/ultimatile/citation-survey-skill/blob/HEAD/scripts/citation_survey.py)。

代码真实支持双向cursor，默认max_results=2000，`max_pages=ceil(max_results/per_page)`，并以next_cursor、空batch或达到max_results停下；本地关键词过滤发生在截取后。没有上下文或PDF字段。

身份解析有薄弱点：DOI单例解析可靠性路径清晰；arXiv分支先尝试 `ids.openalex:https://arxiv.org/abs/ID` 过滤，随后按arXiv数字串搜索并直接取第一个候选，没有标题/DOI二次确认。因此不能信任未核验的arXiv种子身份。说明与CLI也有差异：SKILL写`--api-key`为值并另列`--api-key-file`，所读parser只有`--api-key`，代码把其当文件路径读取。不是完全开箱即用的成熟实现。

### 3. openags/paper-search-mcp

[CLI SKILL](https://github.com/openags/paper-search-mcp/blob/HEAD/claude-code/SKILL.md)、[MCP SKILL](https://github.com/openags/paper-search-mcp/blob/HEAD/dsh/skills/paper-search/SKILL.md)、[OpenAlex关系实现](https://github.com/openags/paper-search-mcp/blob/HEAD/paper_search_mcp/academic_platforms/openalex_relations.py)、[server.py](https://github.com/openags/paper-search-mcp/blob/HEAD/paper_search_mcp/server.py)。

搜索覆盖arXiv、PubMed、bioRxiv、medRxiv、Google Scholar、IACR、S2、Crossref、OpenAlex、PMC、CORE、EuropePMC、DBLP、OpenAIRE、CiteSeerX、DOAJ、BASE、Zenodo、HAL、SSRN、OpenReview、Unpaywall、ACM等。该名单仅表示有对应adapter，不是本次对每个上游做了运行验证。IEEE需key；WoS/Scopus需key且显式选择，不默认加入all。ACM search实际通过Crossref publisher metadata，并非抓ACM站内搜索；SSRN search也通过OpenAlex记录而非保证独立原站覆盖。

双向关系接口实际只用OpenAlex：先以DOI/W-ID查种子，再`cites`或`cited_by`，被引数降序。限定500/5页/8请求/60秒，有`total_available`、`truncated`、`stop_reason`、pages/request count，成功空集与API失败不同。它把截断显式上报，适合我们借鉴；但它主动定义为单跳、不解析模糊标题、不声称全集。

[Google Scholar adapter](https://github.com/openags/paper-search-mcp/blob/HEAD/paper_search_mcp/academic_platforms/google_scholar.py) 是 requests+BeautifulSoup 抓 `scholar.google.com/scholar?q=...&start=...`，解析gs_ri/gs_rt/gs_a/gs_rs，不是Google提供的学术API。代码有验证码/限流/consent识别和cooldown。未实现Scholar cited-by关系抓取；解析Paper的citations甚至固定0；其download方法直接NotImplemented。

PDF fallback顺序：source-native → 依DOI/标题在arXiv、OpenAIRE、CORE、EuropePMC、PMC各取最多3候选 → Unpaywall DOI解析 → opt-in Sci-Hub（默认关闭）。候选和PDF内容有标题/DOI核对逻辑，但启发式核对仍不等于百分之百身份保证。[Unpaywall adapter](https://github.com/openags/paper-search-mcp/blob/HEAD/paper_search_mcp/academic_platforms/unpaywall.py)返回OA位置，站点不托管PDF；部分候选可为落地页。[OpenAlex adapter](https://github.com/openags/paper-search-mcp/blob/HEAD/paper_search_mcp/academic_platforms/openalex.py)的download仍明确不支持，并没有接入新版content API。server新`extract_sections`是下载后PDF启发式拆章节（非OCR），不是引用句子→reference ID的解析器。

### 4. ykdojo/paper-search

[SKILL](https://github.com/ykdojo/paper-search/blob/HEAD/skills/paper-search/SKILL.md)、[search.sh](https://github.com/ykdojo/paper-search/blob/HEAD/scripts/search.sh)、[paper.sh](https://github.com/ykdojo/paper-search/blob/HEAD/scripts/paper.sh)。

只有两个shell脚本。`search.sh`按关键词、sort和传入page返回一页；`paper.sh`以DOI/W-ID查单例，然后展示最多5个`related_works`。没有读取`referenced_works`，没有请求cites/cited_by过滤。SKILL说可用related_works探索citation graph，在语义上混淆相似性与明确引用边。可以作为搜索工具，不应列为“已实现双向引文”。

### 5. O0000-code/paper-search-pro

[SKILL](https://github.com/O0000-code/paper-search-pro/blob/HEAD/SKILL.md)、[OpenAlex helper](https://github.com/O0000-code/paper-search-pro/blob/HEAD/scripts/openalex_helper.py)、[S2 helper](https://github.com/O0000-code/paper-search-pro/blob/HEAD/scripts/ss_helper.py)、[fallback](https://github.com/O0000-code/paper-search-pro/blob/HEAD/scripts/source_fallback.py)、[citation chasing](https://github.com/O0000-code/paper-search-pro/blob/HEAD/references/citation_chasing.md)、[stop decision](https://github.com/O0000-code/paper-search-pro/blob/HEAD/references/stop_decision.md)。

关键词检索有经典高被引、最近时间窗、总体相关性多策略；PubMed医学、arXiv近期、OpenReview接收venue标签；中文侧NSSD/yiigle为额外来源。Crossref与S2部分用途是metadata enrichment，不能简单算作八库每个独立完整检索。导出WoS/Scopus/CNKI/万方等检索式也不等于实际查询这些库。配置/参考中存在更新痕迹，架构图旧称“无外部key”而setup明确要求配置，应以实际config为准。

引文路径：`get_citation_network`取OpenAlex referenced_works前N个，批次页解析；forward按`cites`page循环，达到cited_by_limit就停。默认refs50/cited_by100；SKILL流程实例各25，citation_chasing参考又示例30/50，均是限量策略。Quick不扩张；Standard有条件一跳，Deep一到两跳，Audit两跳；先按RCS相关性门限筛选种子再扩张，故有意跳过许多真实引文。

OpenAlex不可用时，`source_fallback.serve_citation_network`保留已收集的OA结果，再合并S2同DOI结果。S2调用 `/graph/v1/paper/DOI:{doi}/references`、`/citations`，每方向一次请求 `limit=min(limit,1000)`，无offset/next循环。裸OpenAlex W-ID不能跨库回退，需DOI。`_LINK_FIELDS`请求的是paper元数据，不包含contexts/intents/isInfluential边字段，因此S2拥有某些引用上下文能力，不代表这个skill已经使用。

去重有规范化DOI/arxiv/title与跨来源字段合并。所谓“KG”主要是统一论文实体集合和元数据，不自动等于有证据支持的研究演化关系图。引用方向在raw citation文件中，但汇总实体不是“uses/extends/refutes”语义边。PDF下载明确交给另一个skill（paper-downloader-portable）。

覆盖率不是客观全领域召回率：源码/参考明确是本次多个搜索间重复发现高相关文献的sample coverage，样本不足改用prior，不能用于宣称已找到全世界85%相关论文。相关性阈值、检索相关性排序、数量上限和上游覆盖共同决定漏检。

### 6. ZJunCher/openclaw-research-papers-skill

[SKILL](https://github.com/ZJunCher/openclaw-research-papers-skill/blob/HEAD/SKILL.md)、[scholar-search.py](https://github.com/ZJunCher/openclaw-research-papers-skill/blob/HEAD/scripts/scholar-search.py)。

主题搜索OpenAlex，一页最多50；每个命中可再查Unpaywall补PDF/fulltext URL。citations命令DOI查种子，再单页cites（limit至多50），references逐条解析前limit条。无分页、无施引语境。领域默认是神经影像/fMRI/疾病分类，会对模糊查询主动扩成该方向，不适合直接当通用CS工具。

重要不一致：SKILL演示`author`、`deep`、`--download-pdf`、`--no-cache`、`--refresh-cache`、`--cache-ttl`，本次读到parser仅search/doi/citations/review，没有这些命令/参数。代码有固定缓存功能但无上述开关。review实现只是多query候选→按citations/year排名→代表论文+摘要首句+Bibliography，没有自动主题聚类、深入全文或语义综合。因此不能按说明把它计为可直接批量下载PDF的实现。

### 7. oksure/openalex-research-mcp

[skill SKILL](https://github.com/oksure/openalex-research-mcp/blob/HEAD/skill/SKILL.md)、[bundled CLI](https://github.com/oksure/openalex-research-mcp/blob/HEAD/skill/bin/openalex)、[MCP src/index.ts](https://github.com/oksure/openalex-research-mcp/blob/HEAD/src/index.ts)。

必须区分skill调用的Python CLI与同仓MCP。CLI `work --refs`只列reference IDs；`cites`只请求一页per_page=n，无cursor或page参数。MCP另有get_work_citations(page/per_page)、get_work_references（IDs）、get_citation_network（单跳、refs默认50、citing限量）和batch_resolve_references，不能把MCP所有能力直接赋给CLI skill。两者都未做引用语境。CLI的W-ID/DOI处理及必选select字段有借鉴价值。

### 8. lab-dados/labdados-skills OpenAlex

[SKILL](https://github.com/lab-dados/labdados-skills/blob/HEAD/plugins/openalex/skills/openalex/SKILL.md)、[API参考](https://github.com/lab-dados/labdados-skills/blob/HEAD/plugins/openalex/skills/openalex/references/api.md)、[CLI参考](https://github.com/lab-dados/labdados-skills/blob/HEAD/plugins/openalex/skills/openalex/references/cli.md)。版本取到commit `9b9ca17752110b4753b975e5a1fef89caf39bc88`，提交日期2026-09-25。

这是较新的OpenAlex使用说明包，没有自带检索程序。API参考提供双向cites/cited_by+cursor的完整while循环示例；外部官方 `ourresearch/openalex-official` CLI承担批量metadata/PDF/TEI下载与checkpoint/resume。全文URL为 `https://content.openalex.org/works/{WORK_ID}.pdf` 与 `.grobid-xml`，由OpenAlex缓存服务提供，区别于OpenAlex记录里的作者仓储/出版商OA外链。

该技能文档说明新版key/预算、内容下载费用、HTTP200版本兼容问题；本报告不把它的费率或数目当一手事实，需主报告核对OpenAlex官方。TEI提供结构化正文与references，适合在我们自己的后续流程中对齐引用标记和bibliography；但这个skill还没有实现“哪个句子实际使用/反驳了哪篇论文”的语义关系抽取。

## 对拟建 literature-lineage 的直接启示

- 元数据搜索、真实引用边、相似候选、全文位置、施引句子五种对象必须分别存储。related_works或共同引用仅用于发现候选。
- 若目标是“拔出全部”：默认数量不能悄悄截成25/50/100；至少保存上游total、已收数、cursor、失败、未解析ID、stop_reason和truncated，允许续跑。
- OpenAlex与S2应明确作为并集/交叉核查，而不是只有故障时fallback。DOI/arXiv/W-ID/S2-ID和版本归并需要身份置信记录。
- references缺失时用论文自身PDF/TeX/TEI bibliography补全并解析标识；citation发现必须借助外部数据库，种子PDF自己不可能知道未来谁引用它。
- 发现引用边后，下载施引论文的全文定位种子引用标记，再读邻近句段、方法/实验部分，才判断背景提及、实际采用、改进、复现、反驳。此批skills多数停在metadata邻居层。
- 每个方法谱系结论都需要具体句段来源。没有上下文，只能写“引用了”，不能直接写“继承/改进/应用了”。
## 补充批次：浏览器、中文数据库、下载器、PubMed 与 arXiv（33 个 SKILL.md）

核对口径：读取下面 12 个仓库的全部相关 SKILL.md（33 份）、README 与关键脚本；源码只下载到临时审计缓存，未安装或执行这些第三方项目。区分检索论文、引用数量、引用邻居清单、全文下载、正文研究关系。这些不是同一能力。以下判断以固定提交为准；作者标注“可用”或自报成功率没有在本次实测。

| 仓库 / skill 组 | 真正的数据入口 | 他引用谁 / 谁引用他 | 分页与收集边界 | 全文与输出 |
|---|---|---|---|---|
| cookjohn/gs-skills（6） | Chrome DevTools MCP 打开 Scholar，DOM JS | 前向 gs-cited-by；无独立后向参考文献抓取 | 每页 10，navigate 改 start；没有自动跑尽/断点 | 页面全文链接；BibTeX、Zotero Connector 和 PDF 附件 |
| cookjohn/pm-skills（6） | 浏览器 fetch 调 NCBI E-utilities API，非 DOM 搜索 | 无引用邻居；PubMed→PMC 是同篇映射 | esearch retmax/retstart，Agent 手动换页 | PMC/出版社链接、MEDLINE .nbib、Zotero |
| cookjohn/cnki-skills（10） | 知网页面 DOM；export 调网页 GetExport 接口 | detail 只取参考/引证标签与数量，没取具体邻居 | 当前页解析 + 手动翻页，无全量遍历/断点 | 登录授权后点 PDF/CAJ；GB/T、EndNote、Zotero |
| jxtse/auto-paper-harvester 的 paper-download（1） | DOI/WoS 导出输入，出版社 TDM + OA API + 机构浏览器 | 两向不实现，输入清单不是自动生长引用清单 | DOI 逐条 checkpoint、success/failure，已有文件跳过 | 真 PDF、补充 PDF、失败原因与机构 cookies |
| alwayswdc/sci-papers-downloder（1） | Scopus Search API | 只有 citedby-count，没有引用邻居 | start 真循环分页，但 search/attempt/success cap 有界 | Unpaywall→PDF；SciHub CLI fallback；逐篇 JSON |
| li5435945-ship-it/cnki-search-skill（1） | 中文 Selenium；OpenAlex/Crossref REST | 只有 citation_count，无两向邻居 | 中文当前页；API 单请求，无 cursor | arXiv/PMC/SSRN/Unpaywall/ResearchGate；CSV/BibTeX/RIS |
| atsyplenkov/scholar-labs-search（1） | BrowserOS MCP 操作 Scholar Labs | 无两向引用 | 明确首屏最多 10，选 top 3，不翻页 | Exa 后置验证 DOI/出版社链接；无下载 |
| JackKuo666/pubmed-search-skill（1） | Python→NCBI esearch/esummary/efetch | 无引用邻居；analyze 仅生成摘要分析 prompt | esearch 单次 retmax，无 retstart 追完 | PMC→PDF；分析提示文本 |
| JackKuo666/semanticscholar-search-skill（1） | Python semanticscholar SDK | get_paper 对象的 citations/references 各切前 N，默认 10 | 引用无 offset/next；搜索 SDK 迭代未明确总量 break | openAccessPdf 链接，无 PDF 下载 |
| masa061580/pubmed-skill（1） | 纯指令，web_fetch NCBI/iCite/PMC API | skill 只取 iCite 指标；neighbor_score 是相似文章 | retmax=20 示例，无穷尽流程 | OA 链接；实际 MEDLINE，可转 RIS |
| FFFold/PubMed-SKILL（1） | Python 标准库→NCBI API | 无两向引用 | 单次默认 5，无翻页；1h 元数据缓存 | 无 PDF；最多 300 字符摘要 |
| dsebastien/ai-skill-arxiv（3） | arXiv Atom + arxiv2md/HTML/ar5iv/源文件 | 无两向引用；TeX bibliography 未消歧/展开论文 | search 固定 start=0；monitor top N 与 seen_ids 差集 | 分层全文；PDF tier 只返回 URL；TeX 展开 |

### cookjohn：22 个 skills 是操作积木，不是 22 套检索引擎

gs-skills 全部 6 项：gs-search、gs-advanced-search、gs-cited-by、gs-navigate-pages、gs-fulltext、gs-export。主链是 Scholar q/num URL→DOM 标题/作者/片段/被引数/全文/版本/相似链接。高级检索拼 URL 参数。引用只有前向“谁引用他”，递归也是 Agent 再调 skill，没有脚本 BFS。

重要静态风险：gs-search 已保存真实 citedByUrl，gs-cited-by 却丢开它，用 cites={data-cid} 重建 URL，示例 data-cid 是 TFS2GgoGiNUJ。不能未经核验就认定 DOM data-cid 等于被引 URL 需要的 cluster ID；应优先打开真实 citedByUrl，再核验目标论文。本次没有实测此兼容问题。页面 snippet 不是文内引用语境，不能断定应用/扩展/反驳。

gs-fulltext 本身找链接并列 SciHub 地址。真正下载在 gs-export/scripts/push_to_zotero.py：引用弹窗→BibTeX→本地 Zotero Connector saveItems→Python 下载 PDF→saveAttachment。Connector 不是 Zotero Web API，也不是 zotero-cli。脚本带 PubMed 字段结构，Google Scholar 映射要实测；skill 中 e:/gscholar 等硬编码路径需改。下载检查 PDF 文件头或 Content-Type。

pm-skills 全部 6 项：pm-search、pm-advanced-search、pm-navigate-pages、pm-paper-detail、pm-fulltext、pm-export。浏览器是载体，底层 esearch.fcgi 的 term/retmax/retstart→esummary，详情 efetch XML；advanced 拼 MeSH、Title/Abstract、作者、期刊、年份、类型等查询。paper-detail 实现没有 reference 清单，README “references”不能当已实现。elink dbfrom=pubmed&db=pmc 是同篇 PMC 映射，不是引用。export 的 MEDLINE .nbib 不是真 RIS；Python 附件导入与 gs 近乎相同。

cnki-skills 全部 10 项：cnki-search、cnki-advanced-search、cnki-parse-results、cnki-navigate-pages、cnki-paper-detail、cnki-journal-search、cnki-journal-index、cnki-journal-toc、cnki-download、cnki-export。覆盖搜索/高级筛选、结果解析、排序翻页、详情、期刊检索/标签/目录、下载与导出。高级检索特意用旧 /kns/AdvSearch?classid=7NS01R8M，其他入口 kns8s，页面版本/选择器维护风险较大。

cnki-paper-detail 只读 ul.module-tab.tpl_lieteratures li 标签和数字，没有读取该栏具体论文。journal-index 的标签/中国期刊影响因子不等于 JCR 分区；journal-toc 获取卷期条目及封面目录 PDF，不是下载全期论文。cnki-download 点击 pdfDown/cajDown 返回“下载已触发”，没有确认落盘/校验/路径；它自己的措辞是准确的。export 调 https://kns.cnki.net/dm8/API/GetExport，使用页面 checkbox 加密 ID，属于网页接口而非稳定公开学术 API；随后走 Connector，附件可带 cookies/referer。

### 下载器：取得 DOI 清单之后执行，不代替引用图采集

jxtse paper-download 接 DOI 或 WoS savedrecs 文件，路由出版社 TDM/OA/机构浏览器，保存补充 PDF、断点和逐篇失败；它不搜索 WoS，也不获取种子论文 references/citations。README 示意 Crossref→OpenAlex→Unpaywall，但 clients.py 通用 Crossref 桶实际 **OpenAlex→Crossref→Unpaywall**；Wiley/Elsevier/Springer 专用下载失败常直接 Unpaywall，外层才可选浏览器处理失败 DOI。不是所有论文共享一条顺序。默认至少 1 秒/文件，checkpoint 逐 DOI 更新。作者自报下载成功率未复现。其 skill 推荐另一个 ref-downloader，属于新发现线索。

alwayswdc 用 https://api.elsevier.com/content/search/scopus 和 X-ELS-APIKey，以 TITLE-ABS-KEY/DOI/TITLE/原生 query 搜索，按引文数或时间排序。batch 确实 start 分页、DOI 去重并统计 scanned/total_hits/missing_doi，但 max 模式仍受 search_cap/attempt_cap/success_cap 限制。没有 Scopus 引用邻居端点。下载取 Unpaywall OA 地址，必要时解析 HTML 的 PDF 元标签并校验 PDF。批处理 scihub-fallback **默认 auto**，不能说默认只 OA。JSON 成败、数量预算值得借鉴。

li5435945-ship-it 的 **skills/cnki-search/SKILL.md 真实存在**，不能因为根目录没有 SKILL 而排除。README 承认维普/知网待改进、文献分析未实现。三种中文提供器是 Selenium 当前页；维普 docstring 写推荐 API，但 search() 实际无条件 _search_with_selenium。OpenAlex /works?search&per_page（仍上限 200，应迁移当前 100）、Crossref /works?query&rows 都只有单次请求。只 citation_count，没有引用边；异常可能返回 total=0/空，混淆失败与无结果。OpenAlex 直接读 abstract，没有重建 inverted_index，摘要易缺失。

li 下载实际还包含 ResearchGate，arXiv/PMC/SSRN 主要依赖现成 ID/URL，不是任意中文标题自动跨库匹配。SSRN 构造 PDF 路径、Unpaywall 默认测试邮箱和 landing URL fallback 等需要实测；不能把 README “可用”当保证。

### 单库检索的实际完成度

atsyplenkov scholar-labs-search 是纯指令 top 3 快查。BrowserOS 读首屏最多 10，最多一次更宽查询，明确禁止分页/无限追搜；Exa 只后置核验 DOI/出版社链接。不实现引用图或下载，作者明确说不用于系统综述。适合为具体论断补少量引文。

JackKuo666 PubMed：单次 esearch→summary/fetch，无引用端点/翻页。analyze 没调用 LLM 或下载正文，而是输出元数据+摘要分析提示，提示可要求推测，不能称已完成全文深读。PMC OA 判断依赖页面特定文本，再构造 PDF URL，仅 HTTP 200 写文件，缺 PDF 魔数检查，可能存成 HTML。

JackKuo666 Semantic Scholar：get_paper 返回对象中 citations/references 各 [:limit] 默认 10，没有分页专用 get_paper_citations/get_paper_references，没有 contexts/intents/next/offset。search_paper(query,limit) 后迭代整个 SDK 结果，无显式 break；是否自动翻页由 SDK 决定，不能单凭 --results 假定恰好 N。PDF 只返回 openAccessPdf。README 旧限速数应以官方当前响应为准。

masa061580 PubMed：无执行脚本，frontmatter 写 MCP，正文是 web_fetch 直连。neighbor_score 是相似文章，iCite 在 skill 中仅使用 citation_count/RCR 等指标；不能将底层 API 潜在引用清单字段当成已实现的两向采集流程。MEDLINE “convertible to RIS”不是已实现转换器。

FFFold PubMed：esearch→esummary→efetch，默认 5、无分页/引用/PDF，输出第一作者、年、ID、最多 300 字符摘要。中文查询由 Agent 改写英文/MeSH，脚本没有翻译功能。缓存仅元数据，命中仍请求摘要，不是完全离线缓存。skill 里的 MeSH 经验需再用官方核验，不宜照抄成一般规则。

### dsebastien arXiv 三件套

全部 3 项：arxiv-search、arxiv-analyze、arxiv-monitor。search 请求 https://export.arxiv.org/api/query Atom，固定 start=0，默认 max_results=20；无引用边。monitor 每次 top N 与 seen_ids 做差集，保留最多 500 ID，自己不建立调度器。两次检查间新增超过 N 时，掉出首 N 的文章可能永久漏掉；应分页追到时间水位，保留重叠窗口。

analyze 默认 arxiv2md→官方 HTML→ar5iv→PDF URL。README 明说 arxiv2md 去掉 references/citations/TOC，所以研究谱系场景应保存 HTML/TeX bibliography 与文内引用锚点。PDF tier 只给 URL，不下载。TeX tier 可递归展开 input/include/import，却不消歧 bibliography、抓引用双方。作者说所有论文都有 TeX 源码过强，源文件形式可能不同，不能继承保证。

### 对用户 skill 的启示

发现器→引用图采集器→全文器要独立。页面 related/版本、PMC 同篇映射都不是引用边。拿到 citation_count 不是拿到邻居，拿链接不是下载成功。正文应用/扩展/反驳关系必须保留文内引文附近原句、位置和来源证据。上述 33 个 skill 没有一个实现种子论文→完整双向图→逐边语义证据的全流程。可复用字段查询、下载断点、逐篇失败与格式校验，但需要另补覆盖账本、跨库消歧、完整性统计和明确停止条件。



## 补充批次 33 项原始 SKILL 与关键源码链接（固定提交）

### cookjohn/gs-skills

[README](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/README.md)

- [gs-advanced-search](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-advanced-search/SKILL.md)
- [gs-cited-by](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-cited-by/SKILL.md)
- [gs-export](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-export/SKILL.md)
- [gs-fulltext](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-fulltext/SKILL.md)
- [gs-navigate-pages](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-navigate-pages/SKILL.md)
- [gs-search](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-search/SKILL.md)

关键实现：[skills/gs-export/scripts/push_to_zotero.py](https://github.com/cookjohn/gs-skills/blob/df03c99f1a741ff816e6f0e12c13308279bcd730/skills/gs-export/scripts/push_to_zotero.py)

### cookjohn/pm-skills

[README](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/README.md)

- [pm-advanced-search](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-advanced-search/SKILL.md)
- [pm-export](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-export/SKILL.md)
- [pm-fulltext](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-fulltext/SKILL.md)
- [pm-navigate-pages](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-navigate-pages/SKILL.md)
- [pm-paper-detail](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-paper-detail/SKILL.md)
- [pm-search](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-search/SKILL.md)

关键实现：[skills/pm-export/scripts/push_to_zotero.py](https://github.com/cookjohn/pm-skills/blob/2f1e79640e394f819cd33047af0a4590153dc276/skills/pm-export/scripts/push_to_zotero.py)

### cookjohn/cnki-skills

[README](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/README.md)

- [cnki-advanced-search](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-advanced-search/SKILL.md)
- [cnki-download](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-download/SKILL.md)
- [cnki-export](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-export/SKILL.md)
- [cnki-journal-index](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-journal-index/SKILL.md)
- [cnki-journal-search](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-journal-search/SKILL.md)
- [cnki-journal-toc](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-journal-toc/SKILL.md)
- [cnki-navigate-pages](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-navigate-pages/SKILL.md)
- [cnki-paper-detail](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-paper-detail/SKILL.md)
- [cnki-parse-results](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-parse-results/SKILL.md)
- [cnki-search](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-search/SKILL.md)

关键实现：[skills/cnki-export/scripts/push_to_zotero.py](https://github.com/cookjohn/cnki-skills/blob/20d65f660456daf53ad0f7c74494ac3b829b925f/skills/cnki-export/scripts/push_to_zotero.py)

### jxtse/auto-paper-harvester

[README](https://github.com/jxtse/auto-paper-harvester/blob/4184b55929d3091af12e65f78b1f2b19c594c6c2/README.md)

- [paper-download](https://github.com/jxtse/auto-paper-harvester/blob/4184b55929d3091af12e65f78b1f2b19c594c6c2/.claude/skills/paper-download/SKILL.md)

关键实现：[.claude/skills/paper-download/scripts/download_multiple_dois.py](https://github.com/jxtse/auto-paper-harvester/blob/4184b55929d3091af12e65f78b1f2b19c594c6c2/.claude/skills/paper-download/scripts/download_multiple_dois.py), [auto_paper_download/browser_fallback.py](https://github.com/jxtse/auto-paper-harvester/blob/4184b55929d3091af12e65f78b1f2b19c594c6c2/auto_paper_download/browser_fallback.py), [auto_paper_download/clients.py](https://github.com/jxtse/auto-paper-harvester/blob/4184b55929d3091af12e65f78b1f2b19c594c6c2/auto_paper_download/clients.py)

### alwayswdc/sci-papers-downloder

[README](https://github.com/alwayswdc/sci-papers-downloder/blob/635b14c6507813dfb20994a53e96c1fcce328e2a/README.md)

- [sci-papers-downloder](https://github.com/alwayswdc/sci-papers-downloder/blob/635b14c6507813dfb20994a53e96c1fcce328e2a/SKILL.md)

关键实现：[scripts/download_open_access.py](https://github.com/alwayswdc/sci-papers-downloder/blob/635b14c6507813dfb20994a53e96c1fcce328e2a/scripts/download_open_access.py), [scripts/search_scopus.py](https://github.com/alwayswdc/sci-papers-downloder/blob/635b14c6507813dfb20994a53e96c1fcce328e2a/scripts/search_scopus.py), [scripts/topic_batch_download.py](https://github.com/alwayswdc/sci-papers-downloder/blob/635b14c6507813dfb20994a53e96c1fcce328e2a/scripts/topic_batch_download.py)

### li5435945-ship-it/cnki-search-skill

[README](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/README.md)

- [cnki-search](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/skills/cnki-search/SKILL.md)

关键实现：[src/cnki_search/download.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/download.py), [src/cnki_search/providers/__init__.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/__init__.py), [src/cnki_search/providers/base.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/base.py), [src/cnki_search/providers/cnki.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/cnki.py), [src/cnki_search/providers/cqvip.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/cqvip.py), [src/cnki_search/providers/crossref.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/crossref.py), [src/cnki_search/providers/openalex.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/openalex.py), [src/cnki_search/providers/wanfang.py](https://github.com/li5435945-ship-it/cnki-search-skill/blob/282efc2d4d7117b1a8a5699faadb9e002ded61ec/src/cnki_search/providers/wanfang.py)

### atsyplenkov/scholar-labs-search

[README](https://github.com/atsyplenkov/scholar-labs-search/blob/bebedc4760b73a4fdfcb2a23d69fd813ea721a47/README.md)

- [scholar-labs-search](https://github.com/atsyplenkov/scholar-labs-search/blob/bebedc4760b73a4fdfcb2a23d69fd813ea721a47/SKILL.md)

### JackKuo666/pubmed-search-skill

[README](https://github.com/JackKuo666/pubmed-search-skill/blob/bc68a03871058c9614147d23a52a6a943bee381c/README.md)

- [pubmed-search-skill](https://github.com/JackKuo666/pubmed-search-skill/blob/bc68a03871058c9614147d23a52a6a943bee381c/SKILL.md)

关键实现：[pubmed_search.py](https://github.com/JackKuo666/pubmed-search-skill/blob/bc68a03871058c9614147d23a52a6a943bee381c/pubmed_search.py)

### JackKuo666/semanticscholar-search-skill

[README](https://github.com/JackKuo666/semanticscholar-search-skill/blob/2c2a8364bbd03dea03c835ab85965452961bc894/README.md)

- [semanticscholar-search-skill](https://github.com/JackKuo666/semanticscholar-search-skill/blob/2c2a8364bbd03dea03c835ab85965452961bc894/SKILL.md)

关键实现：[semantic_scholar_search.py](https://github.com/JackKuo666/semanticscholar-search-skill/blob/2c2a8364bbd03dea03c835ab85965452961bc894/semantic_scholar_search.py)

### masa061580/pubmed-skill

[README](https://github.com/masa061580/pubmed-skill/blob/baedd51e6c148fb7f387922db0e706fb22e70d8a/README.md)

- [pubmed-skill](https://github.com/masa061580/pubmed-skill/blob/baedd51e6c148fb7f387922db0e706fb22e70d8a/SKILL.md)

### FFFold/PubMed-SKILL

[README](https://github.com/FFFold/PubMed-SKILL/blob/04bbad6ddc9802f1ab627d1916f830bea7762453/README.md)

- [PubMed-SKILL](https://github.com/FFFold/PubMed-SKILL/blob/04bbad6ddc9802f1ab627d1916f830bea7762453/SKILL.md)

关键实现：[scripts/pubmed.py](https://github.com/FFFold/PubMed-SKILL/blob/04bbad6ddc9802f1ab627d1916f830bea7762453/scripts/pubmed.py)

### dsebastien/ai-skill-arxiv

[README](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/README.md)

- [arxiv-analyze](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-analyze/SKILL.md)
- [arxiv-monitor](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-monitor/SKILL.md)
- [arxiv-search](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-search/SKILL.md)

关键实现：[skills/arxiv-analyze/scripts/arxiv_fetch.py](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-analyze/scripts/arxiv_fetch.py), [skills/arxiv-monitor/scripts/arxiv_monitor.py](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-monitor/scripts/arxiv_monitor.py), [skills/arxiv-search/scripts/arxiv_search.py](https://github.com/dsebastien/ai-skill-arxiv/blob/bbbe55b4c91ecd0555b819e3f547a7a3f379c8f5/skills/arxiv-search/scripts/arxiv_search.py)
