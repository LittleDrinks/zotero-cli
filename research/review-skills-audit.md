# 文献收集相关 skills：远程综述与谱系类源码核对

核对日期：2026-10-11。范围是本次分工的 8 个仓库；共核对 12 个主要现行 skill 入口，另检查 citation-triangulation 等依赖，并追读检索、分页、校验、下载实现以及必要的数据库参考文档。未安装、未执行陌生仓库脚本、未发起真实论文批量采集。AngelChen 的 2,879 行大文件按目录与关键词定位，完整读了检索、API 翻译、引文策略、全文获取相关段落；未逐行审阅不相关的元分析和模型训练章节。其余主要 SKILL.md 已完整读取。所有结论区分指令编排与实际脚本。下列 GitHub 链接固定到核对提交。

## 1. 先按实际能力区分

| skill / 仓库 | 实际数据来源 | 检索/采集实现 | 它引用的（backward） | 引用它的（forward） | 全文 / 引用语境 | 主要限制 |
|---|---|---|---|---|---|---|
| systematic-literature-review / DeerFlow | 原生 arXiv API | 有单次搜索脚本 | 无 | 无 | 把摘要交给子代理，返回 PDF URL 但不下载/阅读全文 | 默认20、硬上限50、只搜一次、start=0 |
| research-systematic-literature-review / yananlong | 由会话接入的数据库、出版社、会议、Zotero等 | 主要是过程编排；脚本初始化/校验材料 | 要求做，未自带采集客户端 | 要求做，未自带采集客户端 | 要求全文筛选与证据提取，执行依赖现有工具 | 强在覆盖审计，不是下载器 |
| literature-review / K-Dense | 数据库专用 skill + Parallel web辅助 | 搜索委托其他skill；本地聚合、DOI校验、PDF排版 | 过程要求，未自带图采集器 | 同左 | 全文评估由代理完成 | search_databases.py不是检索器 |
| paper-lookup / K-Dense | 18 scholarly APIs，见下文 | API调用规范+5源分页器+JATS/Atom/摘要解析 | S2/OpenCitations规范、OpenAlex工作记录 | S2/OpenCitations/EuropePMC规范 | CORE/PMC/EuropePMC全文；Unpaywall链接；S2语境 | 能力清晰，但没有一条命令把18源全爬完 |
| research-lookup / K-Dense | Parallel Search/Extract/Research；可选OpenRouter Perplexity | 有封装脚本，默认多面向搜索+网页片段提取 | 无稳定引文图枚举实现 | 无稳定引文图枚举实现 | 提取可访问网页证据片段，不自动等同完整全文 | 默认目标60条；每轮top结果；不是可证明穷尽检索 |
| citation-management / K-Dense | OpenAlex、PubMed、Google Scholar；Crossref/arXiv等补书目 | 有真实搜索、BibTeX、校验脚本 | 没有专用引用列表采集器 | 没有专用施引列表采集器 | 以书目/摘要为主，不是全文采集 | Google Scholar是scholarly网页抓取，非官方API |
| literature-review / pinshuai | openags/paper-search-mcp + WebSearch/WebFetch | 检索外包；自带脚本只聚合、DOI检查和排版 | read全文/网页后抽参考文献 | 标成forward，实际是用种子标题作者做关键词搜索 | 外置paper-search read；没有自带语境提取 | 不是严谨的forward citations列表；有个人绝对路径 |
| deep-literature-review / Nullius | INSPIRE、OpenAlex、arXiv，外加文献工作流/MCP | 完整Nullius体系的编排；实际provider实现在同仓库MCP包 | 元数据references + 全文参考表对账 | INSPIRE refersto查询、OpenAlex cites/cursor | 优先arXiv LaTeX源码，PDF后备；保存原始字节与定位证据 | 安装单个SKILL不等于获得整个体系 |
| literature-graph-builder / Nullius | 已经读完的笔记和survey JSON | 图结构校验、渲染/交互QA | 不采集 | 不采集 | 消费已有source-backed edges | 明确不替代检索和源文阅读 |
| scholar-megasearch / TaewoooPark | 外置arxiv-mcp-server、Ai2 Asta、paper-search-mcp；本地arxiv/S2/ddgs/KISTI | 多代理多源编排+本地恢复搜索+合并+PDF下载 | L3+提示词要求扩展 | L3+提示词要求扩展 | OA PDF 3条真实下载路径；Asta snippet_search | 20+源不是20+本地适配器；每源/seed top cap，非全图闭包 |
| landscape-lineage-review / Louis-Chenyang-Lu | Semantic Scholar Graph、OpenAlex、会话学术工具和web | 有scholar_tool.py | S2 references；OpenAlex referenced_works | S2 citations；OpenAlex filter=cites + cursor | S2 contexts/intents/isInfluential；OpenAlex无语境 | 默认300条抓取、top25保留，forward/backward JSON也只保存top25 |
| systematic-review-coordinator / AngelChen-HC | PubMed、Europe PMC、ClinicalTrials.gov、OpenAlex；Scopus/人工导出等 | SKILL内嵌API示例，要求代理生成检索脚本；现成脚本主要用于筛选微调 | 协议要求做，未提供引文crawler | 同左 | 要生成PyPaperRetriever获取脚本；PyMuPDF/OCR | 临床/PICO/PRISMA重流程；多人工批准关卡，部分API说明陈旧 |

说明：表内 12 行中，K-Dense 的原先 `openalex-database`、`pubmed-database`、`biorxiv-database` 没有作为当前独立skill存在于本次树；相关数据库知识已经集中在 `paper-lookup/references/`。Nullius `literature-graph-builder` 是发现主skill依赖后额外展开的邻接skill。表中没有把不同仓库的同名 `literature-review` 混成一个。

