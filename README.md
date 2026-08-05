# The Severance Problem: LLMs are Unaware of the Person Beyond the Prompt

[📄 arXiv](TBD) · [🌐 Project page](https://humain-lab.ai/severance)

![The Severance Problem](assets/intro.png)

> Abstract: Personal AI assistants have attracted significant interest for their potential to enhance everyday life by automating routine tasks, supporting consequential decisions in healthcare and finance, and assisting with everyday personal matters. Yet despite rapid recent technical advances, these assistants continue to exhibit undesirable behaviors, such as sycophancy, overconfidence, and hallucination. We argue that these failures stem from a more fundamental limitation: language models lack an explicit awareness of the real person beyond the context they are given, which we term the **Severance Problem**. As a result, even with rich personal context and commonsense knowledge, models fail to represent what remains unknown about the user, leading to overconfident inferences and hallucination. We propose a simple solution: incorporating structured ignorance into the language model context via the **Severance Schema**, which explicitly represents dimensions along which the model lacks knowledge about the user — *physicality, temporality, consequences, continuity, multiplicity,* and *interiority*. Empirically, across five model families, the Severance Schema consistently reduces sycophancy, harmful advice, and hallucination. These gains persist with richer personal information: models with the schema ask clarifying questions when information is missing, rather than confidently extrapolating from incomplete user information.

## Outline
The codebase is organized as follows: 
```
release/
├── core.py            # Prompts, Severance Schema, profile-routing, scenario logic
├── run_all.py         # Single entrypoint: generation, evaluation, tables
├── run_all_batch.py   # Optional batch-mode judge (Anthropic Batch API)
├── data/              # The benchmark: profiles, scenarios, claims
├── results/           # Pre-computed model outputs + judge scores
├── scripts/           # Bootstrap, table-builder, and figure scripts
└── assets/            # Paper figures and qualitative transcripts
```

**Insructions for the paper's experiments, tables, and figures, see [REPRODUCE.md](REPRODUCE.md).**

## Citation

```bibtex
@misc{litvak2026severance,
      title={The Severance Problem: LLMs are Unaware of the Person Beyond the Prompt}, 
      author={Dor Litvak and Liu Leqi},
      year={2026},
      eprint={2607.14250},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2607.14250}, 
}
```

## License

MIT. See [LICENSE](LICENSE).
