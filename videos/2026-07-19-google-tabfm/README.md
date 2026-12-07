# Google TabFM: machine learning without training

<a href="https://www.youtube.com/watch?v=XwYPRLMLcNs"><img src="https://i.ytimg.com/vi/XwYPRLMLcNs/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** TabFM is Google Research's foundation model for tables, the kind of data you keep in spreadsheets and databases. You show it your table and it makes predictions right away, with no training, no tuning and no feature engineering. In Google's tests it beats heavily tuned XGBoost without any training at all.

**Who it's for:** data scientists who want a fast, strong baseline, and business teams who want predictions from a spreadsheet without building a model.

## Where it fits

Any job where you predict one column of a table from the others:

- Will this customer leave? (churn)
- Is this transaction fraud?
- Should this loan be approved? (credit risk)
- What price will this sell for?

## How to try it

1. Read Google's announcement to see what it can and can't do.
2. Open Google's TabFM code on GitHub and follow its README to run it.
3. Start with a small, clean table you already understand, and compare its predictions with the answers you know.

## Things to know

- **License:** the code is Apache-2.0, but the model weights are non-commercial. They're great for learning and testing, not for a commercial product today.
- **It doesn't check your data for you.** Whether the table can be trusted is still your job.

## Official links

- [TabFM announcement (Google Research)](https://research.google/blog/introducing-tabfm-a-zero-shot-foundation-model-for-tabular-data/)
- [TabFM code (GitHub)](https://github.com/google-research/tabfm)
- [TabFM model weights (Hugging Face)](https://huggingface.co/google/tabfm-1.0.0-pytorch)
