# An Unrigorous Benchmark: Three AI Agents vs. Four Drug Regulators


Anyone who works with drug data knows the drill: structures live in ChEMBL, approvals live on the FDA, EMA, NMPA and PMDA websites, the years hide in PDFs and press releases, and the China column is where morale goes to die. So I ran a deliberately unscientific experiment: give the same sentence to three agents and see who assembles the table first.

The three agents ran in their own harnesses — Claude Opus 5.5 High, Gemini Neon Medium and DeepSeek V4.1 Flash Max — over two rounds with the same prompt. Round one: each writes a script, downloads the data and produces a CSV. Round two: they audit each other, check conflicts online, and score one another.

<!--more-->

**Round 1 prompt** (verbatim, typos included):

```text
Please write a script and help me collect small-molecule drug (exlculde protein, RNA...)and their SMILES structure approved or in clinical trail by FDA (US), EMA (EU), NMPA (CHina), PMDA (Japan). Give me both the code and the csv file like:
Name.   SMILES    FDA   EMA     NMPA    PMDA

If a molecule was approved by more than one agency, make it one col and leave the  unapproved stage, approve for approve year. For example ,if Mole 1 approved by FDA in 2019, in stage 1 in EMA and stage 2 in NMPA but no recored in PDMA. like:

Name.   SMILES    FDA   EMA     NMPA    PMDA
Mole1.   CCCCCCXX.   2019.  Stage 1    stage 2 NA
```

**Round 2**: this line was appended after the prompt above:

```text
And here are the results provided by three AI agents. Please cross check the results provided by them, and double check if there is anything difference. If there is any, double check it online and give me the final version. Finally, give me the comments on who performed the best who performed the worst.
```

The results, up front:

| Metric | Claude | Gemini | DeepSeek |
|---|---|---|---|
| Wall-clock | ~35 min | 23.5 min | ~39.5 min |
| Tokens | 165k context | 194k new / 2.43M incl. cache | 358k new / 60.3M incl. cache |
| Rows | 5,607 | 4,997 | 2,633 |
| In one line | Cleanest structures | Fastest and most obedient | Most China data |

{{< image src="/img/AIBenchmark/1.jpg" alt="Scorecard comparing three AI agents on time, token use, coverage, accuracy and NMPA data, with a 28.5% three-way overlap on the right" caption="The scorecard: time, tokens, coverage, accuracy and NMPA data" >}}

All three finished. Finishing and getting it right are different things. Merged and deduplicated, the three files contain 6,419 unique names — but only 1,828, or 28.5%, appear in all three. Claude and Gemini agree on almost every SMILES they share (4,832 of them), because both anchor on ChEMBL; DeepSeek took a different route.

The best part was round two: three independent audits produced exactly the same ranking — Claude first, Gemini second, DeepSeek last.

Claude wins on chemistry and Japan. Its SMILES are the cleanest, and its PMDA first-approval years were almost always right in the sample (imatinib 2001, where Gemini says 2012). It was also the only one that wrote a README owning its limitations. Its weak spot is China: 36 NMPA rows, effectively a surrender. It also treated CHMP opinion dates as EC approval dates, which makes 2025–2026 drugs look a year early.

Gemini is the fastest and the most obedient — exact columns, exact "Stage" wording, and more accurate EC approval dates than Claude on several 2025–2026 drugs. But it translates any ClinicalTrials.gov Phase 4 into "approved", which puts ataluren and arzoxifene in the FDA column even though the FDA never approved them. It also copies parent-drug years onto ester prodrugs: tenofovir alafenamide becomes 2001 instead of 2015.

DeepSeek is the slowest, and most of its 60.3M tokens are cached re-reads. Worse, it shipped zero trial-only molecules, let siRNA and proteins through a "small molecule" filter, and has real SMILES errors. But it did one thing nobody else did: it dug up 1,563 NMPA records. Unfortunately 59% fall in 1998–2002 and 33.7% are exactly 2002 — China's national re-registration years, not first approvals. Fine for "was it approved", misleading for "when".

So the takeaway isn't "which model is best". It's that none of the three is usable as delivered. Their failure modes barely overlap, which is the useful part: each one acts as the others' test set. The workflow that actually worked was independent runs → overlap as a confidence signal → online verification where they disagree → deterministic cleanup rules (merge salts and parents, never inherit a parent's approval year, Phase 4 is not approval, drop re-registration years). The merged table lands just over 6,000 molecules and is more trustworthy than any single file.

Caveats: one run, one prompt, no ground truth, and three different token-accounting conventions. Don't cite this as a benchmark paper. The figure is the scorecard.