## 2. 最贴近用户需求：landscape-lineage-review

它把领域地图（Landscape）与机制谱系（Lineage）分开：先扩词、多查询、归并、主题/时间线，再选1—3个anchor，跟踪“旧假设→局限→新机制→新代价→适用条件”。找后继时同时跑三个渠道：真实引文图、局限转为通用改进查询、不点名种子的其他问题表述。这样能找到没引用种子的平行路线，避免把引文邻居误判为知识全部脉络。默认是3—4跳、每节点2—4个后继、总约15—30核心论文，属于精读的有界图。

真实代码：

- S2：`https://api.semanticscholar.org/graph/v1/paper/{id}/references` / `/citations`。按`next`返回值继续offset分页，单页不超过100，同时请求`contexts,intents,isInfluential`和citedPaper/citingPaper的书目字段。
- OpenAlex backward：先`GET /works/{id}`读`referenced_works`，每批50个工作ID补元数据；forward：`GET /works?filter=cites:W...&cursor=*`，跟`meta.next_cursor`。
- 排序：引用语句里的 limitation/extend/compare 等词、influential、intents、被引数、最近年份混合评分。这个评分是筛读优先级，不是继承关系的实证。
- **很关键：** CLI的`--limit`默认300，`--top`默认25。forward/backward最后先切top再写`--json`；抓过300并不表示落盘300，更不表示全量。搜索也只top请求，没有多页搜全。两个backend是手动选择，报错提示换源，不是自动并集采集。
- 当前OpenAlex请求没有API key参数；search仍用min(200,n)，200属于官方弃用的遗留行为。迁移时应改为账户预算与支持的100页大小。这里是源代码核对，未声称现场API试跑成功。

