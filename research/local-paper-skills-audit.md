# ARIS、wentorai 与 Google DeepMind 论文收集 skills：实现和数据源审计

审计日期：2026-10-11。仅做静态阅读，不安装、不执行 scholarly API、不验证 API 成功率。论文索引规模、费用、速率等易变宣传数字不当作已核实能力。

## 阅读与证据范围

ARIS 本地 remote：`https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep.git`；HEAD：`6c1a09558c677b45a24eff4432303afa33c85d4c`。已阅读要求的九份 SKILL.md，以及 `tools/semantic_scholar_fetch.py`、`openalex_fetch.py`、`arxiv_fetch.py`、`deepxiv_fetch.py` 全文。`research-lit`、`citation-audit` 超长，分段补读；`verify_papers.py` 只读头部接口/常量，未将其整个实现作为验证依据。未读 skills-codex 等副本。

wentorai 基于缓存 `sources.json` 和 `wentorai__research-plugins__tree.json`，固定版本 `bf44b3cd617fa94c8a1b254c5d1987142ca3d631`。四个指定子目录加 citation-network-builder 共 85 份 SKILL.md：4 份目录导航，81 个独立项。61个直接收集/方法项及4份导航已全部全文读完；20个附属项只保留索引/局部核对。下方完整目录区分“全文读”和“仅索引/局部提取”。不能把已下载到缓存等同于已阅读全文。tree 对这些指定目录只找到 SKILL.md，没有配套 scripts/tests/client 文件；内嵌代码是指南示例，不是已经安装并验证过的工具。

## ARIS 九项逐项比较

| skill | 真正来源 / 搜索原理 | 已存在实现 | 前后引文 / 全文边界 | 限额与缺口 |
|---|---|---|---|---|
| [semantic-scholar](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/semantic-scholar/SKILL.md) | S2 Graph API关键词相关性检索、bulk排序、ID查单篇；默认CS/Engineering和JournalArticle/Conference过滤 | [semantic_scholar_fetch.py](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/tools/semantic_scholar_fetch.py) | 只返回 citationCount/referenceCount、摘要、TLDR、OA PDF URL；不抓全文，不实现引用/被引列表或语境 | 默认10；search暴露offset、bulk暴露token，但每次仅请求一页，无循环耗尽；注释100/1000是每页定位，代码不截断用户max。没有recommendations命令 |
| [arxiv](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/arxiv/SKILL.md) | arXiv Atom API字段查询或id_list；PDF来自arxiv.org/pdf | [arxiv_fetch.py](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/tools/arxiv_fetch.py) | 能下载PDF，但不解析正文或引用；summary贡献明确来自摘要 | 默认10；--start存在，无自动多页耗尽；下载只检查>10KB，未验证PDF签名；剥除版本后实际获取最新版，需额外保留版本溯源 |
| [openalex](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/openalex/SKILL.md) | api.openalex.org/works关键词+年份/类型/OA/引用数过滤，或work单篇 | [openalex_fetch.py](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/tools/openalex_fetch.py) | 有计数、OA链接、倒排摘要重建；解析丢弃referenced_works、机构和基金详情；无cites查询命令、无PDF下载 | 默认10，per_page=min(max,200)，只一次GET，无page/cursor循环；SKILL“封装pagination/throttling”与源码不一致。默认命令不加--json，实际为展示文本，不能笼统说固定输出JSON |
| [deepxiv](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/deepxiv/SKILL.md) | 外部deepxiv-sdk CLI；search支持bm25/vector/hybrid（默认hybrid）；brief→head→section按需深入 | [deepxiv_fetch.py](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/tools/deepxiv_fetch.py)只是subprocess薄包装 | section内容由外部服务提供；sc只查S2 metadata；无前后引文遍历、无引用语境抽取 | 默认10，转发--limit，无offset/cursor。底层索引/更新/覆盖依赖DeepXiv，此adapter不能证明；已解析但不工作的adapter不会自动降级 |
| [alphaxiv](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/alphaxiv/SKILL.md) | 单篇overview/{id}.md→abs/{id}.md→arxiv.org/src/{id} | 纯agent工作流+WebFetch/下载指令，无专属客户端 | overview是机器摘要，abs是正文Markdown，src是LaTeX；明确不用于广域检索。引用列表可存在原文中，但无自动解析/扩展 | 单篇按需升级；默认去掉v版本；没有批量召回/被引列表 |
| [research-lit](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/research-lit/SKILL.md) | 默认Zotero MCP→Obsidian MCP→本地PDF→WebSearch/arXiv；S2/DeepXiv/Exa/Gemini/OpenAlex均显式opt-in | 编排指南调用上述helpers，verify_papers存在性验证，research_wiki落盘 | 默认本地最多20份、每份只读前3页；默认不下载外部PDF。wiki add_edge可记录extends/contradicts等，但由agent手工推理给出“quote or reasoning”，非引用图爬取 | “all”并不含5个opt-in源；每源示例max10，默认最近2年；可选下载最多5份；wiki收录top8–12。保留UNVERIFIED很有用，但存在性验证不等于正文/结论验证 |
| [comm-lit-review](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/comm-lit-review/SKILL.md) | 通信域知识库优先，再IEEE→ScienceDirect→ACM→web；venue软排序 | 纯指南，没有IEEE/Elsevier/ACM专属API客户端 | 读论文事实/限制与来源；无双向雪球/引文语境实现 | 最多20本地PDF；“搜索IEEE”是域名/出版平台选择策略，不等于拥有Xplore API或订阅全文；不足才扩源，召回可受tier偏好影响 |
| [citation-audit](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/citation-audit/SKILL.md) | 从用户稿件tex/bib抽cite上下句，再fresh reviewer真实查web/DBLP/arXiv/ACL/OpenReview等 | 主要是agent审计协议、JSON ledger/trace契约，不是文献收集client | 检查存在/元数据/上下文是否支持本稿声明；不是从锚点论文拉所有citing papers后抽它们的citation context | 默认只审稿件实际cited_keys；未引用bib为opt-in set diff。没有强制每条context verdict附原文页码/证据段，不能当精确自动语境解析 |
| [prior-art-search](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep/blob/6c1a09558c677b45a24eff4432303afa33c85d4c/skills/prior-art-search/SKILL.md) | Google Patents WebSearch、Espacenet WebFetch、Google Scholar WebSearch及arXiv/S2 | 专利指南，无专属脚本 | 学术部分只是补充non-patent prior art；无引用图扩展 | 最多20专利、15论文、回溯10年；本轮论文收集主比较应排除，放附属场景 |

