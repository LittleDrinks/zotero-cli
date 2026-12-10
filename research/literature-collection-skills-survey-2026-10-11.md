# 文献收集 skills 全景调研与源码对照

调研日期：2026-10-11。目标：围绕一篇 CS 论文，尽量完整取得「它引用的」「引用它的」文献，区分方法继承、实际应用、比较、批评与平行路线，形成可核查的研究脉络。

## 1. 结论

没有发现一个已经核查的 skill，可以默认完成「跨库双向引文全取 → 全文逐边核验 → 完整研究谱系」全部工作。最接近的实现仍有 Top N、分页、身份解析、来源覆盖或证据保留的缺口。skill 是操作契约；能否采集取决于其背后的 API 客户端、脚本、MCP 或浏览器流程，不能只看名字和来源数量。

最值得组合借鉴的是：

1. **landscape-lineage-review**：领域地图与机制谱系分开，追踪旧假设、旧局限、新机制、新代价与适用条件；有真正的 OpenAlex/Semantic Scholar 双向客户端和 S2 引用语境，但默认只保存排名前 25。
2. **K-Dense paper-lookup**：原生学术 API、分页/总数对账、JATS/Atom/摘要解析与静默失败检查；属于数据访问工具箱，尚非统一引文全集采集器。
3. **yananlong research-systematic-literature-review**：已知种子回收、挑战集、检索渠道收益、遗漏修补、候选冻结与修订记录；主要是覆盖审计，不是网络采集器。
4. **Nullius deep-literature-review**：全文参考表逐条对账、未解析身份债务、实际原文与页节定位、方法族审查；底层有真引文 API，但默认网络图仍有数量/深度上限。
5. **openags / scholar-megasearch / lit-search**：分别借鉴明确的截断状态、多源来源账本、原始分页与可恢复流水线；不能直接继承它们的“完整”表述。
6. **AMiner paper-source-trace / Asta**：从引用边进一步读实际引用句子与内容片段，判断用途。引用关系本身不能证明方法继承。

你现有的 `literature-lineage/SKILL.md` 已是这种组合的工作流雏形，**目前只有指令，没有上述采集脚本实现**。本轮没有把第三方 skill 安装进来，也没有改写现有 skill。用户随后安装的 **shiquda/openalex-skill 0.1.3** 已在本机实际验证搜索、双向查询、自动分页和内容API下载，见 [实测报告](openalex-live-verification.md)。它可直接作为OpenAlex适配层，但实测也发现参考表/索引计数差异与种子年份/DOI冲突。

## 2. 本轮怎么查，查到哪一层

用户指定的 Tavily Research 已尝试，返回需要 API key，未能运行 Research 模式。随后完成 16 组 Tavily Advanced Search，交叉使用 GitHub 原仓库、Skills 索引和原作者文档补漏。Tavily 普通搜索后期也遇小时限额；GitHub 匿名 tree API 后期遇 403，使用原始文件与只读仓库资料继续核对。

搜索词覆盖：paper-search、literature-search、literature-review、systematic-review、citation/snowball/forward/backward、arXiv、PubMed/EuropePMC、OpenAlex、Unpaywall/CORE、Zotero、论文下载/文献收集/中文学术、NBER/SSRN，以及 auto-research。初始抓取 42 个仓库目录树、313 个候选 SKILL 链接，其中 307 个抓取成功；这只是第一批文档数量，包含大小写重复、镜像、导航和无关条目，**不等于 307 个独立采集器，更不等于逐份源码审计完成**。后续又补入引文、中文浏览器、Google DeepMind、Firecrawl 等系列。

交付清单保留全部候选，包括排除项及失效线索，以便继续补漏。详读/代码核对状态分开记：

- **源码核对**：读了实际请求、分页、截断、数据转换或下载核心路径；未执行第三方采集代码，不保证实时服务成功率。
- **SKILL 详读**：完整阅读操作文档，但外部依赖/脚本未逐项审计，能力表述限于文档定义。
- **候选归档/外围**：已获取文档或确认目录，未据此宣称具有采集能力。