来源：[SKILL.md](https://github.com/Louis-Chenyang-Lu/landscape-lineage-review/blob/d939b0cefe98fba144069ed71ec5d0d24467672e/skills/landscape-lineage-review/SKILL.md)、[scholar_tool.py](https://github.com/Louis-Chenyang-Lu/landscape-lineage-review/blob/d939b0cefe98fba144069ed71ec5d0d24467672e/skills/landscape-lineage-review/scripts/scholar_tool.py)。

## 3. systematic-literature-review 同名不同实质

### DeerFlow：快速arXiv摘要综述

它的脚本直连`http://export.arxiv.org/api/query`，多词整个包成精确短语，加category/date约束；`start=0`、max_results上限50，只有一次HTTP搜索，没有分页。skill还明确“只跑一次搜索”“不保存检索结果，只保存最终报告”，摘要传给子代理抽问题、方法、结果、局限。PDF URL只是元数据，没有下载与全文分析。它适合快速方向扫描，不能负责单篇种子双向引用穷尽。其固定`/mnt/skills`路径、`task`工具返回前缀和`subagent_enabled`也绑定DeerFlow运行时。

来源：[SKILL.md](https://github.com/bytedance/deer-flow/blob/3461c128967231fd3491a1af537e00d2a63c4bae/skills/public/systematic-literature-review/SKILL.md)、[arxiv_search.py](https://github.com/bytedance/deer-flow/blob/3461c128967231fd3491a1af537e00d2a63c4bae/skills/public/systematic-literature-review/scripts/arxiv_search.py)。

### yananlong：覆盖与召回审计

这是更适合借鉴的审计层：区分comprehensive/bounded/evidence-map/rapid/novelty五档；要求已知seed能被普通检索找到，条件允许时用预留challenge set；要求数据库、双向引文、会议全集、作者实验室、benchmark、旧综述、灰色文献、Zotero交叉检查各有决定与产出。逐轮记录边际新增、找漏后修查询、在精读前冻结候选集，后加论文需要amendment。

但是它的5个脚本是初始化材料、上下文材料校验、PRISMA计数、覆盖问题互链校验、review pack校验，没有网络请求和数据库客户端。严格的流程不应误说成已经拥有搜索引擎。作者自己明确validator通过不等于找到所有论文。

来源：[SKILL.md](https://github.com/yananlong/codex-skills/blob/955fcc435e651834b03768c136dca6b16ccbae08/research/research-systematic-literature-review/SKILL.md)、[recall-assurance-contract.md](https://github.com/yananlong/codex-skills/blob/955fcc435e651834b03768c136dca6b16ccbae08/research/research-systematic-literature-review/references/recall-assurance-contract.md)、[scripts](https://github.com/yananlong/codex-skills/tree/955fcc435e651834b03768c136dca6b16ccbae08/research/research-systematic-literature-review/scripts)。

## 4. K-Dense 系列：当前版本应分别看

### paper-lookup 2.4：最可借鉴的数据访问规范

18源是PubMed、PMC、Europe PMC、bioRxiv、medRxiv、arXiv、OpenAlex、Crossref、Semantic Scholar、CORE、Unpaywall、OpenCitations、PubTator3、Zenodo、Figshare、ROR、BioStudies、DOAJ。其中ROR是机构标识、Unpaywall是给定DOI找OA位置、PubTator是实体注释、Zenodo/Figshare/BioStudies还含数据软件；18不能解读成18个等价论文搜索库。

`paginate.py`真实实现5类（bioRxiv、medRxiv、EuropePMC、OpenAlex、Crossref）的翻页与total对账，默认1000 records / 50 calls，有界截断会明确报告；它不自动调用全部18源，也不实现S2引文分页。S2双向端点、OpenCitations双向端点在reference里以curl调用规范提供，由agent执行。S2的专用references/citations端点允许请求contexts等边字段；OpenCitations Index给PID边，通常需Meta/Crossref补标题，没有引用原句。全文方面JATS解析检测无body的“200成功但只有metadata”；arXiv解析检测Error feed；OpenAlex倒排摘要重建检测位置冲突。最有价值的是这些静默失败防护。

来源：[SKILL.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/paper-lookup/SKILL.md)、[paginate.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/paper-lookup/scripts/paginate.py)、[semantic-scholar.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/paper-lookup/references/semantic-scholar.md)、[opencitations.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/paper-lookup/references/opencitations.md)。

### citation-management 2.3：真实搜索与书目整理

OpenAlex搜索有cursor和失败检测；PubMed是ESearch获得限定PMID列表后EFetch批量取记录，不是无限查询；Google Scholar用`scholarly.search_pubs`网页抓取、逐条2—5秒延迟，失败即返回空列表，citation排序只是已取结果本地排序。它没有遍历S2/Google Scholar cited-by列表的功能。`extract_metadata.py`通过Crossref DOI、NCBI PMID/PMCID转换、arXiv Atom、publisher citation_doi字段取书目。导出/去重/引用准确性可以复用，但它的citation management不是citation graph harvesting。

来源：[SKILL.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/citation-management/SKILL.md)、[search_openalex.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/citation-management/scripts/search_openalex.py)、[search_google_scholar.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/citation-management/scripts/search_google_scholar.py)、[search_pubmed.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/citation-management/scripts/search_pubmed.py)。

### research-lookup 1.7：外部搜索服务证据包

当前9/30版本默认已经是Parallel Search+Extract。不要沿用网上旧版“自动三后端路由Sonar”说法。脚本多轮找近期原始研究、综述、基础研究、方法、反例，再不足时无域限制补搜。默认每pass20条、目标60个去重可提取来源，生成evidence matrix/claim map/ledger。深度模式明确选Parallel Research，Chat也是显式，Perplexity通过OpenRouter必须显式或允许失败fallback。对PubMed/OpenAlex/S2等域做web搜索，不等于逐一调用它们的原生学术API；也没有双向图端点全分页。Extract有内容只能证明取到了片段，不证明书目身份、claim支持或完整全文读过，当前文档已经明确这一点。

来源：[SKILL.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/research-lookup/SKILL.md)、[research_lookup.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/research-lookup/scripts/research_lookup.py)。

### literature-review 1.11：综述方法与输出

当前版明确主检索靠学科数据库工具，Parallel只用于scoping/补充；`search_databases.py`头部明确只处理本地normalized records、不查数据库。`verify_citations.py`查doi.org Handle与Crossref，只做DOI登记和书目复核，不验证论文支持具体论点。它能规范筛选、证据提取、PRISMA、排版，不能一键拉完所有引用。

来源：[SKILL.md](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/literature-review/SKILL.md)、[search_databases.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/literature-review/scripts/search_databases.py)、[verify_citations.py](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/literature-review/scripts/verify_citations.py)。

## 5. pinshuai 与 scholar-megasearch：来源广不等于底层全量

### pinshuai/literature-review-skill

该入口保留K-Dense署名，但改成openags/paper-search-mcp优先；命令还绑定`/Users/shuai/github/paper-search-mcp`。其自带`search_databases.py`虽注释称搜索多个库，实际只导入本地JSON并去重、排序、格式化，没有HTTP。

**最容易误判的是forward citations：** SKILL的实际示例是`paper-search search "title of key paper author year" -s semantic,openalex -n 10`或web搜“papers citing ...”。这是关键词召回，不能返回可核对的全部施引列表；backward则靠read全文/网页提取references。它还有30—50篇最低目标和引用量、名校/h-index优先级，适合筛读启发，但会偏向老论文和既有圈子，不应用于定义穷尽性。

来源：[SKILL.md L446](https://github.com/pinshuai/literature-review-skill/blob/ed62a2899202707b58e87e4cd6ae45792772fe58/SKILL.md#L446)、[search_databases.py](https://github.com/pinshuai/literature-review-skill/blob/ed62a2899202707b58e87e4cd6ae45792772fe58/scripts/search_databases.py)、[verify_citations.py](https://github.com/pinshuai/literature-review-skill/blob/ed62a2899202707b58e87e4cd6ae45792772fe58/scripts/verify_citations.py)。

### scholar-megasearch

强项是fanout、统一schema、provenance、DOI/arXiv/title去重、分波追加、失败源记录以及PDF manifest。20+来源主要来自外置MCP；本地fallback真实只有Python arxiv、semanticscholar、ddgs，另有需凭据KISTI。L3+取前约10个seed扩双向邻居，L4加completeness critic，L5两次critic无新增停止。每源子查询只有15—40条目标，没有对每个引文端点遍历到exhausted的统一实现；critic没想到新词不等于全数据库/引文闭包耗尽。来源catalog还声称arxiv-mcp-server具有citation_graph/semantic_search，具体上游工具需要核对；原生arXiv查询本身不提供双向引用。

PDF脚本真实顺序是已知`pdf_url`→`https://arxiv.org/pdf/{id}`→Unpaywall `best_oa_location`，成功落盘并写manifest。需要保留来源与实际版本；`_is_pdf`实现是`%PDF-` magic **或** content-type，不是严格只验证magic。Unpaywall只试best位置，没有轮遍所有OA位置。SKILL另外提到外置download_scihub fallback，这并不在本地3条OA下载实现中，也不应混称为OA来源。

来源：[SKILL.md](https://github.com/TaewoooPark/scholar-megasearch/blob/a24fa3e3274afe84f958279f8b34bc3c67a6b0b5/skills/scholar-megasearch/SKILL.md)、[sources.md](https://github.com/TaewoooPark/scholar-megasearch/blob/a24fa3e3274afe84f958279f8b34bc3c67a6b0b5/skills/scholar-megasearch/references/sources.md)、[orchestration.md](https://github.com/TaewoooPark/scholar-megasearch/blob/a24fa3e3274afe84f958279f8b34bc3c67a6b0b5/skills/scholar-megasearch/references/orchestration.md)、[search_local.py](https://github.com/TaewoooPark/scholar-megasearch/blob/a24fa3e3274afe84f958279f8b34bc3c67a6b0b5/skills/scholar-megasearch/scripts/search_local.py)、[fetch_pdfs.py](https://github.com/TaewoooPark/scholar-megasearch/blob/a24fa3e3274afe84f958279f8b34bc3c67a6b0b5/skills/scholar-megasearch/scripts/fetch_pdfs.py)。

## 6. Nullius：最强的全文与饱和度纪律，依赖体系也最重

`deep-literature-review`明确为已存在的literature-workflows与provider tools编排，不添加新MCP。它要求按core集合逐轮扩references/citations，记录筛了多少候选、新增多少core；把每个core实际全文参考表全部抽出并逐条对账，未解析identity不能丢弃而要记coverage_debt；方法族分类需源文本，不能仅看标题年份；source-first，先arXiv LaTeX源码，再PDF；保存确切字节/hash和section/equation/page定位，区分literal、normalized、derived。双向引文不是方法继承，后者必须由原文机制证据支持。

继续追到实际provider：

- INSPIRE backward：`GET https://inspirehep.net/api/literature/{recid}?fields=metadata.references`，读记录的完整参考数组；forward是`refersto:recid:{recid}`检索，常规search/next分页。
- OpenAlex backward：读`/works/{id}?select=id,referenced_works`再用`ids.openalex:ID|ID`每50条批量解析；forward：`/works?filter=cites:W...`并cursor分页，支持max_results与落JSONL。
- arXiv：原生Atom查询元数据，`https://arxiv.org/e-print/{id}`获取LaTeX源码；不是arXiv自带前向引文。
- 边语境可通过同体系LaTeX stance pipeline定位bibliography key和实际引用段落，区别于API只给“谁引用谁”。这部分是领域工具，不是单skill安装即用。
- **实际默认网络图仍有界：** `citationNetwork.ts`默认depth2、limit_per_layer20、max_api_calls10，forward每节点只取该size首屏，异常catch后skip；不能拿默认图宣称全量。deep skill的契约要求另外翻页、对账和记录未完成。
- `literature_fetch.py`是INSPIRE/arXiv/Crossref/DataCite等元数据/源码辅助器，默认会生成metadata-only笔记，不能自动当深读完成。
- 另有`citation-triangulation`：比较至少两个来源的同一文献身份，脚本完全离线，不查网络；`literature-graph-builder`只消费已完成笔记，验图边、路径、图片、数学与浏览器交互。

来源：[deep-literature-review](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/skills/deep-literature-review/SKILL.md)、[literature_landscape recipe](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/packages/literature-workflows/recipes/literature_landscape.json)、[providerProfiles.ts](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/packages/literature-workflows/src/providerProfiles.ts)、[INSPIRE client](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/packages/hep-mcp/src/api/client.ts#L809)、[OpenAlex client](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/packages/openalex-mcp/src/api/client.ts#L391)、[citationNetwork.ts](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/packages/hep-mcp/src/tools/research/citationNetwork.ts#L110)、[literature_fetch.py](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/skills/research-team/scripts/bin/literature_fetch.py)、[literature-graph-builder](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/skills/literature-graph-builder/SKILL.md)、[citation-triangulation script](https://github.com/fkguo/nullius/blob/7912331d99d47aafbfb948092d830a5828153321/skills/citation-triangulation/scripts/bin/triangulate_citation.py)。

## 7. AngelChen-HC：临床系统综述协调器

真实skill名是`systematic-review-coordinator`、v8.1，不是仓库名systematic-review-skill。PubMed/E-utilities、EuropePMC、ClinicalTrials.gov v2、OpenAlex有内嵌搜索/分页示例；Scopus需pybliometrics与机构权限，Ovid/EBSCO/WoS等按批准的协议人工导出。ClinicalTrials.gov是试验注册记录，不能算已发表论文库。协议提到included studies的forward/backward chasing，但没有专门引文采集器。Phase6要求代理生成PyPaperRetriever脚本从Unpaywall/PMC/Crossref找全文，再PyMuPDF/OCR并保存text layer；仓库现成scripts主要是训练集、微调、筛选器、指标/审计辅助，而不是现成全数据库下载器。

可借鉴的是known-item检索验证、API间查询语法翻译、更新按入库日期而非发表日期、stable record ID、去重、全文缺失计数、证据锚点与人工筛选。对于CS谱系工具，PICO、RoB/GRADE、几乎每阶段批准和双人临床筛选很重。

存在需修订的当前技术说明：OpenAlex仍写`mailto`提升池、10req/s、100000/day；官方现已按账户预算/key管理、支持100req/s。PubMed部分说usehistory即可超过10000，真正大检索需要核对NCBI上限及按日期拆分，不能照示例承诺无限导出。后者本次官方页面遇到recaptcha，保留为待核对，不在报告中断言已验证。

来源：[SKILL.md](https://github.com/AngelChen-HC/systematic-review-skill/blob/1d7614d23fdbbbf5f070c89cc2ff65d4c5478ce4/SKILL.md)、[scripts目录](https://github.com/AngelChen-HC/systematic-review-skill/tree/1d7614d23fdbbbf5f070c89cc2ff65d4c5478ce4/scripts)、[官方OpenAlex认证](https://help.openalex.org/api/authentication/)、[官方OpenAlex分页](https://help.openalex.org/api/paging/)。

## 8. 给自建skill的具体取舍

1. 用`landscape-lineage-review`的“领域地图→假设/机制/代价/条件谱系”组织结果；保留完整邻居全集，topK只控制精读顺序。
2. 用`paper-lookup`的API接口规范、正确方向、分页、total对账、200响应内容检查做采集底层；Semantic Scholar+OpenAlex并集，OpenCitations校对，不把fallback称并集。
3. 用yananlong的seed/challenge检索回收、channel yield、冻结版本、后增amendment和停止条件做审计。
4. 用Nullius的全文参考表对账、未解析身份待办、actual source+locator、方法族筛查、引用边与机制继承边分开做证据层。
5. 用scholar-megasearch的source/query provenance、失败源记录、按波合并和PDF manifest；不把多个二手索引命中当独立科学证据。
6. 用citation-management做正规书目导出，Zotero负责个人库管理；不要让排版漂亮或DOI能打开变成“研究脉络已经穷尽”的判据。

本次读取产生的源码快照暂存于Windows临时目录 `C:/Users/q2635/AppData/Local/Temp/review-skill-audit/`，无需将这些第三方脚本安装或执行。

## 9. 补漏：其余综述、雷达与证据服务入口（只审 SKILL 文档）

以下 12 个入口已完整读完缓存中的 SKILL.md。除前文已审过的代码，**本节没有审计其脚本、外部 CLI 或后端服务实现，也没有运行其检索流程**。因此“调用某脚本”“有双向引文”均表示文档定义的接口/工作流，不代表分页、覆盖率或全文真实性已验证。部分缓存 URL 是 main，属于获取时快照；提交固定链接见每行。SkillMedev/skills 的 literature-review 与 academic-researcher 版本相同，按同一来源家族记录，不重复计数。

| 项目 / skill（原始入口） | 文献从哪里来 | backward / forward | 实现层级与边界 |
|---|---|---|---|
| [Imbad0202 deep-research](https://github.com/Imbad0202/academic-research-skills/blob/main/deep-research/SKILL.md) | bibliography_agent 制定数据库/关键词/布尔查询；本入口未列具体搜索 API，来源策略外置 agent/reference 文件 | 主入口未定义可执行双向采集；references 提到 citation tracking、Google Scholar/PubMed alerts/RSS | 13-agent、8模式的研究/综述/审稿/监控编排；PRISMA、偏倚评估和证据核查是流程规范。SKILL 里的脚本主要是 ledger/跨文档一致性/权限证据，不能据此推断有论文搜索客户端。强在分工和证据约束，不是独立采集器。 |
| [tuirk SLR-Engine](https://github.com/tuirk/SLR-Engine/blob/main/skills/slr-engine/SKILL.md) | 默认 OpenAlex、Crossref、arXiv、S2；可开 PubMed、Europe PMC、DBLP、IA Scholar；CORE 为 OA resolver；Scopus/WoS/Scholar 手工导出导入 | 明确 `08_snowball.py` 双向滚雪球，seeds优先→T/A include或unsure→dedup→筛新增→重复至closure；S2引用语境排序 | 操作型 skill 驱动已有 Python/SQLite 项目引擎，脚本未审。种子读全文/KeyBERT词汇→PICOC→查询验证→检索→两层筛选→OA下载→审计/PRISMA/RIS。正文声明 cap-hit/HTTP失败有检查，具体分页仍未核对；自动纳入种子需人复核。大量逐步确认对用户当前自动采集目标较重。 |
| [Shalice literature-radar](https://github.com/Shalice-in-AIland/claude-language-assessment-research-kit/blob/16fa21ecce585d8b0b4178d2e9bd2e62aa1ff60d/skills/literature-radar/SKILL.md) | 日常：web search ×项目词汇×venue/preprint，默认上次扫描以来或3周；种子：OpenAlex+S2；已收语料：Crossref记录、出版商页面、所持PDF | Mode S 显式OpenAlex/S2向前向后1–2hop，领域内按引用数排；没有分页/端点/客户端实现细节 | 雷达精度优先，主动承认不是穷尽检索。语料dedup=matrix+PDF文件夹+旧digest+live Zotero；OA全文预筛并声明full/partial/abstract；更正/撤稿/正式版状态监控引用自带脚本但未审。OpenAlex“free no key”是文档旧假设，应按当前官方认证政策校正。 |
| [Shalice literature-review](https://github.com/Shalice-in-AIland/claude-language-assessment-research-kit/blob/16fa21ecce585d8b0b4178d2e9bd2e62aa1ff60d/skills/literature-review/SKILL.md) | 以已给PDF/DOI/引用和Zotero全文为输入；发现新文献交literature-radar | 本入口无引文采集；matrix→Obsidian主题/方法hub是知识组织，不是引用图 | living review matrix为真源，脚本投影Obsidian、dashboard、PDF可读性/notice探测、可选异厂商模型审计。页码来自实际文本marker，缺失给section+可搜索短语；只审SKILL，未核验脚本。适合搜到之后的持续知识库。 |
| [rhowardstone literature-search](https://github.com/rhowardstone/Claude-Code-Scientist/blob/main/.claude/skills/literature-search/SKILL.md) | Craig pipeline：OpenAlex+PubMed关键词、S2自然语言/文档称embeddings；OA依次Unpaywall、bio/medRxiv、arXiv、PMC、EuropePMC、CORE/BASE/DOAJ | 声明bulk pipeline自带forward/backward expansion；SKILL未列endpoint/分页/深度/停机策略 | 强制调用 `run_literature_pipeline.sh` 或 `python -m craig.cli.literature_pipeline`，再PDF缓存/预读/多agent证据摘录。属于绑定Craig宿主的流水线操作文档；具体检索/下载/向量语义实现未审，“1000+篇约2小时”等只是作者宣称。 |
| [SkillMedev literature-review](https://github.com/SkillMedev/academic-researcher/blob/main/skills/literature-review/SKILL.md) | 已有文献+领域数据库/先前综述，未命名具体API | 从3–5中心论文backward/forward snowball为过程要求，无采集器接口 | 纯综述指令：scope→代表文献→方法/限制提取→主题争议→研究缺口；主动区分narrative与systematic，不宣称穷尽。搜索客户端未指定，不能当下载工具。 |
| [SkillMedev systematic-review](https://github.com/SkillMedev/academic-researcher/blob/main/skills/systematic-review/SKILL.md) | PubMed/MEDLINE、Embase及至少一个领域库；MeSH/Emtree+自由词；协议PROSPERO/OSF | included studies参考文献回溯+前向追引，只是流程要求 | 纯PICO/预注册/双人独立筛选/抽取/RoB/GRADE/PRISMA规范，没有端点、现成客户端或分页实现。强制PICO对很多CS方法谱系不合适；“>5000结果建议缩窄”是操作建议，不是高召回保证。 |
| [marciob research-papers](https://github.com/marciob/skill-research-papers/blob/97131ba7007f62374cc689cf7a85fa8fead8bb2b/research-papers/SKILL.md) | OpenAlex/S2广搜；DBLP清CS书目、ACM规范记录、PubMed生医、arXiv前沿、SSRN社科；官方API用curl，ACM/SSRN先web | description说trace citation graphs；主SKILL未给双向引文命令/端点/分页，相关细节外置api-playbook | 有 `scripts/fetch_and_parse` 接口文档，脚本未审；OA cascade=arXiv HTML/PDF→PMC XML/HTML→Unpaywall→OpenAlex最佳OA→S2 openAccessPdf→Crossref TDM→DOI落地页。全文缓存+read_plan+末尾hash sentinel+图提取是机械读到末尾辅助，不能证明理解或解析无损。默认15–30候选，是深入shortlist而非穷尽。SKILL两处cascade顺序略有差异，执行需看真实脚本。 |
| [stephenlzc literature-reviewer-skill](https://github.com/stephenlzc/AI-Powered-Literature-Review-Skills/blob/b4e4c7e8834993fa517927fe6c57978192e64c21/SKILL.md) | 浏览器访问CNKI高级检索、WoS、ScienceDirect，PubMed网页+Google Scholar web search；无API配置 | 无backward/forward采集流程 | 浏览器动作+写作prompt编排；每库前50，筛中英文各15–25篇。所谓verification只是字段完整和DOI格式，并未DOI解析/来源核验；“深度分析”之前没有强制全文获取步骤，不能凭摘要生成实验细节。标题Levenshtein“距离>0.85重复”表述也混淆距离/相似度。适合双语入门综述模板，不适合用户的谱系穷尽目标。 |
| [Zachariah9420 lit-review](https://github.com/Zachariah9420/lit-review-skill/blob/bac6672e5ac0dfce72eb2172cc1fed2e82551770/SKILL.md) | S2搜索/论文详情；Crossref书目与存在性交叉查；arXiv预印本；Unpaywall+OA全文位置；中文引文有GS工具则补查 | `lit_api.py snowball ID --direction both`，明确citations追新、references追经典；脚本未审，分页/截断未验证 | 文档明确必须附Python标准库脚本，不能只装SKILL；search→brief→pick、verify-batch、撤稿/版本、RIS/BibTeX。默认摘要层支持度核查，关键疑点才OA全文升级。0被引/不在DOAJ等quality-warning规则不宜当CS新论文可靠性判据；建议借用查核+证据隔离，不照搬期刊/引用数硬门槛。 |
| [K-Dense bgpt-paper-search](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/bgpt-paper-search/SKILL.md) | 远程BGPT自身证据库，MCP `https://bgpt.pro/mcp/stream` 或`/sse`；search_papers/lookup_paper DOI | 未提供引文图枚举；`min_citations`实际是本文参考文献数量，**不是被引次数** | 远程服务接入说明，非本地数据库。num_results 1–100默认16，没有offset/page/cursor；variant queries只能补覆盖。claim/experiment/stats/provenance为有界抽取；文档V4最多5 evidence units/篇、2 passages/unit、320字符/passage，且作者smoke-test实际返回legacy空evidence。不能保证完整全文、完整证据或系统综述覆盖；我们未测服务。 |
| [K-Dense paperzilla](https://github.com/K-Dense-AI/scientific-agent-skills/blob/92ace75ac21efe19a620434e0ca4e356081fe807/skills/paperzilla/SKILL.md) | Paperzilla账号的project recommendations/feed与canonical papers，官方`pz`CLI0.7.1，服务`https://paperzilla.ai`；上游源由项目配置 | 没有参考文献/施引列表采集命令 | 服务操作skill非全球文献检索器。feed浏览limit/offset/total；feed search limit≤100+offset+has_more，说明可翻页但脚本未审。markdown可能pending，成功退出不能等同读到全文。推荐id和paper id要分开；相关分数不是证据质量，since是推荐ready日期非论文出版日。 |

这批入口的共同启示：名字带systematic/deep/research并不等于具有采集实现。应分别记录：①搜索计划；②原生数据库客户端；③完整分页/截断状态；④双向引文边；⑤OA全文定位/下载/解析；⑥原文证据支持的研究关系。凡只审SKILL的项目，不能将“文档要求做”写成“源码已经正确实现”。

更贴合用户目标的组合仍是：landscape-lineage-review的三通道谱系推理 + yananlong的覆盖审计 + Nullius的证据锚定/coverage debt + Zotero入库；可额外借鉴SLR-Engine的可恢复阶段状态、Shalice的持续雷达/版本与撤稿监控、Zachariah的引用核查接口。真正“全取”必须由底层记录每源每方向的reported count、received count、cursor终止、限额/失败/去重情况，而不是综述prompt写一句“穷尽”。

## 10. SLR-Engine 进一步源码核对：有采集流水线，但 closure 不是完整引文闭包

核对 2026-10-11 获取的 `main` 原始源码（GitHub API限流、Git连接失败，无法固定当前提交；以下明确为当天取得的 main 快照）。仅读码，没有安装/执行。审阅了 stage02/05/06/08、snowball、八个来源adapter的网络/搜索部分、OA resolver、fulltext validation、sanity与store相关逻辑。**本节取代第9节中SLR-Engine“脚本未审”的状态**；其它第9节项目依然只审SKILL。

### 10.1 双向引文究竟从哪里取

实际进入候选集的引文图只有 **OpenAlex**，不是OpenAlex+S2并集；没有用标题关键词冒充forward citations。

- 种子解析：`GET https://api.openalex.org/works/{WID}`，没有WID时用 `/works/doi:{DOI}`。无DOI/WID的种子直接skip；无标题搜索兜底。
- backward：读取work的 `referenced_works`，每50 ID调用 `/works?filter=openalex:W1|W2|...&per-page=200`。没有自定义backward数量cap，但只包含OpenAlex成功匹配的参考文献ID；批次失败就continue，未补抓原文完整参考文献列表。
- forward：读取work的 `cited_by_api_url`，加 `per-page=200&cursor=*`，按 `meta.next_cursor` 续页；空results或无next结束。**外层stage08默认 `--max-per-seed=200`，只对forward生效；拿到前200个就break，默认通常只覆盖一页。** 每轮再跑也重拿同一前200，并不沿上次cursor续取。
- S2只给OpenAlex候选排序。先找已有S2 source_id或 `GET /graph/v1/paper/DOI:{DOI}?fields=paperId,externalIds`，再调用 `/graph/v1/paper/{id}/references` 或 `/citations`，请求contexts/intents/isInfluential及两端paperId/externalIds。`get_paper_edges` 有offset/next逻辑，默认总limit1000、页limit1000。rank= influential100、methodology/extension50、result-comparison25、background10、其余5。**rank_map只用来给OpenAlex生成的候选打分，S2独有边不会加入候选。contexts虽然请求了，最后只保留snowball_rank，没有保存语境字符串作论证证据。**
- 先截断再排序：stage08先从OpenAlex generator收前200个forward候选，然后才按S2 rank排序，所以也不是“所有施引论文中选最重要200篇”。

源码：[snowball.py](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/snowball.py)、[08_snowball.py](https://github.com/tuirk/SLR-Engine/blob/main/scripts/08_snowball.py)、[S2 adapter](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/semantic_scholar.py)。

### 10.2 closure 的实际判据和漏报风险

stage08每次运行只做一轮；dedup→筛新增→再跑snowball靠操作层重复，不是内部自动跑到闭包。起点是所有 `title_abstract` 的 include/unsure，from_seed优先；代码**没有**按文件开头docstring所说优先full_text筛选结果。

结束条件是：本次T/A include+unsure的 `COUNT(DISTINCT record_id)` ≤ 上次snowball记录的included_count，就立刻写 `closure=True` 并return。它没有检查未筛候选、未处理边、每种子的截断、失败、源覆盖或图版本。这只是“已纳入起点数量不增加”的工作流稳定信号。例如：上轮API失败没有新候选，下一轮count不变→直接closure；纳入集合换了一批但总数相同→也closure。更换方向/max-per-seed后count不变，同样可能在真正采集之前就退出。

雪球底层 `_resolve_seed` 与 `_walk_forward` 捕获所有异常后return；`_batch_fetch_works`异常后continue。**因此很多网络/API失败不会抛到stage08的failures计数里**。与普通搜索adapter不同，这几条OpenAlex请求既没有重试/错误记录，也不传配置的OpenAlex API key，只有mailto和User-Agent；普通搜索和OA resolver反而实现了Bearer认证。当前认证与分页政策变化对这条旧路径尤其敏感，不能把空generator算“没有引用”。代码仍请求旧 `per-page=200`（当前官方推荐/上限应以现行文档为准）。

审计数字也要小心：事件 `new_records_added` 来自 `taken`，即已尝试插入的非自引用候选数，**包含已存在的记录**；stdout末尾也承认“many may be dups”。更可靠的边增量是 `new_links`，也不能代替unique新增paper数。没有记录每方向API reported总量、cursor完成与truncated状态。

### 10.3 普通搜索：确有八源，但默认有相关性截断与一页来源

共同入口stage02 `--max-records` 默认 **2000/源/本次查询**。每来源一个query文件（不是自动query fanout）；长OpenAlex布尔OR组拆分后仍受共同cap。有网络重试，普通adapter会记录请求失败；stage02区分错误导致0与真0，以及部分返回后失败。不过sanity主要比较ingested数与全局cap，不等于reported count对账。

| 来源（原始源码） | 端点与分页 | 影响“全取”的实际限制 |
|---|---|---|
| [OpenAlex](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/openalex.py) | `/works?search=...`，cursor，per-page200；Authorization Bearer | 默认 `has_abstract:true` 排除没摘要的文献；分数低于本query最高分的 **3%** 就提前停止；不是枚举所有匹配结果。该提前停止没专门写coverage截断事件。 |
| [Crossref](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/crossref.py) | `/works`，cursor，rows200；结构化filter与query.bibliographic/title | relevance按score降序，低于最高分 **40%** 结束；即便没有到2000也可能被主动截尾。Crossref自由词是排序，不等于严格布尔集合。 |
| [Semantic Scholar](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/semantic_scholar.py) | `/graph/v1/paper/search`，offset，limit≤100 | 是实际API keyword query，不是文档声称的独立embedding端点；请求errors会记录。默认engine2000不保证S2接口允许如此深翻。 |
| [PubMed](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/pubmed.py) | ESearch一次取ID，retmax=min(max_records,10000)、usehistory=n；EFetch每200 ID | **没有ESearch分页/时间分片**；最多首10000 ID，默认2000。没把ESearch count与收到ID对账。 |
| [Europe PMC](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/europepmc.py) | `/webservices/rest/search`，pageSize100，cursorMark→nextCursorMark | 到空页/游标不变/缺失或2000cap停止，有真实分页；时间条件按PUB_YEAR年粒度。 |
| [arXiv](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/arxiv.py) | `/api/query`，start/max_results每200，3秒间隔 | submittedDate倒序，到cap/空页结束；语言参数忽略。检索没有施引边。 |
| [DBLP](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/dblp.py) | `/search/publ/api?q=...&h=min(max_records,1000)` | **单请求，无offset分页**，最多1000；传入日期/语言未使用。若engine cap2000，实际1000截断不会触发“等于全局cap”的检测。 |
| [IA Scholar](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/ia_scholar.py) | `https://scholar.archive.org/search?format=json&limit=min(max_records,1000)` | **单请求，无分页**；兼容猜测三种返回shape，未验证live服务；传入日期/语言未使用；同样可能漏cap警告。 |

代码：[02_search_open.py](https://github.com/tuirk/SLR-Engine/blob/main/scripts/02_search_open.py)、[sanity.py](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sanity.py)、[共用请求重试](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/sources/__init__.py)。

### 10.4 OA全文获取与验证

这里确实有实现，明显强于只写“下载PDF”的综述prompt。

resolver按来源、版本、文件格式排序并URL去重，收集所有候选：Europe PMC→PMC→OpenAlex→Unpaywall→arXiv→CORE→Crossref，再逐个尝试直到一个成功。OpenAlex收best_oa_location + oa_locations；Unpaywall收best + all，需email；CORE需配置启用+key，DOI/PMID查询只取首条downloadUrl；Crossref只纳入已有生效Creative Commons许可的text-mining链接。PMC有PMCID便构建PDF链接；EuropePMC先标isOpenAccess才给XML/PDF。arXiv按可信ID/域名/DOI提取，避免将其它DOI数字误认arXiv号。

stage05会记录可重试的resolver失败，无候选且失败时留未解决记录，不直接宣称closed；但底层 `_get_json` 把**所有非重试型HTTP错误（含401/403）返回None**，只有408/429/5xx/网络等耗尽后抛LookupFailed，因此认证/访问失败仍可能被当没收录；“无OA”不是对所有库充分证明。

stage06默认最多尝试10000篇，成功一个就取消其余候选；不自动下载OA landing page，而把链接交人工。格式按文件字节检测，不信HTTP200/Content-Type：HTML可见文本≥3000字符，XML检查Elsevier原文/JATS body和文本长度，纯文本也有长度门槛；拒绝bot/JS/app shell/metadata-only，生成not_downloaded清单，支持重验证与失败候选重试。

**验证仍是启发式，不是全文完整性证明**：任何被检测为PDF的字节立即通过，没有尝试打开PDF/核页数/可读文本/文章标题DOI，因此损坏PDF、只一页的摘要或错误论文也可能被接受；HTML长度达3000先放行，较长非正文页面可能漏过。后续有全文筛选流程，但不能将stage06的success等同“正确论文已完整读完”。

源码：[oa_resolver.py](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/oa_resolver.py)、[05_resolve_oa.py](https://github.com/tuirk/SLR-Engine/blob/main/scripts/05_resolve_oa.py)、[06_download.py](https://github.com/tuirk/SLR-Engine/blob/main/scripts/06_download.py)、[fulltext_validation.py](https://github.com/tuirk/SLR-Engine/blob/main/slr_engine/fulltext_validation.py)。

因此SLR-Engine适合作为**有真实采集实现的可恢复综述流水线参考**，不应作为“已经穷尽一篇论文全部前后引文”的现成保证。移植最值得保留的是候选队列、来源原始记录、双向边、筛选状态、OA多候选回退与失败清单；必须改造的是各源完整性对账、S2/OpenAlex引文并集、认证/重试、分页continuation、truncation字段、原文参考文献漏边补全，以及根据未处理frontier/错误债务而非一个count判closure。