### ARIS 结论

ARIS已有可用的**关键词检索/单篇查询/分层阅读**组件，但不能将数据库本身支持 citation graph 误报成这份 skill/helper 已实现双向引用遍历。最需要补的是S2 `/paper/{id}/citations` 和 `/references`、OpenAlex referenced_works/cites过滤及自动分页、跨源ID去重、每条边原文语境和可恢复frontier。OpenAlex helper丢弃机构/基金/引文ID，尤其说明“源有字段”和“客户端输出字段”必须分开比较。

## wentorai：关键收集项详细审计

以下源码均为SKILL.md内嵌示例，不是独立可执行客户端；完整固定版本链接见附录。

| 项 | 实际来源/原理 | 引文/全文能力 | 截断和实现缺口 |
|---|---|---|---|
| semantic-scholar-api | **实际是OpenAlex+Crossref**，正文标题OpenAlex & CrossRef API Guide | OpenAlex works/cites示例，Crossref DOI元数据 | 完全没有api.semanticscholar.org端点；名称不能作为S2覆盖证据；示例每页20，未遍历 |
| semantic-scholar-recs-guide | **实际仍是OpenAlex concepts+cites+Crossref query** | backward独立示例取referenced_works | 非S2 Recommendations API；backward只前20；reading-list函数虽然文案列了backward，实际仅concept+cites，每页20，最终max50 |
| citation-chaining-guide | OpenAlex向后referenced_works、向前filter=cites | 支持每轮人工选种，文字停机为边际收益降低 | 向前函数默认limit200，page循环但被总limit截断。共引示例取OpenAlex结果的paperId，字段不匹配；也没输出引文段落 |
| citation-network-guide | OpenAlex+NetworkX+pyvis | 向前网络、共引/中心性；无正文语境 | get_citations默认100、BFS强制20；下一轮队列传OpenAlex URL而函数拼works/doi:{doi}，第二跳ID错配；不是可直接运行的完整爬虫 |
| citation-network-builder | 已收集的DataFrame reference DOI列表→NetworkX | direct/cocitation/coupling、Louvain、导出工具建议 | 无实际API采集函数；清理丢弃无references记录，也未落实注释中的title相似去重；图构建不是文献下载/召回 |
| deep-literature-search | 数据库无关布尔检索/多库/灰文献/人工筛选/PRISMA | 文字要求citation chaining/fulltext筛选 | “exhaustive”只是框架目标，无自动客户端、游标耗尽或完成证明；文中去重比例等没有提供实验依据，不采信为性能 |
| openalex-api | OpenAlex关键词/作者/机构/concepts | filter=cites示例 | 文中给page/per_page，最大200；无完整cursor循环；无正文 |
| opencitations-api | DOI→citations/references；OCI边 | 直接双向DOI图 | 不提供引文语境/全文；老index/v1/metadata路由与认证描述需按当前官方验证后使用 |
| europe-pmc-api | Europe PMC search/cursorMark；MED/PMC/PPR等 | 独立citations/references分页端点；fullTextUrlList仅链接 | 示例不循环；可作为生物医药补充源，不能和PubMed全量当独立不重叠数据；正文需另fullTextXML |
| pubmed-api | NCBI ESearch→EFetch/ESummary；MeSH/布尔 | PubMed记录/摘要 | db=pubmed的EFetch不是论文全文；文案“Full Records”不可读成Full Text；retstart/usehistory说明存在，但无批量流水线实现 |
| lens-scholarly-api | Lens scholarly POST+token、论文/专利交叉统计 | scholarly_citations_count等计数 | 未实现双向边列表；示例size20/25/50且无分页循环，token环境变量示例前后不一致 |
| arxiv-api / arxiv-cli-tools | arXiv Atom或第三方arxiv CLI | metadata+PDF下载 | 前者写3rps又写3s间隔，矛盾；CLI文档写1req/3s。无引文索引 |
| findpapers-guide | 外部findpapers多库(arXiv/bioRxiv/medRxiv/IEEE/PubMed/Scopus) | 搜索去重导出建议，非引用链 | 例limit_per_database200或500；包未安装/实际API未读，不能把示例当本库实现或验证结果 |
| arxiv-paper-processor | arXiv PDF/LaTeX+GROBID processFulltextDocument | 指导解析references/cite keys和section | 是全文结构化最佳路线之一，但“完整pipeline”仍只有片段，未提供成品脚本/回归测试或跨文献实体链接 |
| arxiv-latex-source | arXiv e-print、Atom；tar/gzip | LaTeX section/equation/bib/bbl解析示例 | 对bib仅regex；未递归合并input；bib中未被正文引用的条目可能被误当真实reference。没有forward citations |
| unpaywall-api | DOI→best_oa_location/oa_locations | **找全文地址**；返回pdf URL、license、version | 不下载不解析，不是主题检索；批量实际每DOI一请求 |
| core-api-guide | CORE v3带key，关键词→fullText/全文链接 | 明确全文聚合和fullText字段 | offset/limit(max100)只有示例参数；无自动耗尽；全文可用率不能由元数据命中数推导 |
| hal-archive-api / doaj-api | HAL Solr、DOAJ article元数据 | files_s/link给开放全文URL | 并非正文解析；HAL示例单页20/50/100；DOAJ page/pageSize说明，例不自动循环 |
| bioc-pmc-api | NCBI PMC OA BioC JSON/XML | 段落text/section_type/offset | 可作语境定位基础，但未自动连接ref target或分类citation intent |
| pmc-oai-api | PMC OAI-PMH resumptionToken | metadataPrefix=pmc可全文JATS、pmc_fm/oai_dc是元数据 | 示例真实有token循环，但默认metadataPrefix=oai_dc，只采metadata；无引文语境算法 |
| pmc-ftp-bulk-download | PMC旧FTP/HTTPS OA文件清单 | 下载XML/PDF包 | 示例含未定义file_path和省略lookup，默认max1000；指向2026-08迁移前路径，需更新为现行Cloud服务 |
| open-access-mining-guide | PMC EFetch→JATS section→SciSpaCy；介绍CORE/EuropePMC/arXiv/Unpaywall | sections/reference/NER指南 | parse_jats_xml调用extract_references未定义；输出层提provenance，但无完整引用语境对齐实现 |
| crossref-api / doi-content-negotiation | Crossref元数据、doi.org content negotiation | 元数据reference/DOI/BibTeX/RIS | DOI验证和格式输出；不等于正文/引文语境，计数不等于citing列表 |

