# What It Takes to Reproduce an AI Paper

We submitted five paper reproductions for the Hugging Face NeurIPS 2026 Reproduction Hackathon. For each paper, we used Codex to rerun a specific table or figure and compare it with the published result. The Hugging Face Spaces contain the write-ups, interactive explainers, and links to the evidence. [Hackathon details](https://huggingface.co/Neurips-2026-MLIntern-Repro)

[Download the slides (PDF)](slides/what-it-takes-to-reproduce-an-ai-paper.pdf)

The slides also cover a sixth experiment, a reserve run on in-context learning.

## Submitted reproductions

| Paper | What we did and what we found | Hugging Face |
| --- | --- | --- |
| [Soft-Elo](https://arxiv.org/abs/2606.13221) | Recomputed Table 2 from the released judge scores. All eight rows matched at the paper’s displayed precision. Mean absolute Elo error fell from 45.85 with Hard-Elo to 17.87 with Soft-Elo. | [Reproduction Space](https://huggingface.co/spaces/buelfhood/soft-elo-table2-neurips26) · [Explainer Space](https://huggingface.co/spaces/buelfhood/soft-elo-neurips26-explainer) |
| [CopyGen](https://arxiv.org/abs/2610.28393) | Reran all 28 Table 15 method-by-domain combinations. CopyGen outperformed the strongest baseline on Contract, Literature, and Random Sequence. Mean decoding throughput was 15.58× the greedy baseline, compared with 15.17× in the paper. | [Reproduction and explainer Space](https://huggingface.co/spaces/buelfhood/copygen-table15-neurips26) |
| [Truth as a Compression Artifact](https://arxiv.org/abs/2603.11749) | Rescored 32 organizer-retrained checkpoints. All 20 Table 1 means came within 0.68 percentage points of the paper. Exact replay with the authors’ original weights remains inconclusive. | [Reproduction and explainer Space](https://huggingface.co/spaces/buelfhood/truth-compression-table1-neurips26) |
| [Smooth Partial Lotteries](https://arxiv.org/abs/2605.20069) | Reran the Figure 4 comparison at a 10% selection budget. The clipped-linear method had lower regret than top-k softmax at all 62 tested points with matched smoothness. | [Reproduction and explainer Space](https://huggingface.co/spaces/buelfhood/smooth-lotteries-figure4-neurips26) |
| [MCGI](https://arxiv.org/abs/2601.01930) | Reran the Table 2 vector search benchmark on GIST1M. At 95% Recall@10, MCGI used 17.1% fewer disk reads than DiskANN at R32 and 13.9% fewer at R48. The exact Table 2 values remain inconclusive. | [Reproduction and explainer Space](https://huggingface.co/spaces/buelfhood/mcgi-table2-neurips26) |
