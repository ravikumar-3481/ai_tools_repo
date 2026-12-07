# Google TimesFM-3 vs classical forecasting

<a href="https://www.youtube.com/watch?v=_tB4pdy9VJw"><img src="https://i.ytimg.com/vi/_tB4pdy9VJw/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** TimesFM-3 is Google's foundation model for time series. It forecasts things like sales, inventory and revenue without ever training on your data. In the video I put it next to the classical forecasting models a data science team would build, on data it had never seen, with promotions, weather and foot traffic in it.

**Who it's for:** anyone who plans demand, stock or budgets, and data teams who want a strong forecast without building a model first.

## Where it fits

- Sales and demand planning
- Inventory and staffing
- Revenue forecasts
- Any number you track over time and want to see ahead

## How to try it

1. Get the model weights from Hugging Face (link below).
2. Start with one series you already know well, so you can judge the forecast.
3. Add the things that move your numbers (promotions, weather, traffic) and compare the forecast with what really happened.

## Things to know

- **License:** the model weights are non-commercial. They're free to research and evaluate. For commercial production use, the intended path is Google's platform, including BigQuery.
- My head-to-head was one test on my own synthetic data, not a benchmark.

## Official links

- [TimesFM-3 model weights (Hugging Face)](https://huggingface.co/google/timesfm-3.0-pytorch)

**Related video:** [Google TabFM](../2026-07-19-google-tabfm/)