### 官方文档交叉校准（2026-10-11查阅）

- [arXiv API Terms of Use](https://info.arxiv.org/help/api/tou.html)：legacy APIs每3秒至多1请求、单连接；与wentorai arxiv-api正文“3 requests per second”不一致。
- [PMC OAI文档](https://pmc.ncbi.nlm.nih.gov/tools/oai/)：3rps、不能并发；metadataPrefix=pmc为全文，pmc_fm为元数据；ListRecords固定最多10记录，继续用resumptionToken。这可以准确区分“下载了XML元数据”和“下载了正文XML”。
- PMC官方当前页面将Cloud/OAI/E-utilities/BioC列为自动获取服务；FTP指南自身也写了2026-08将迁移，因此旧FTP示例不能直接视为当前可用下载路线。
- OpenAlex速率/认证旧文档重定向未成功读取；本笔记不把各skill中“无需key、每日配额、polite pool”等旧数字当已验证现状。实际实施前应重新读当前官方认证页。

## 选型结论

1. **ARIS的优势是有四个真实helper**，可直接参考检索参数、错误返回和元数据标准化；不足是双向图分页未实现。
2. **wentorai的优势是来源目录丰富**，覆盖学科数据库、区域仓储、开放全文和方法指南；85项不是85个独立数据源，更不是85个已经验证的采集器。两个带semantic-scholar名字的条目实际上仍用OpenAlex/Crossref，应严格去重。
3. **最匹配用户诉求的组合**是：S2/OpenAlex/OpenCitations（引文边）+关键词/语义搜索（缺口召回）+Unpaywall/CORE/PMC/arXiv source（全文获取）+GROBID/JATS/LaTeX正文引用标记（引用语境）+图谱合成和覆盖审计。所有来源都记录“元数据命中/已取得全文/已解析正文/已定位引用语境”四种不同状态。
4. 本组没有现成skill同时可靠完成“多源双向分页耗尽、全部后续引用论文全文下载、引用语境分类、证据支持的研究脉络、可审计饱和停止”。应复用来源接口，重新定义这一完整流程；不能以提示词“穷尽”替代覆盖证据。

## wentorai 完整指定目录与阅读状态

“全文读”指本轮模型见到完整正文；“仅索引/局部提取”指只核对索引、frontmatter或端点，未作完整实现评价。对后者表述仅代表技能自述来源，不能当已核实能力。所有项在指定目录均只有SKILL.md（含部分内嵌示例），没有同目录独立采集脚本。

| Skill（固定版本源码） | 范畴与取舍 | 自述来源/实际来源 | 本轮阅读 |
|---|---|---|---|
| [discovery-skills](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/SKILL.md) | 目录导航，不计独立能力 |  | 全文读（导航） |
| [citation-alert-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/citation-alert-guide/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [conference-proceedings-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/conference-proceedings-guide/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [literature-mapping-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/literature-mapping-guide/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [paper-recommendation-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/paper-recommendation-guide/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [papers-we-love-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/papers-we-love-guide/SKILL.md) | 发现/监测/推荐 | https://github.com/papers-we-love/papers-we-love | 全文读 |
| [rss-paper-feeds](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/rss-paper-feeds/SKILL.md) | 发现/监测/推荐 | wentor | 全文读 |
| [semantic-paper-radar](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/semantic-paper-radar/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [semantic-scholar-recs-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/semantic-scholar-recs-guide/SKILL.md) | 发现/监测/推荐 | 实际OpenAlex+Crossref，非S2 | 全文读 |
| [zotero-arxiv-daily-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/zotero-arxiv-daily-guide/SKILL.md) | 发现/监测/推荐 | wentor-research-plugins | 全文读 |
| [fulltext-skills](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/SKILL.md) | 目录导航，不计独立能力 |  | 全文读（导航） |
| [arxiv-latex-source](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/arxiv-latex-source/SKILL.md) | 全文获取/开放地址/仓储 | https://info.arxiv.org/help/bulk_data_s3.html | 全文读 |
| [bioc-pmc-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/bioc-pmc-api/SKILL.md) | 全文获取/开放地址/仓储 | https://www.ncbi.nlm.nih.gov/research/bionlp/APIs/BioC-PMC/ | 全文读 |
| [core-api-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/core-api-guide/SKILL.md) | 全文获取/开放地址/仓储 | https://core.ac.uk/documentation/api | 全文读 |
| [dataverse-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/dataverse-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://dataverse.org/ | 仅索引/局部提取 |
| [doaj-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/doaj-api/SKILL.md) | 全文获取/开放地址/仓储 | https://doaj.org/api/docs | 全文读 |
| [hal-archive-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/hal-archive-api/SKILL.md) | 全文获取/开放地址/仓储 | https://api.archives-ouvertes.fr/ | 全文读 |
| [institutional-repository-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/institutional-repository-guide/SKILL.md) | 全文获取/开放地址/仓储 | wentor-research-plugins | 全文读 |
| [interlibrary-loan-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/interlibrary-loan-guide/SKILL.md) | 全文获取/开放地址/仓储 | wentor-research-plugins | 全文读 |
| [open-access-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/open-access-guide/SKILL.md) | 全文获取/开放地址/仓储 | wentor | 全文读 |
| [open-access-mining-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/open-access-mining-guide/SKILL.md) | 全文获取/开放地址/仓储 | wentor-research-plugins | 全文读 |
| [osf-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/osf-api/SKILL.md) | 全文获取/开放地址/仓储 | https://osf.io/ | 全文读 |
| [pmc-ftp-bulk-download](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/pmc-ftp-bulk-download/SKILL.md) | 全文获取/开放地址/仓储 | https://www.ncbi.nlm.nih.gov/pmc/tools/ftp/ | 全文读 |
| [pmc-oai-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/pmc-oai-api/SKILL.md) | 全文获取/开放地址/仓储 | https://pmc.ncbi.nlm.nih.gov/tools/oai/ | 全文读 |
| [preprint-servers-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/preprint-servers-guide/SKILL.md) | 全文获取/开放地址/仓储 | wentor-research-plugins | 全文读 |
| [unpaywall-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/unpaywall-api/SKILL.md) | 全文获取/开放地址/仓储 | https://unpaywall.org/products/api | 全文读 |
| [zotero-ai-butler-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/zotero-ai-butler-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/steven-jianhao-li/zotero-AI-Butler | 仅索引/局部提取 |
| [metadata-skills](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/SKILL.md) | 目录导航，不计独立能力 |  | 全文读（导航） |
| [academic-paper-summarizer](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/academic-paper-summarizer/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/lifan0127/ai-research-assistant | 仅索引/局部提取 |
| [altmetrics-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/altmetrics-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | wentor-research-plugins | 仅索引/局部提取 |
| [bibliometrix-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/bibliometrix-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/massimoaria/bibliometrix | 仅索引/局部提取 |
| [citation-network-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/citation-network-guide/SKILL.md) | 元数据/引文网络 | N/A | 全文读 |
| [crossref-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/crossref-api/SKILL.md) | 元数据/引文网络 | https://api.crossref.org | 全文读 |
| [crossref-event-data-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/crossref-event-data-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://www.eventdata.crossref.org/ | 仅索引/局部提取 |
| [datacite-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/datacite-api/SKILL.md) | 元数据/引文网络 | https://support.datacite.org/docs/api | 全文读 |
| [doi-content-negotiation](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/doi-content-negotiation/SKILL.md) | 元数据/引文网络 | https://citation.crosscite.org/ | 全文读 |
| [doi-resolution-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/doi-resolution-guide/SKILL.md) | 元数据/引文网络 | wentor-research-plugins | 全文读 |
| [h-index-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/h-index-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | wentor-research-plugins | 仅索引/局部提取 |
| [journal-metrics-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/journal-metrics-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | wentor-research-plugins | 仅索引/局部提取 |
| [opencitations-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/opencitations-api/SKILL.md) | 元数据/引文网络 | https://opencitations.net/index/api/v1 | 全文读 |
| [orcid-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/orcid-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://info.orcid.org/documentation/api-tutorial/ | 仅索引/局部提取 |
| [orcid-integration-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/orcid-integration-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | wentor-research-plugins | 仅索引/局部提取 |
| [orkg-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/orkg-api/SKILL.md) | 元数据/引文网络 | https://orkg.org/ | 全文读 |
| [plumx-metrics-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/plumx-metrics-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://plumanalytics.com/ | 仅索引/局部提取 |
| [ror-organization-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/ror-organization-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://ror.org/ | 仅索引/局部提取 |
| [sophosia-reference-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/sophosia-reference-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/sophosia/sophosia | 仅索引/局部提取 |
| [viaf-authority-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/viaf-authority-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://viaf.org/ | 仅索引/局部提取 |
| [wikidata-api-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/wikidata-api-guide/SKILL.md) | 元数据/引文网络 | https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service | 全文读 |
| [zoplicate-dedup-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/zoplicate-dedup-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/ChenglongMa/zoplicate | 仅索引/局部提取 |
| [zotero-actions-tags-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/zotero-actions-tags-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/windingwind/zotero-actions-tags | 仅索引/局部提取 |
| [zotmoov-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/zotmoov-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/wileyyugioh/zotmoov | 仅索引/局部提取 |
| [zutilo-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/zutilo-guide/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://github.com/wshanks/Zutilo | 仅索引/局部提取 |
| [search-skills](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/SKILL.md) | 目录导航，不计独立能力 |  | 全文读（导航） |
| [arxiv-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/arxiv-api/SKILL.md) | 直接论文搜索/搜索方法 | https://info.arxiv.org/help/api/ | 全文读 |
| [arxiv-batch-reporting](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/arxiv-batch-reporting/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [arxiv-cli-tools](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/arxiv-cli-tools/SKILL.md) | 直接论文搜索/搜索方法 | https://pypi.org/project/arxiv-cli-tools/ | 全文读 |
| [arxiv-paper-processor](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/arxiv-paper-processor/SKILL.md) | 直接论文搜索/搜索方法 | https://github.com/tatsu-lab/gpt_paper_assistant | 全文读 |
| [baidu-scholar-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/baidu-scholar-guide/SKILL.md) | 直接论文搜索/搜索方法 | https://xueshu.baidu.com | 全文读 |
| [base-academic-search](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/base-academic-search/SKILL.md) | 直接论文搜索/搜索方法 | https://www.base-search.net/ | 全文读 |
| [biorxiv-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/biorxiv-api/SKILL.md) | 直接论文搜索/搜索方法 | https://api.biorxiv.org/ | 全文读 |
| [boolean-search-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/boolean-search-guide/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [chatpaper-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/chatpaper-guide/SKILL.md) | 直接论文搜索/搜索方法 | https://github.com/kaixindelele/ChatPaper | 全文读 |
| [citation-chaining-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/citation-chaining-guide/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [citeseerx-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/citeseerx-api/SKILL.md) | 直接论文搜索/搜索方法 | https://citeseerx.ist.psu.edu/ | 全文读 |
| [database-comparison-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/database-comparison-guide/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [deep-literature-search](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/deep-literature-search/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [eric-education-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/eric-education-api/SKILL.md) | 直接论文搜索/搜索方法 | https://eric.ed.gov/ | 全文读 |
| [europe-pmc-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/europe-pmc-api/SKILL.md) | 直接论文搜索/搜索方法 | https://europepmc.org/RestfulWebService | 全文读 |
| [findpapers-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/findpapers-guide/SKILL.md) | 直接论文搜索/搜索方法 | https://github.com/jonatasgrosman/findpapers | 全文读 |
| [google-scholar-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/google-scholar-guide/SKILL.md) | 直接论文搜索/搜索方法 | wentor | 全文读 |
| [ieee-xplore-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/ieee-xplore-api/SKILL.md) | 直接论文搜索/搜索方法 | https://developer.ieee.org/ | 全文读 |
| [lens-scholarly-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/lens-scholarly-api/SKILL.md) | 直接论文搜索/搜索方法 | https://www.lens.org/ | 全文读 |
| [mesh-terms-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/mesh-terms-guide/SKILL.md) | 直接论文搜索/搜索方法 | wentor-research-plugins | 全文读 |
| [open-library-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/open-library-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://openlibrary.org/ | 仅索引/局部提取 |
| [open-semantic-search-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/open-semantic-search-guide/SKILL.md) | 直接论文搜索/搜索方法 | https://github.com/opensemanticsearch/open-semantic-search | 全文读 |
| [openaire-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/openaire-api/SKILL.md) | 直接论文搜索/搜索方法 | https://develop.openaire.eu/ | 全文读 |
| [openalex-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/openalex-api/SKILL.md) | 直接论文搜索/搜索方法 | https://docs.openalex.org/ | 全文读 |
| [plos-open-access-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/plos-open-access-api/SKILL.md) | 直接论文搜索/搜索方法 | https://api.plos.org/ | 全文读 |
| [pubmed-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/pubmed-api/SKILL.md) | 直接论文搜索/搜索方法 | https://www.ncbi.nlm.nih.gov/books/NBK25501/ | 全文读 |
| [scielo-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/scielo-api/SKILL.md) | 直接论文搜索/搜索方法 | https://wiki.scielo.org/ | 全文读 |
| [semantic-scholar-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/semantic-scholar-api/SKILL.md) | 直接论文搜索/搜索方法 | 实际OpenAlex+Crossref，非S2 | 全文读 |
| [share-research-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/share-research-api/SKILL.md) | 直接论文搜索/搜索方法 | https://share.osf.io/ | 全文读 |
| [systematic-search-strategy](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/systematic-search-strategy/SKILL.md) | 直接论文搜索/搜索方法 | wentor | 全文读 |
| [worldcat-search-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/worldcat-search-api/SKILL.md) | 附属/排除：指标、身份、文件管理、摘要、数据集或图书 | https://developer.api.oclc.org/ | 仅索引/局部提取 |
| [citation-network-builder](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/tools/knowledge-graph/citation-network-builder/SKILL.md) | 元数据/引文网络 | wentor-research-plugins | 全文读 |

统计：wentorai指定85份中，61份直接收集/方法SKILL和4份目录导航均全文读完；20份附属排除项保留索引/局部核对，不据此声称验证实现。指定路径树检查无独立scripts文件。



## wentorai 补齐全文阅读：另外33个直接项

以上85项目录已经覆盖本轮指定路径。下表为原先仅索引、现在补齐的33项；4份目录导航也已全文核对。全部依然是指南/内嵌示例，没有同目录独立脚本。除前述官方校准外，本表端点和上限是静态源码自述及示例行为，不代表做过线上成功验证。

| 项（固定版本源码） | 实际来源与搜索原理 | 能得到什么；分页/缺口 |
|---|---|---|
| [citation-alert-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/citation-alert-guide/SKILL.md) | Google Scholar Cited by/关键词、WoS/Scopus、MyNCBI、作者/RSS提醒的UI配置 | 配置方法；design_alert_system只是返回字典，未实现监测后端、状态差异或通知服务 |
| [conference-proceedings-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/conference-proceedings-guide/SKILL.md) | DBLP、OpenReview、arXiv、ACM、IEEE、Springer等会议资料入口 | 纯入口/版本辨别清单，无采集器、前后引文或分页逻辑；会议preprint和正式proceedings应做版本归并 |
| [literature-mapping-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/literature-mapping-guide/SKILL.md) | **真正的Semantic Scholar Graph API**，GET /paper/{id}/references；配NetworkX | backward BFS示例depth=1、默认max_per_level=20、实际示例15；无forward、offset、循环耗尽/速率错误处理。Connected Papers相似图不等于直接引用图，指南对此有区分 |
| [paper-recommendation-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/paper-recommendation-guide/SKILL.md) | OpenAlex cites单页10/concepts、Connected Papers/ResearchRabbit/Scholar相关论文、人工雪球 | 多路径建议；没有自动推荐客户端、图谱持久化或全量双向扩展 |
| [papers-we-love-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/papers-we-love-guide/SKILL.md) | 外部papers-we-love GitHub人工精选主题目录；本地glob/README regex | 发现经典论文/部分PDF；不是学术索引、没有当前研究覆盖保证或被引网络 |
| [rss-paper-feeds](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/rss-paper-feeds/SKILL.md) | arXiv RSS/publisher feeds；OpenAlex cites近刊 | feedparser每类截max_results，跨类arXiv ID去重后再截最终max；OA被引仅最新10。没有历史补拉/游标或持久监测；RSS新增与完整历史检索不同 |
| [semantic-paper-radar](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/semantic-paper-radar/SKILL.md) | OpenAlex relevance-ranked搜索20＋本地SPECTER2/Chroma embedding索引 | 真语义检索示例仅作用于用户已有abstract；不能把OpenAlex普通search当embedding搜索。示例无新文下载/增量调度；向量空间稀疏不构成研究空白证据 |
| [zotero-arxiv-daily-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/discovery/zotero-arxiv-daily-guide/SKILL.md) | 自述外部Zotero arXiv Daily插件、用户库兴趣推荐 | 纯指南；下载指向wentor自身releases，引用未给真实插件源码仓库。个性化、dismiss反馈学习、citation velocity/social media趋势等不能计为本库实现，需另核第三方 |
| [institutional-repository-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/institutional-repository-guide/SKILL.md) | OpenDOAR目录→各IR OAI-PMH；DSpace/EPrints/Fedora | 有真实resumptionToken循环内嵌示例，但只收header identifier/datestamp，丢弃metadata；尽管归fulltext目录，示例未取正文/文件URL，不能据此声称全文采集 |
| [interlibrary-loan-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/interlibrary-loan-guide/SKILL.md) | 本校ILLiad/Tipasa/OCLC馆际互借、文献传递；OA/作者主页替代路线 | 人工取全文的最后兜底；prepare_ill_request仅整理表单字段。无自动提交/下载/分页；请求作者邮件应另获用户授权 |
| [open-access-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/open-access-guide/SKILL.md) | Unpaywall DOI查OA；SHERPA政策；PMC/arXiv/CORE等入口 | 返回OA URL/license/version；batch逐DOI查询，无下载/解析/限速实现。OA类型/价格表不当现行核实数据 |
| [osf-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/osf-api/SKILL.md) | OSF v2 preprints/registrations/nodes及文件provider | 默认20、说明page[size]最多100及links.next；例只取首个响应，description截300；get_project_files实际只列存储provider，没走primary_file下载正文/遍历文件 |
| [preprint-servers-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/fulltext/preprint-servers-guide/SKILL.md) | arXiv/bioRxiv/medRxiv/OSF/SSRN/学科服务器入口与投稿路线 | arXiv单篇curl PDF和Atom；bioRxiv日期例只cursor0首批，无循环/去重；不是跨服务器成品检索器，服务器表不等于全部已集成 |
| [datacite-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/datacite-api/SKILL.md) | DataCite DOI元数据/研究数据与software、relatedIdentifiers | query关键词，page[size]自述max1000，只有单请求例；IsReferencedBy/IsSupplementTo是已登记关联，不是完整论文引用网络；无正文 |
| [doi-resolution-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/doi-resolution-guide/SKILL.md) | doi.org content negotiation＋Crossref works | CSL/BibTeX/RDF/元数据；逐DOI批处理，只有引用/参考文献**计数**。不返回论文引用语境；去掉DOI末尾所有括号的正则有误删合法后缀风险 |
| [orkg-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/orkg-api/SKILL.md) | ORKG papers/resources/contributions/comparisons | 搜索20、comparison10单页，结构化方法/结果来自已入图记录；无全文下载、引文遍历或全覆盖。不能从稀疏curated KG推出未研究过 |
| [wikidata-api-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/metadata/wikidata-api-guide/SKILL.md) | Wikidata SPARQL作者/DOI/机构等实体与ID映射 | 例LIMIT20/50，无分页；文案提citation graph但例未查询cites-work关系，也无全文。适合辅助身份归一，不替代主文献索引 |
| [arxiv-batch-reporting](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/arxiv-batch-reporting/SKILL.md) | arXiv持久query profile、日期/类别、Markdown/CSV报告模板 | max_results100，文字建议start分页/3秒/backoff；没有实际collector或调度代码；多query命中作为citation proxy不能冒充真实被引 |
| [baidu-scholar-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/baidu-scholar-guide/SKILL.md) | 百度学术UI＋CNKI/万方/维普/ChinaXiv中英检索 | 引用/被引/相关文章和BibTeX的人工操作；没有API采集、翻页或绕过权限实现；可补中文盲区但不保证全文可取 |
| [base-academic-search](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/base-academic-search/SKILL.md) | BASE聚合仓储，字段查询、OA/type/provider过滤 | 默认20，论文例10、thesis50；自述hitsmax125/offset，函数不暴露offset、无循环；只返回摘要/来源URL，不下载全文，注册/API权限需当前文档核对 |
| [boolean-search-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/boolean-search-guide/SKILL.md) | 各数据库AND/OR/NOT、field/proximity、PICO、可复现search log | 纯查询设计，先检查前50；不是client。其“PubMed不支持proximity”与当前PubMed能力冲突，库间precedence也不宜统一套用 |
| [chatpaper-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/chatpaper-guide/SKILL.md) | 外部kaixindelele/ChatPaper＋arXiv检索/LLM摘要 | 仅安装和CLI例max3/5/10/20，未读其真实参数实现；无引文网络或自动穷尽证据；19k stars等营销数字未核实 |
| [citeseerx-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/citeseerx-api/SKILL.md) | 自述CiteSeerX /api/search、/citations、/citedby | **指南声明双向端点**；search固定start0、默认20无循环，citation例一请求；API路径/JSON schema未独立官方确认，不能据文本当已运行的双向抓取器 |
| [database-comparison-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/database-comparison-guide/SKILL.md) | 多数据库学科覆盖/授权/布尔查询选择 | 纯来源选择方法，建议至少2–3库、seed检查/去重/log；多个订阅/平台名称不等于内置连接器或独立不重叠数据 |
| [eric-education-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/eric-education-api/SKILL.md) | ERIC教育学元数据/controlled descriptors | 默认25、descriptor50，自述rowsmax200/start；例无start/循环；摘要截300、返回ERIC URL，不取PDF/引用列表 |
| [ieee-xplore-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/ieee-xplore-api/SKILL.md) | IEEE metadata endpoint＋key、querytext/author/year/type | 默认25、说明max_records200/start_record；函数只一页，只有citing_paper_count。自述OA/订阅全文层级，但没有全文端点或下载实现，DOI批查示例也需官方核对 |
| [mesh-terms-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/mesh-terms-guide/SKILL.md) | NLM MeSH树/qualifier/Majr/NoExp＋tiab自由词 | 纯查询构造，seed5–10检查、前100估precision；不执行检索或分页。指南前段“所有PubMed均人工MeSH”过强，后段自身也提醒未索引新文遗漏 |
| [open-semantic-search-guide](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/open-semantic-search-guide/SKILL.md) | 外部Open Semantic Search，用户本地文档→Tika/OCR/NER→Solr | 本地正文检索默认20；例REST endpoint和实体共现图是外部服务假设，未核其真实API；共现网络不等于引文关系，无外部学术召回 |
| [openaire-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/openaire-api/SKILL.md) | 自称Graph API但示例是旧api.openaire.eu/search出版物/数据/项目接口 | 默认20、自述max100/page，函数无page循环；description截300，没返回全文/引用语境。项目-成果关联与论文引用关系需区别，当前Graph API版次待核 |
| [plos-open-access-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/plos-open-access-api/SKILL.md) | PLOS Solr title/abstract/**body全文搜索**；id查body | 少见正文可搜索源；默认20、自述rowsmax999/start，函数无start/循环；独立get_full_text返回body，但无reference target定位/双向引文 |
| [scielo-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/scielo-api/SKILL.md) | SciELO区域文献，search＋ArticleMeta | 默认20/count/offset说明，例无循环；get_article是metadata，未拿正文/XML。search JSON/schema未线上核实，title字段预设dict有类型风险 |
| [share-research-api](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/share-research-api/SKILL.md) | SHARE/OSF creativeworks聚合元数据 | page[size]20，示例只一页、无links.next；description截300，identifiers可用于后续取正文但本例无下载；当前服务/接口状态需核实 |
| [systematic-search-strategy](https://github.com/wentorai/research-plugins/blob/bf44b3cd617fa94c8a1b254c5d1987142ca3d631/skills/literature/search/systematic-search-strategy/SKILL.md) | PICO/SPIDER/PCC、多库语法、PRISMA-S和灰文献/筛选日志 | 纯方法；adapt_search_for_database仅返回原query＋语法备注，**没有真正转换**；Google Scholar前200为示例截断非全量；停止规则是人工seed敏感性/precision检查，不是自动图饱和 |

### 补读带来的更正

不能说wentorai完全没有S2：literature-mapping-guide确实使用S2 references API。应说“两个名字带semantic-scholar的指南实际采用OpenAlex/Crossref；另一个mapping指南才内嵌真正S2调用”。也不能说所有指南连分页循环都没有：institutional-repository-guide与pmc-oai-api内嵌OAI resumptionToken循环；但一个只保留record header，一个默认元数据prefix，都不等于全文与引文穷尽。

“全目录不漏”需要按技能分清：1）方法指南；2）别人的工具使用说明；3）内嵌API例；4）真脚本；5）已运行验证。本轮wentor全部直接项达到完整静态阅读，尚未达到执行验证。

## Google DeepMind science-skills：补漏发现的5个直接文献技能

仓库：[google-deepmind/science-skills](https://github.com/google-deepmind/science-skills)。2026-10-11读取GitHub页面的currentOid为 `8ab76727939b74dccda317dceaa720b152a45253`。实际路径用**下划线** `skills/literature_search_*`，frontmatter名称才用连字符。目录扫描除4个literature_search项外，还发现直接相关的 `pubmed_database`，故应统计**5项**，不是4项。其他生物分子数据库、clinical_trials_database（试验登记）、结构/序列工具不计论文检索技能；它们可能返回关联文献，但本轮未逐个全文审计，不冒称整仓库全部技能已读。

本节5份SKILL.md及8个Python采集脚本均已全文阅读。另全文读OpenAlex `references/works.md`、PubMed `advanced-linking.md`、`advanced-search.md`、`search-and-discovery.md`。未读所有其他参考文档，未执行源码，未安装依赖或请求论文API。读取的是main原始文件，固定commit链接用于复查；请求期间仓库页面显示上述SHA。

| skill（固定版本） | 真正的数据源/搜索 | 双向引文、全文 | 分页和实现边界 |
|---|---|---|---|
| [literature-search-arxiv](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_arxiv/SKILL.md) | export.arxiv.org Atom字段检索、id_list；arxiv.org PDF/HTML；export.arxiv.org e-print源文件 | **真实脚本**可下载PDF/HTML/LaTeX source；无引文索引/引用解析 | search默认10、暴露start，无循环；输出JSON存在缩进错误见下文。保留v版ID，比ARIS去版本更利于复查。客户端请求qps=1/3；不证明第三方polite-http底层跨进程契约 |
| [literature-search-openalex](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_openalex/SKILL.md) | OpenAlex通用resolve/get/filter，多实体、任意filter/select；content.openalex.org PDF→locations fallback | 无专属citation子命令，但**真实通用filter**可传cites/cited_by，get保留referenced_works字段；PDF魔数验证+多地址兜底，无解析/语境 | 默认25、强制1–100、page默认1；**无cursor与自动循环**，尽管docstring写automatic pagination。resolve默认5；终端>500行截断，重定向文件保留完整。无关键词semantic embedding命令 |
| [literature-search-europepmc](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_europepmc/SKILL.md) | Europe PMC REST keyword/DOI/PMID/author；默认强制OPEN_ACCESS:y | **真实search/get_citations/get_references/get_fulltext/download_pdf**；当前这组最直接覆盖双向边+正文的client。XML/plaintext和PDF真实下载 | search默认10，pageSize=min(max,1000)，输出hitCount/nextCursorMark；调用者自行传cursor。引文默认page1/page_size25，最高1000/页，调用者推进page；无BFS、持久frontier、跨源归并或全量完成验证 |
| [literature-search-biorxiv](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_biorxiv/SKILL.md) | api.biorxiv.org details bioRxiv/medRxiv按日期或DOI，**非服务器关键词搜索** | 真实metadata采集，author/keyword/category均本地过滤；无PDF、全文、引用列表。abstract默认删去 | 日期脚本自动while翻页，cursor+=实际len，空/短页<30停止；没有总量cap、续跑checkpoint/去重。SKILL写每页100与代码PAGE_SIZE30矛盾；代码不传category，故category**不减少网络下载**，仅减少输出 |
| [pubmed-database](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/pubmed_database/SKILL.md) | NCBI ESearch/EFetch/ELink/EPost/ESummary/ESpell；PMC BioC | 真实检索/摘要/BioC全文；ELink传pubmed_pubmed_citedin/refs可双向查询，similar与跨数据库关联分开；ecitmatch可解原始参考条目 | search默认10，仅ESearch retmax，无retstart、usehistory或返回Count；cache_results_history只是上传已取得PMIDs，不能补齐未搜到的页。ELink只取linksets[0]/linksetdbs[0]，不聚合所有组；BioC只拼text，丢offset/annotations。没有引用语境保留或图遍历 |

### 已读真实脚本源码清单

1. arXiv [search_arxiv.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_arxiv/scripts/search_arxiv.py)、[download_paper.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_arxiv/scripts/download_paper.py)、[download_paper_source.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_arxiv/scripts/download_paper_source.py)。
2. OpenAlex [openalex_cli.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_openalex/scripts/openalex_cli.py)、[works字段参考](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_openalex/references/works.md)。
3. Europe PMC [europepmc_api.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_europepmc/scripts/europepmc_api.py)。
4. bioRxiv [search_by_dates.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_biorxiv/scripts/search_by_dates.py)、[search_by_doi.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/literature_search_biorxiv/scripts/search_by_doi.py)。
5. PubMed [pubmed_api.py](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/pubmed_database/scripts/pubmed_api.py)、[双向ELink参考](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/pubmed_database/references/advanced-linking.md)、[高级查询](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/pubmed_database/references/advanced-search.md)、[search/discovery参数](https://github.com/google-deepmind/science-skills/blob/8ab76727939b74dccda317dceaa720b152a45253/skills/pubmed_database/references/search-and-discovery.md)。

### 适合借鉴的实现，以及不能照搬的细节

- **EuropePMC组合最接近底层所需接口**：双向引文、元数据、JATS XML、PDF和游标都有真实函数；取全文时应保留raw XML用于xref ref-type=bibr/rid→ref-list实体链接。其默认纯文本只提article-title、abstract、body的title/p，直接拼text，既丢引用target信息，也不会保留back/ref-list。PDF签名验证是必要检查，但不等于完整可解析/未截断的文件验证。
- **OA过滤是召回策略，不只是下载策略**：EuropePMC SKILL要求不删除OA限制，故不能作为全面文献发现的唯一入口。源码仅在query未含字符串OPEN_ACCESS:时自动追加，查询已有OPEN_ACCESS:n就不再强制；这是指令和代码约束不一致。这里静态说明行为，不建议违反该skill本身规则。新skill应把“广域发现”和“能取全文的子集”分开。
- **arXiv JSON输出缺陷**：search_arxiv.py的print(json.dumps(...))位于`for entry`循环内部，会在N篇结果时输出N个累积JSON对象，而非SKILL宣称的单个干净JSON数组；0篇时没有结果JSON。该发现来自缩进静态阅读，未运行重现。下载脚本HTTP404只打印错误、不主动非零退出；且未检查PDF魔数/源文件类型。这些需修复后才适合复用。
- **bioRxiv本地过滤要准确算成本**：date脚本URL仅带server/start/end/cursor，category根本未发送，且过滤发生在拉回collection后。SKILL“加category大幅减少需要下载的数据”与代码不一致；真正减少请求的是缩窄日期范围。DOI脚本仅取collection[0]，没按version挑最新，不能保证版本归并。分页依据<30与说明100冲突，不宜不经验证就宣称穷尽完成。
- **OpenAlex比ARIS保真更多但仍非遍历器**：完整metadata可保留references/locations/机构/基金；通用filter可扩引文。但无cursor、自动循环和图状态；docstring automatic pagination不实。所谓key/polite pool与费用需当前官方独立核验；主API client qps10、PDFqps1是代码传入配置，polite-http实现未审读。
- **PubMed的bulk并不等于无限全量**：ESearch只拿retmax IDs，EPost只是缓存这个集合。EFetch单次处理ID列表或History句柄，不自动chunk/paginate；ELink取第一组可能省掉其他组。advanced-linking文档把“存在pubmed_pmc链接”说成“确定在BioC中”过强，BioC官方明确并非全部PMC都可得；全文函数本身用PMID是合法的，无需强行把其改成PMCID。
- **停止和证据习惯有价值，但不能替代召回证明**：PubMed主SKILL规定3–5次高质量变化查询后报告没找到，OpenAlex最多3次扩词，适用于一般查证；用户要求全面检索时需要显式覆盖协议并保留查询日志/失败/截断。来源URL列出、避免发明ID、resolve再filter、JSON重定向后抽字段，是能直接借鉴的agent使用契约。

### 官方文档再次校准

[PubMed当前用户指南](https://pubmed.ncbi.nlm.nih.gov/help/)明确支持Title/Title-Abstract/Affiliation的proximity；布尔运算从左到右、括号控制分组。因此wentor的boolean-search-guide/systematic-search-strategy写“PubMed不支持proximity”不应照搬。指南也明确Cited by可能不完整、references来自PMC OA或出版商所供资料，所以即使ELink端点成功也不能声称收齐全球所有引用。

[NCBI BioC PMC官方说明](https://www.ncbi.nlm.nih.gov/research/bionlp/APIs/BioC-PMC/)支持PMID或PMCID查询；只涵盖PMC Open Access Subset及Author Manuscript Collection，并非全部PMC。因此“有PMC链接”不足以证明BioC全文必可取。

### 补漏后的选型修正

不能再笼统说“全部skill都只是指南”。ARIS有真实helper；wentor指定路径主要是纯指南/内嵌片段；Google DeepMind这5项则有真实采集CLI，EuropePMC和PubMed能够提供双向引文接口。最值得作为新skill基础的是这些**真实接口形状和全文来源**，再补跨源ID归并、自动分页完成证据、引用语境保存、frontier恢复和研究脉络归纳；这些上层能力并未由上述CLI自动具备。
