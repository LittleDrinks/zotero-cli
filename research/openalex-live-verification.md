# 已安装 OpenAlex 的实际验证

日期：2026-10-11。用户授权试用已安装工具。实际执行的是 `shiquda/openalex-skill` 的 `openalex` CLI **0.1.3**，不是其他同名 skill，也不是 `openalex-official` Python CLI。

入口：[本地 SKILL](../../../.agents/skills/openalex/skills/openalex/SKILL.md)（该相对路径只作来源说明，实际安装在 `/home/q2635/.agents/skills/openalex/skills/openalex/SKILL.md`）；[原仓库](https://github.com/shiquda/openalex-skill)。本轮读了 SKILL、setup、核心请求/分页和下载候选路径；没有改动工具本身。

## 实际通过的能力

| 检查 | 结果 | 留存 |
|---|---|---|
| 命令可执行 | Windows包装入口、WSL入口均可用，版本0.1.3 | 本文 |
| 论文搜索 | 搜索Attention Is All You Need返回3条；默认是广义全文搜索，不是标题精确等值 | [搜索结果](openalex-search-smoke.json) |
| DOI解析 | 查询arXiv DOI返回W2626778328及论文详情 | [种子详情](openalex-seed-smoke.json) |
| 向后引用自动分页 | `references --all --per-page 10`，最终取得21个唯一work，meta.count=21、next_cursor=null | [结果](openalex-references-smoke.json) |
| 扩大语料复查 | 加`--include-xpac`后仍21条；没有解释28/21差异 | [结果](openalex-references-xpac-smoke.json) |
| 向前引文翻页 | 第1页/第2页各5条，ID交集0；查询meta.count=26930 | [第一页](openalex-citers-page1-smoke.json)、[第二页](openalex-citers-page2-smoke.json) |
| 全文下载 | 第一个候选失败后，使用`content_urls.pdf`成功取得569417字节PDF | [下载记录](openalex-download-smoke.txt)、[PDF](openalex-smoke-attention.pdf) |
| 文件内容检查 | `%PDF-`签名通过，pdftotext能解析；首部题名/作者一致；实际bibliography编号1至32 | [提取文本](openalex-smoke-attention.txt) |

没有把26,930条施引全部下载；这是功能验证，前向只测试两页10条。计数是当天OpenAlex返回值，不代表真实全球引文总量，也可能随索引更新变化。没有将10篇施引全文逐篇读完，因此不能宣称它们应用/改进了Transformer。

## 实测发现的覆盖与身份问题

1. 种子详情 `referenced_works` 列出 **28个ID**，但`cited_by:W2626778328`过滤自动分页结束只返回 **21个work**，差7个ID。启用XPAC仍21，因此不能将原因直接归结为XPAC默认排除。对差集的批量ID查询返回0，7个ID单独查询也全部失败，未能补齐；已经保存[批量结果](openalex-missing-reference-lookup-smoke.json)及[逐ID状态](openalex-reference-aliases-smoke.json)。本次不臆测是合并、删除还是其他上游原因。
2. 取得的PDF参考表有 **32条**。32个原文条目、28个详情ID、21个查询结果是不同层的计数；没有逐条身份对齐之前，不能把它们当同一完整清单，更不能把next_cursor=null当全文参考表已齐全。
3. 查arXiv DOI `10.48550/arXiv.1706.03762`，OpenAlex解析到的记录却带 `publication_year:2025` 和另一DOI `10.65215/2q58a426`。原始arXiv页面明确2017-06-12提交，DOI为前者。因此需要保留“查询ID、返回ID/DOI、原始版本”的映射与冲突，而不能直接把返回年份当历史时间线。[原始arXiv记录](https://arxiv.org/abs/1706.03762)。
4. 详情被引计数26,920，施引列表meta.count26,930，也存在10条差异。这支持“计数需要对账”的要求，不证明任一字段就是全球真实总数。
5. `download --format json`本次仍输出人类可读下载摘要，已按实际内容保存为`.txt`，不能给后续程序假装成合法JSON。

## 源码所见

- `src/openalex.ts`的真实`--all`循环跟随next_cursor，结果累加；references使用`cited_by:W`，cited-by使用`cites:W`。是实际关系查询，不是标题关键词替代。
- 聚合结果最终只保留首个meta并设置next_cursor=null；没有完整逐页coverage ledger、版本消歧或跨库并集。本次成功不能推断所有失败场景的完整性。
- `src/download.ts`实际候选包括`content_urls.pdf`与`.grobid_xml`，比SKILL写的候选顺序更完整。此次下载证明确实使用了新版内容源。
- 核心CLI JSON的requestUrl可能携带认证参数；留存的JSON已清除认证参数和邮箱。下载记录只保留公开来源URL。

## 对自建skill的含义

这个CLI可以作为**已验证可工作的OpenAlex适配层**，替代一部分只有指南/单页脚本的候选。但仍需要外层负责：参考ID批量补齐、全文bibliography对账、S2/OpenCitations补边、身份/版本冲突、实际引用语境、逐源分页和失败账本、筛选队列及研究脉络推理。

它已经解决“怎么发起真正的双向查询和下载”；没有自动解决“是否全取到、每条引用意味着什么、研究怎样演化”。
