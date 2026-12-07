# Google WikiSkill: an agent that learns your company's rules

<a href="https://www.youtube.com/watch?v=ewxQLr7IxzY"><img src="https://i.ytimg.com/vi/ewxQLr7IxzY/mqdefault.jpg" alt="Watch the video" width="420"></a>

**What it is:** WikiSkill is a framework from Google Research. It lets an AI agent learn your company's unwritten rules as it works, with no retraining and no fine-tuning, and reuse them next time.

**Who it's for:** teams whose work follows rules nobody wrote down, like month-end clean-ups, reports and approvals.

## The idea, like a new employee

A new hire doesn't get retrained. They make a few mistakes, learn how things are done here, and write it down. WikiSkill does the same: the agent saves what it learns as a skill and uses it the next time.

## How it compares

| | What changes | Cost |
|---|---|---|
| Fine-tuning | The model itself | High |
| RAG | What the model can look up | Medium |
| WikiSkill | The skills the agent writes for itself | Low |

## Things to know

- The code linked below is a community implementation (MIT license), not a Google product.

## Official links

- [The paper](https://arxiv.org/abs/2608.27454)
- [Community implementation (GitHub, MIT)](https://github.com/ashutoshsinghpr7/wikiskill)