合并补漏后，完整清单是 **362个去重后的仓库路径、116个仓库**，包括镜像/外围；不能解释成362个独立采集实现。完整候选见 [candidate-inventory.md](candidate-inventory.md) 与 [candidate-inventory.csv](candidate-inventory.csv)。逐项证据见 [citation-skills-audit.md](citation-skills-audit.md)、[review-skills-audit.md](review-skills-audit.md)、[local-paper-skills-audit.md](local-paper-skills-audit.md)。这些文件中的固定提交链接优先于本文 HEAD 链接。前述静态审计未运行新发现的第三方代码；随后应用户要求，仅对其已安装OpenAlex做了实际验证。

这里的“尽量不漏”指检索词、类别、来源和原仓库的覆盖过程可复查；不能声称互联网所有 skills 已穷尽。

## 3. 先区分六种能力

| 层次 | 实际回答的问题 | 不能替代什么 |
|---|---|---|
| 关键词/语义发现 | 哪些论文可能与主题相关？ | 不能用标题搜索代替完整施引列表 |
| 引文图采集 | A 的参考文献有哪些？哪些 B 引用了 A？ | citationCount 只是数字；related_works 是相关性，不是引用边 |
| 全文取得 | 哪个版本的 PDF/HTML/XML/TeX 真正下载成功？ | OA URL、HTTP 200、`.pdf` 后缀都不能单独证明拿到论文 |
| 引用语境 | B 在哪里、因为什么引用 A？ | 搜索摘要/网页 snippet 不是正文的施引句子 |
| 研究谱系 | B 怎样修改/应用/反驳 A？还有哪些未引用 A 的平行路线？ | 年份排序、中心性和引用意图评分不能自行证明机制继承 |
| 库管理/持续雷达 | 保存、去重、导出、增量监控、版本和撤稿维护 | Zotero 本地语义搜索不是全网文献搜索；每日 Top 5 不是历史全集 |

因此，一个号称“20+ 来源”的 skill，可能有 20 个主题搜索适配器，但引文关系只有 OpenAlex；另一些名称带 systematic 的 skill 甚至完全没有网络搜索代码。

## 4. 论文和引文究竟从哪里来

| 来源 | 搜索/书目 | 它引用的（backward） | 引用它的（forward） | 全文/引用语境与边界 |
|---|---|---|---|---|
| Semantic Scholar | Graph API 搜索、详情、作者、摘要等 | `/graph/v1/paper/{id}/references` | `/graph/v1/paper/{id}/citations` | 专用边端点可请求 `contexts/intents/isInfluential`，须分页；语境只对部分边可用。`openAccessPdf` 是链接，不保证全文完整 |
| OpenAlex | `/works` 搜索/筛选，DOI/W-ID 身份 | work 的 `referenced_works`，批量补元数据；或相应过滤 | `/works?filter=cites:W...`，cursor 翻页 | 本次官方文档已提供缓存 PDF 和 GROBID TEI 内容 API；不是仅元数据平台。TEI 仍可能漏/错参考、没有 OCR；metadata 本身通常不含引用原句 |
| OpenCitations | 以 PID 关系为主，标题等需补元数据 | Index `/references/{id}` | Index `/citations/{id}` | 开放引用边校对源；不能直接当引用意图/应用关系数据 |
| Crossref | DOI 注册元数据、期刊/会议、出版商等 | 出版商提交的 reference 字段，可能缺失或未解析 DOI | 普通 works REST 不能当成通用完整反向引文枚举器 | DOI 能解析只说明身份/登记，不能证明某论点获支持；全文/TDM link 也受可用性与权限影响 |
| arXiv | Atom 搜索、ID、日期/类别、版本 | 原生搜索 API 没有完整引文图；需解析正文/参考表或接第三方图 | 同左，靠 S2/OpenAlex 等 | PDF、HTML、部分论文的源码适合原文阅读；不要把 arXiv 搜索结果当引用网络 |
| DBLP / OpenReview / CVF / ACL Anthology | CS 会议期刊核验、接收列表、论文/版本发现 | 各站能力不同，不能统一假定有双向图 | 同左 | 适合补 CS venue 全集与开放正文，弥补只搜 arXiv 的覆盖缺口 |
| PubMed / Europe PMC / PMC | 医学检索、MeSH、PMID/PMCID、开放全文 | PubMed ReferenceList 视记录而定；Europe PMC 有参考文献服务 | Europe PMC 有 citation 服务/相应查询 | Europe PMC/PMC 可提供 XML；PubMed→PMC 同篇映射不是引文。对纯 CS 论文依赖 PMID 会漏 |
| INSPIRE | 高能物理领域元数据与图 | `metadata.references` | `refersto:recid:...` | Nullius 的强项；不能把领域覆盖推广到全部 CS |
| Unpaywall / CORE / OpenAIRE / 仓储 | DOI OA 定位，或聚合仓储搜索 | 不是统一引文图来源 | 同左 | Unpaywall 找位置而非托管论文；需区分 landing page、PDF、作者稿和正式版 |
| Google Scholar | 本次见 requests/BeautifulSoup、scholarly、浏览器三种路线 | 通常还要读原文 references | 浏览器 Cited by 页面可追踪，易限流/验证码 | 这些 skill 使用的是网页/第三方封装，不能称 Google 官方学术 API；要记录实际翻页、cluster 身份与失败 |
| CNKI / 万方 / 维普 | 本次以浏览器 DOM、Selenium 和页面导出接口为主 | 页面有栏目不等于 skill 真抓了栏目条目 | 同左 | cookjohn CNKI detail 实际仅读引文标签和计数；不能当双向采集已实现 |
| WoS / Scopus / IEEE / ACM | 官方 API、机构导出或浏览器，依项目不同 | 不能由平台底层能力推断 skill 已调用 | 同左 | alwayswdc 的 Scopus 实际只搜索与计数；openags ACM 搜索走 Crossref 出版商元数据。付费检索与全文权限也不同 |
| Firecrawl Research / BGPT / Paperzilla / Nia | 商业/远程索引或项目服务，不是本地学术数据库 | 按各服务接口 | 按各服务接口 | Firecrawl 文档有 references/citers 意图排序；BGPT 是有界证据搜索；Paperzilla 是账号项目推荐 feed；Nia 偏索引已有论文。均不能默认推断全量引文能力 |

