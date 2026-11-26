# 不严谨测评：让三个 AI Agent 去爬四大药监局的分子库


做药物数据的人大概都懂：结构在 ChEMBL，批件在 FDA、EMA、NMPA、PMDA 各自的网站上，年份藏在 PDF 和新闻稿里，中国那栏尤其劝退。于是我做了个不太严谨的实验——同一句话丢给三个 Agent，看谁先把这张表拼出来。

三个 Agent 跑在各自的 harness 里：Claude Opus 5.5 High、Gemini Neon Medium、DeepSeek V4.1 Flash Max。两轮，同一份 prompt。第一轮各自写脚本、下载、出 CSV；第二轮让它们互相审计，冲突的地方联网复核，最后给彼此打分。

<!--more-->

**第一轮 prompt**（原文照录，拼写没改）：

```text
Please write a script and help me collect small-molecule drug (exlculde protein, RNA...)and their SMILES structure approved or in clinical trail by FDA (US), EMA (EU), NMPA (CHina), PMDA (Japan). Give me both the code and the csv file like:
Name.   SMILES    FDA   EMA     NMPA    PMDA

If a molecule was approved by more than one agency, make it one col and leave the  unapproved stage, approve for approve year. For example ,if Mole 1 approved by FDA in 2019, in stage 1 in EMA and stage 2 in NMPA but no recored in PDMA. like:

Name.   SMILES    FDA   EMA     NMPA    PMDA
Mole1.   CCCCCCXX.   2019.  Stage 1    stage 2 NA
```

**第二轮**：在原 prompt 后面追加了这句：

```text
And here are the results provided by three AI agents. Please cross check the results provided by them, and double check if there is anything difference. If there is any, double check it online and give me the final version. Finally, give me the comments on who performed the best who performed the worst.
```

结果先看表：

| 指标 | Claude | Gemini | DeepSeek |
|---|---|---|---|
| 耗时 | ~35 min | 23.5 min | ~39.5 min |
| Token | 165k 上下文 | 194k 新增 / 2.43M 含缓存 | 358k 新增 / 60.3M 含缓存 |
| 条目 | 5,607 | 4,997 | 2,633 |
| 一句话 | 结构最干净 | 最快最听话 | 中国数据最多 |

{{< image src="/img/AIBenchmark/1.jpg" alt="三个 AI Agent 在耗时、Token、覆盖量、准确率和 NMPA 数据上的成绩单，右侧是 28.5% 的三方重叠" caption="成绩单：耗时、Token、覆盖、准确率与 NMPA 数据" >}}

三家都跑完了，但“跑完”和“跑对”是两回事。把三份合起来去重，一共 6,419 个分子名，三份都有的只有 1,828 个，28.5%。Claude 和 Gemini 的 SMILES 几乎完全一样（共享 4,832 个），因为都锚在 ChEMBL；DeepSeek 走的是另一条路。

第二轮最有意思：三个 Agent 各自独立审计，给出的排名居然完全一致——Claude 第一，Gemini 第二，DeepSeek 垫底。

Claude 赢在结构和日本数据：SMILES 最规范，PMDA 首次批准年份抽样里几乎全对（imatinib 2001，Gemini 写成 2012），也是唯一认真写 README 交代局限的。硬伤是中国：NMPA 只有 36 条，基本等于放弃；EMA 还把 CHMP 意见日期当成了 EC 批准日期，2025–2026 的新药会早一年。

Gemini 最快、最守格式，CSV 字段和 Stage 写法完全照 prompt，几个 2025–2026 新药的 EMA 批准日期比 Claude 准。但它把 ClinicalTrials.gov 的 Phase 4 直接翻译成“已批准”，ataluren、arzoxifene 这种在美国没批过的也进了 FDA 栏；还会把母药年份套到酯类前药上，tenofovir alafenamide 写成 2001（实际 2015）。

DeepSeek 最慢，60.3M token 里绝大部分是缓存重读；更糟的是完全没交“仅在研”的分子，混进了 siRNA 和蛋白，SMILES 也有错。但它干了件别人没干的事：挖出 1,563 条 NMPA 记录。可惜 59% 落在 1998–2002，33.7% 正好是 2002——那是中国药品再注册、换发文号的年份，不是首次批准。拿来判断“批没批”可以，拿来判断“哪年批”会错得很有规律。

所以这次实验的结论不是“谁最强”，而是：没有一份能直接用。三个 Agent 出错的方式几乎不重叠，这反而是好事——它们互相成了对方的校验集。真正跑通的流程是：各自出表 → 拿重叠率当置信度 → 冲突处联网核验 → 再用规则清洗（盐型和母体合并、前药不继承母药年份、Phase 4 不算批准、再注册年份剔除）。三份合完是 6,000 出头的分子库，比任何单份都靠谱。

当然，这只是一轮、一个 prompt、没有 ground truth 的玩具实验，三家的 token 口径也不一样，别当 benchmark 论文看。图就是这次的成绩单。

