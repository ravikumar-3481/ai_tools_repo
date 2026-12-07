# Mitra-v2 vs TabFM: Amazon's tabular model trained on zero real data

<a href="https://www.youtube.com/watch?v=l6os-gJHWeU"><img src="https://i.ytimg.com/vi/l6os-gJHWeU/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** Mitra-v2 is Amazon's foundation model for tables. It was trained only on 29 million synthetic tables, yet in Amazon's results it matches Google's TabFM on 300+ real datasets while being about 20 times smaller. It fine-tunes itself on your table in about a minute.

**Who it's for:** data teams and analysts who predict one column of a table from the others.

## How it's different from TabFM

| | TabFM (Google) | Mitra-v2 (Amazon) |
|---|---|---|
| Trained on | Real tables | Only synthetic tables |
| Size | Large | About 20 times smaller |
| On your data | Predicts right away, no training | Quick fine-tune on your table (about 60 seconds on a GPU) |

## Where it fits

- Price prediction (houses, products)
- Machine failure prediction
- Any yes-or-no or number prediction from a table

## Things to know

- It still can't tell you whether your table can be trusted, or what a wrong answer will cost you. That's your job.

## Official links

- [Mitra fine-tuning and inference (Hugging Face)](https://huggingface.co/autogluon/mitra-finetune)
- [Mitra classifier](https://huggingface.co/autogluon/mitra-classifier-2) and [Mitra regressor](https://huggingface.co/autogluon/mitra-regressor-2)
- [The paper](https://arxiv.org/abs/2609.04540)
- [AutoGluon](https://github.com/autogluon/autogluon)

**Related video:** [Google TabFM](../2026-07-19-google-tabfm/)