官方核对：[S2 Graph](https://api.semanticscholar.org/api-docs/graph)、[OpenAlex 引文](https://help.openalex.org/data/works/citations/)、[OpenAlex attributes](https://help.openalex.org/data/works/attributes/)、[OpenAlex 全文](https://help.openalex.org/access/fulltext/)、[OpenCitations API](https://api.opencitations.net/index/v2)、[Crossref REST](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)、[arXiv API](https://info.arxiv.org/help/api/user-manual.html)。

OpenAlex 旧 skill 的配额说明尤其需要更新：当前推荐每页最多 100；200 是弃用中的旧写法；旧 mailto 不再带来额外预算。认证页与弃用页关于匿名访问存在文字差异，集成应使用当前认证页、账户预算与真实错误状态，不照搬“永远无 key、无限调用”。[认证](https://help.openalex.org/api/authentication/)、[分页](https://help.openalex.org/api/paging/)、[弃用](https://help.openalex.org/api/deprecations/)。

## 5. 核心实现横向对照

表中「真双向」只表示存在实际关系端点，不表示已收全；上限是本次所读版本默认/实现，非平台本身最大能力。

| 项目 / skill | 原理、实际来源 | 双向引文/分页 | 全文、语境和主要限制 | 建议 |
|---|---|---|---|---|
| [shiquda openalex-skill 0.1.3](https://github.com/shiquda/openalex-skill) | 用户已安装，本机实测；原生OpenAlex API、内容API | 真双向，真实`--all` cursor循环；实测后向21条，前向两页10条 | 内容API PDF下载/解析成功；详情28参考ID但查询21、PDF32条；年份/DOI冲突需核验，无跨库/语境层 | 当前可用的OpenAlex执行适配器；补coverage和原文对账 |
| [landscape-lineage-review](https://github.com/Louis-Chenyang-Lu/landscape-lineage-review) | OpenAlex/S2 客户端 + 领域地图/机制推演 | 真双向；S2 offset/next；OA forward cursor、backward IDs 分批 | S2 保留 contexts/intents；默认最多抓 300，最终 JSON 也只留 top25；两库手动选择非自动并集 | 谱系组织最贴近目标；必须把采集全集与精读 shortlist 分开 |
| [K-Dense paper-lookup](https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/paper-lookup) | 18 类服务访问规范；实际 paginator 支持 5 类 | S2/OpenCitations 双向为接口指南；5 类真实分页默认 1000 条/50 调用 | JATS 无 body、Atom error、倒排摘要冲突等检查；不是统一遍历全部库 | 最适合底层适配合同与解析防护 |
| [dsebastien scholar-citations](https://github.com/dsebastien/ai-skill-scholar) | Python → OpenAlex | backward IDs 默认截100；forward cursor 默认100 | 无施引句子；取回后本地筛选还会缩小结果 | 简洁双向适配器样板 |
| [ultimatile citation-survey](https://github.com/ultimatile/citation-survey-skill) | Python/httpx → OpenAlex | 两方向 cursor，默认最多2000 | 无全文语境；arXiv身份解析/CLI key参数有静态缺陷 | 分页可借鉴，不能原样当成熟实现 |
| [openags paper-search](https://github.com/openags/paper-search-mcp) | 多源真实搜索 + 统一结构/下载回退 | 关系实际只 OpenAlex；单跳最多500/5页/8请求/60秒，明确 truncated/stop_reason | 已知 PDF→仓储→Unpaywall；Google Scholar 是网页抓取且没有 cited-by 实现 | 借鉴显式截断、失败与来源记录 |
| [paper-search-pro](https://github.com/O0000-code/paper-search-pro) | OA 主检索；S2/Crossref/PubMed/arXiv 等补充 | OA 双向；默认refs50/citing100；S2 fallback 单请求不跟 next | 不负责 PDF；无引用句。相关性门限与限跳主动减少范围 | 主题收集和查询审计好；不是引文全集 |
| [SLR-Engine](https://github.com/tuirk/SLR-Engine) | Python/SQLite 阶段引擎、多源检索、筛选/OA下载 | 雪球入库实际 OpenAlex；backward分批、forward cursor但默认每种子200 | S2只给排序信号，不收S2独有边；closure不计失败/截断，异常可静默跳过 | 可恢复阶段状态值得借鉴；闭包声明需要补强 |
| [Agents365 scholar-deep-research](https://github.com/Agents365-ai/365-skills/tree/HEAD/plugins/scholar-deep-research) | 7 主搜索源，8阶段循环/缓存/报告 | OA forward单请求默认50，S2分页仍受50cap；默认8seed/depth1 | 请求未保留S2 contexts；graph扩张更多是候选发现而非完整显式边图 | 借鉴状态/修补流程；须重写全集图层 |
| [luwill lit-search](https://github.com/luwill/research-skills/tree/HEAD/lit-search) | 多源独立召回、原始页、gold recall与筛选 | **实际雪球依赖EuropePMC/PMID**；OA搜索转换丢 referenced_works | CS DOI-less/无PMID论文有明显图扩张缺口；S2配置不等于已实现源 | 高召回工程可学，不能当通用CS双向器 |
| [Nullius deep-literature-review](https://github.com/fkguo/nullius) | provider/workflow 编排，OpenAlex/INSPIRE/arXiv | provider真双向；默认 citationNetwork仍 depth2/每层20/10调用 | 全文参考对账、coverage_debt、hash+locator；默认图不是全集 | 证据纪律与遗漏账本最值得借鉴 |
| [yananlong systematic review](https://github.com/yananlong/codex-skills/tree/HEAD/research/research-systematic-literature-review) | 审计契约与5个本地校验脚本 | 要求双向和渠道覆盖，未实现网络客户端 | seed/challenge回收、冻结候选、修订遗漏 | 给其他采集器加覆盖审计层 |
| [DeerFlow systematic-literature-review](https://github.com/bytedance/deer-flow/tree/HEAD/skills/public/systematic-literature-review) | 一次arXiv查询→摘要分析/综述 | start=0、默认20、最多50；无图 | 无PDF下载、无全文分析；不保存候选检索数据 | 快速方向扫描；不适合本目标 |
| [K-Dense literature-review](https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/literature-review) | 综述方法/本地聚合与doi书目校验 | search_databases.py不查询网络 | verify_citations只验证DOI/书目，不验证论点支持 | 搜集后的筛选与写作层 |
| [K-Dense research-lookup](https://github.com/K-Dense-AI/scientific-agent-skills/tree/HEAD/skills/research-lookup) | 当前默认Parallel Search+Extract；显式Research/Perplexity | 网页来源搜索，无引文全集遍历 | 默认多pass证据包；取到片段不是全文读完 | 补漏与证据查找；旧Sonar默认说明已过时 |
| [pinshuai literature-review](https://github.com/pinshuai/literature-review-skill) | 外置openags优先，自带脚本只聚合本地JSON | “forward”示例实际是搜论文标题/作者/年份，非施引端点 | 路径绑定个人环境；数量/被引/h-index门槛会偏置 | 方法模板可看，不能作为真forward实现 |
| [scholar-megasearch](https://github.com/TaewoooPark/scholar-megasearch) | 多MCP fanout；本地arxiv/S2/ddgs等fallback | 有限seed/邻居；无统一逐源全集分页 | provenance/失败/manifest好；critic停止不代表索引耗尽 | 多源编排与日志层 |
| [AMiner deep-search](https://github.com/CanXiangCC/aminer-open-skill) | AMiner开放平台：keyword/QA/cursor检索与扩词 | relation接口backward默认20/seed；没有全forward采集 | 目标数量/轮数/新增阈值有界 | 中文/跨域发现补充，不是全图器 |
| [AMiner paper-source-trace](https://github.com/CanXiangCC/aminer-open-skill/tree/HEAD/skills/paper-source-trace) | 输入全文→引文/概念/论点与来源图；AMiner补身份 | 本身不是forward抓取器 | 12类引用角色；主抽取由agent承担，图渲染脚本不能证明抽取正确 | 借鉴实际应用/基线/批评等语义分类 |
| [AllenAI Asta plugins](https://github.com/allenai/asta-plugins) | 原作者S2/内容搜索与criteria检索，find/interactive分开 | papers citations可取有界施引；并非全集工作流 | snippets/annotations能定位内容；部分interactive字段未填 | 强内容发现与原文线索，需接分页/覆盖层 |
| [ARIS research-lit / prior-art-search](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) | 多工具路由、来源矩阵、paper bank | S2 helper只有search/detail，OpenAlex helper单页且丢refs | 默认all不含S2/OpenAlex/DeepXiv等；alphaxiv用于读单篇 | 研究启动/先例判断，不等于图采集 |
| [Microsoft ResearchStudio paper-search](https://github.com/microsoft/ResearchStudio/tree/HEAD/ResearchStudio-Idea/skills/paper_search) | 6API来源并发、多查询并集、DOI/arXiv/标题去重 | 文档与主编排未定义双向图采集 | 默认每源10；另加model_knowledge必须核验。仅审入口/主编排，未逐适配器审计 | CS主题搜索候选入口 |
| [Google DeepMind science-skills](https://github.com/google-deepmind/science-skills) | arxiv/openalex/europepmc/biorxiv/pubmed五个单库技能 | EuropePMC有双向服务；OA脚本实际仅手动page | 默认OA限制可能漏非OA；文本化XML会丢xref映射；详见分项审计 | 原生学科接口示例；仍需统一图层 |
| [Firecrawl research-index / research-papers](https://github.com/firecrawl/skills) | 远程论文摘要索引，PubMed/bio/medRxiv+arXiv；HyDE语义搜索 | 文档提供mode=similar/citers/references，按intent、k排序；未审后端 | read-paper按问题给正文片段；没有全取分页契约 | 有用补充，不能把k邻居输出称全集 |
| [yuan1z nature-academic-search](https://github.com/yuan1z0825/nature-skills) | 分层路由：多源、书目、MeSH、严格他引影响审计 | 引文用途由workflow外置；本轮未审其全脚本 | 不能与wp-a同名包混同；另有citation/reader/downloader/pipeline | 按工作流组合，见后文文档层列表 |
| [wp-a nature-academic-search](https://github.com/wp-a/nature-academic-search) | 文档列Crossref/PubMed/arxiv/OA/EuropePMC，S2显式补充 | 文档定义1/2hop与truncation；代码未详审 | 与yuan1z不同实现，不能互相借能力 | 候选，可后续做运行验证 |
| [lingzhi227 literature-search/review/deep-research](https://github.com/lingzhi227/agent-research-skills) | S2/arXiv/OA/Crossref脚本，多视角对话+6阶段研究 | 入口无完整双向分页定义；未审脚本 | 35–80候选、8–15精读；私人paper_finder路径；固定数量不是穷尽 | 查询扩展/精读流程可学，移植需去环境绑定 |

## 6. 单库、下载、Zotero、雷达：同样纳入，但职责不同

### 6.1 单库与浏览器操作

- **cookjohn 22 项**：Google Scholar 6项、PubMed 6项、CNKI 10项，逐项全文读完。GS有 `gs-cited-by`，但用 DOM data-cid 重建 cites URL，需核验是否真实 cluster ID；CNKI detail仅栏目计数；PubMed ESearch/ESummary/EFetch不是引用图。支持翻页/导出/下载触发的积木不等于自带完整循环。原始入口和每项链接见引文审计附录。
- **JackKuo666 S2**：真脚本但引用/参考仅单例对象数组前N，缺专用分页/contexts；**Jack PubMed / FFFold / masa PubMed**分别是单次搜索脚本、极简摘要检索、API操作指南，未实现完整图。
- **dsebastien arxiv-search/analyze/monitor**：搜索固定start0；monitor Top N与seen做差可能漏增量。`arxiv2md`默认剥掉references/citations，做谱系须换保留锚点/参考表的原文路径。
- **Ray0907 arxiv-research**：arXiv搜索+S2施引/相关推荐+Jina读取；不是arXiv自身给图。
- **atsyplenkov scholar-labs-search**：作者明确只查首屏/Top3快答、禁止分页，不是系统综述。
- **ykdojo paper-search**：显示related_works[:5]而不是references/citations；**ZJunCher research-papers**：说明里的若干下载/深搜命令实际parser没有；**oksure openalex**：CLI的引用输出/单页与同仓MCP能力要分开；**lab-dados openalex**：新的API/content/官方CLI指南值得看。

### 6.2 下载与原文读取

| skill | 实际取得路径 | 已核对边界 |
|---|---|---|
| [jxtse paper-download](https://github.com/jxtse/auto-paper-harvester) | DOI/WoS savedrecs→出版社/OA/Unpaywall，选用机构浏览器，断点与失败清单 | 不搜WoS、不抓引文；通用客户端顺序实际OA→Crossref→Unpaywall，不同出版商路径不同 |
| [alwayswdc sci-papers-downloder](https://github.com/alwayswdc/sci-papers-downloder) | Scopus查询分页→DOI→Unpaywall/下载 | citation count非邻居；max仍受3类cap；SciHub fallback默认auto，不能当默认OA-only方案 |
| [Lucas literature-downloader](https://github.com/Lucaswangzcx/literature-downloader-skill) | agent先填候选表；脚本下载提供的URL/DOI | 没有自带完整多源搜索；PDF后缀/MIME和长HTML判断不足以证明论文身份/全文 |
| [czunique literature-zotero-download](https://github.com/czunique/literature-zotero-download-skill) | 计划/状态/验证工具+外部浏览器/API/Zotero生态 | 长处是可见机构流程和交付记录，不是统一引文采集器 |
| [li5435945 cnki-search](https://github.com/li5435945-ship-it/cnki-search-skill) | 中文三库Selenium当前页+OA/Crossref单次API及下载器 | skill真实存在；中文引用边/自动分页未实现，异常空集与失败易混 |
| [yuan1z nature-downloader](https://github.com/yuan1z0825/nature-skills/tree/HEAD/skills/nature-downloader) | 文档：出版社API→OA→机构浏览器；中文强制CNKI；manifest/格式校验 | SKILL已读，脚本未详审；SI确认等是该作者流程要求，不是本轮研究需要用户批准 |
| [Agents365 paper-fetch](https://github.com/Agents365-ai/365-skills/tree/HEAD/plugins/paper-fetch) | OA解析/全文拉取/解析的独立工作流 | 已归档入口；不能把其文档能力算成scholar-deep-research本地已完整实现 |
| [karpathy read-arxiv-paper](https://github.com/karpathy/nanochat) | 给定ID→e-print源码→递归读TeX→项目关联笔记 | 单篇阅读，不发现引文全集 |
| marciob fetch_and_parse / X1AOX1A read-paper / alphaxiv | 原文取得与读取、来源梯度、缓存/笔记 | 分别是文档工作流或外部依赖，不能因“读过”推断所有引文已解析 |

### 6.3 Zotero 与持续雷达

Zotero类已纳入：**WenyuChiou/zotero-skills、urschrei/zotero_search_skill、kerim/zotero-mcp-skill、fingertap/zotero-skill、guoxh/zotero-interface-skill、X1AOX1A/zotero-connector、Shalice/zotero-citations、YANZHANLIN系列、wentorai Zotero指南**。本地API、Web API、Connector和MCP是不同接口，不能混为同一个工具。Wenyu以本地读、Web API写为主；kerim多策略语义搜索针对已有个人库；urschrei文档可联动S2，但不因此证明引文全集分页已实现；fingertap偏PDF优先入库。

雷达类包括 **huangkiki daily-papers 5件套、Hugging Face mlclaw huggingface-papers、YuyaoGe hf-paper-filter、dsebastien arxiv-monitor、Shalice literature-radar、yuan1z nature-literature-pipeline、wentorai semantic-paper-radar/rss/citation-alert/zotero-arxiv-daily**。有意Top N推荐、按时间窗取样，不用于历史召回完整性。Shalice特别值得借鉴版本、更正/撤稿、living review matrix和个人库去重；增量采集应追到时间水位并保留重叠窗口，不能仅差分首屏。

## 7. 其他综述 skills 与镜像，没有从清单中悄悄消失

以下是补充候选的职责判断；逐项出处和阅读层级见清单与分项审计。

- **AngelChen-HC systematic-review-coordinator**：临床PICO/双人筛选/PRISMA/RoB/GRADE和工具编排，PubMed/EuropePMC/ClinicalTrials/OA；并非CS通用现成引文采集器。
- **Imbad deep-research**：13-agent/多模式综述与证据契约，采集依赖外置角色；**rhowardstone literature-search**：Craig宿主流水线操作文档，声称多源/双向但本轮只审SKILL；不能将作者速度/规模宣传当实测。
- **SkillMedev literature-review/systematic-review**：叙述/系统综述方法，未给现成数据库客户端；其skills仓库同版应归为一个来源家族。
- **marciob research-papers、Zachariah lit-review**：原生API/下载/引用核对等工作流和脚本接口；除入口外尚未逐脚本审计。Zachariah明确安装必须带Python脚本，不能只复制SKILL。
- **stephenlzc literature-reviewer**：浏览器每库前50、固定中英文数量、DOI格式检查；并未完成严谨书目/全文证据核查。
- **taoyunudt、YANZHANLIN**：综述流程/个人库和子skill导航；列出数据库名字不意味着有联网采集实现。
- **PaperCash**：检索、综述、书目及写作大包；本轮已读主SKILL，8来源声明未逐适配器审计；两个编辑器SKILL仅指向同一主入口，不计三种实现。
- **K-Dense BGPT**：远程有界证据搜索，`min_citations`实际指参考文献数量，不是被引量；**Paperzilla**：账号项目推荐feed、有limit/offset，不是全网引文图。
- **TobiasBlask open-paper-machine、brycewang AER/Auto-Empirical、Fraelis discover、edwinhu research、meleantonio lit-review-assistant**：经济学/经验研究或论文生产中的检索与定位部分；清单保留，未逐一验证所有外部工具。
- **beita scienceclaw、collaborative-deep-research agent-papers-cli、companion feynman、borghei litreview、findalexli search-papers、mjkmain paper-collector/topic-literature、mkjcoder paper-search、mkurman zorai、Shaishav fetch-paper/literature-review**：继续保留为具名候选，不把索引命中视为代码验证完成。
- **davila7、antigravity-awesome-skills、x-cmd、ECC、scientific-writer、skillsbench等**：存在同名/镜像/旧版本文献技能；必须按源仓库和内容版本对照。旧K-Dense `openalex-database/pubmed-database/biorxiv-database`不能当当前独立技能入口；当前知识有合并到paper-lookup的情况。
- **NanoResearch autoresearch / ARIS / ai-scientist类**：主要是研究项目/实验循环，文献检索是其中一段；不能因名字autoresearch就推断有全引文图。原文献工具与实验自动化应该分层。

wentorai单独详读了指定目录的61个具体收集/发现/全文/元数据技能及4导航，外围20项保留索引。它主要是API/工具指南和内嵌示例，不是61个独立成熟爬虫。完整目录和实际请求的核对见本地技能审计。特别注意：两个semantic-scholar命名指南实际用OpenAlex/Crossref；citation-chaining/network示例存在ID字段、第二跳DOI拼接和首屏截断问题。

失效或仅依赖线索也保留：Agents365旧独立asta-skill/paper-fetch链接、若干registry旧路径、旧citation-chaining入口，以及被其他skill提到但尚未取得原始实现的 `paper-downloader-portable`、`literature-set-review`、`ref-downloader`、`sci-hub-search-skill`、`citation-skill`。它们不计为已验证实现。

## 8. 围绕一篇论文，真正该怎么“尽量穷尽”

假设种子A有45条参考文献，S2显示120篇施引，OpenAlex显示137篇：不能直接说应有257篇施引，也不能取两个列表前25就停止。应分别取到各自分页终点，跨库消歧后取并集；保留来源差集用于找漏，不把计数差异解释成一个库错误。

### 第一步：身份与范围

将DOI、arXiv版本、S2 paperId、OpenAlex W-ID、DBLP记录统一到论文家族，保留正式版/预印本具体版本。标题相似只能提出合并建议，不能直接硬合。声明截止日期、学科/语言、纳入类型；引文取回与相关性筛选分开。

### 第二步：直接邻居全集和参考表对账

- 对A每个来源分别取 backward 与 forward，跟完cursor/offset，记录接口、reported count、received count、去重数、最终cursor、错误与cap。
- A全文bibliography逐条对账：索引没有收进去的无DOI参考文献、书、学位论文、软件/数据也保留为未解析记录；用Crossref/DBLP/标题+作者+年份修补。
- 保存**所有**取回记录。Top K只控制显示和精读顺序，不能覆盖原始全集。
- “没有结果”“没有该方向能力”“被限流”“身份未解析”“达到预算”必须是不同状态。

### 第三步：真正的研究分支

完整直接邻居建立后，按预先说明的相关性规则决定哪些节点继续扩张，逐轮记录新增/排除/待核实。将参考文献前驱、方法直接扩展、数据/评测复用、应用迁移、负结果/批评、替代方法分开。无限沿每一条引用扩张会接近整个学术图，并不等于对研究问题有意义的完整。

同时用方法别名、旧名称、问题描述、关键数据集、作者/实验室、会议全集、旧综述、对立思路补检索。未引用A的平行工作尤其需要这一层；仅滚引文图一定会漏。

### 第四步：逐边的原文证据

先拿S2可用contexts作定位，再读B全文真正的引文锚点与前后段，保存页/节/段/式或TeX citation key。PDF→TEI/LaTeX/PMC XML都要保留参考表到文内xref的对应关系；纯文本去格式或arxiv2md去引用会损失关键关系。

规范图只用一个底层引文方向：`B --CITES--> A`。`references`/`citations`是查询方向，不应重复画成两条不同事实边。在其上另建有证据的 `USES_METHOD`、`EXTENDS`、`USES_DATASET`、`BASELINE`、`APPLIES_TO`、`CRITIQUES`、`SUPPORTS`；相似性、共被引、书目耦合各是独立边型。不能由“B引用了A”直接升级成“B改进了A”。

### 第五步：输出研究转折与覆盖账本

谱系每条关键转折写清：

> 前作处理什么问题、依赖什么假设 → 留下什么具体局限 → 后作改动哪个机制 → 得到什么结果 → 新增什么代价/适用条件 → 还有什么未解决。

交付至少应有：完整nodes/edges、筛选记录、原文证据表、方法族/时间线/分支图、查询与分页日志、来源差集、未解析参考、缺失全文、失败/截断队列和截止日期。某数据库取完只证明其索引范围内的接口枚举完成；多个渠道连续低新增支持“本范围趋于饱和”，**不证明世界上没有遗漏**。

## 9. 自建 skill 的建议边界

以 Zotero 为文献资产库，以可落盘的引用采集器为数据层，以 skill 为操作和推理层。避免把搜索、下载、谱系推理全部塞进一个无法审计的提示词。

第一版优先补齐五件具体工作：

1. S2 + OpenAlex 双向分页、OpenCitations补边；跨库身份与版本映射。
2. 收集全集和精读Top K分别保存；每源每方向明确完成/失败/截断。
3. 原文下载与身份验证，保留TEI/TeX/XML引用锚点；只对关键关系要求全文证据。
4. “领域图 + 问题/机制谱系”双视图，参考/施引/语义补检索分开记账。
5. Zotero导入、附件版本、证据笔记、增量水位与更正/撤稿维护。

不要先把所有已找到skill装满。应先用可观察的数据接口覆盖这五件事，再吸收审计和写作规则。现有 `literature-lineage` 的来源路由、规范引文方向、全文参考表对账及“全集/shortlist分离”等仍可按本报告进一步细化；本轮交付的是调研与设计依据。
