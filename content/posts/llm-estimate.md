---
title: "Can I run Qwen 3.5 on my Mac"
date: 2026-12-21T22:04:19+05:30
draft: true
---

I am currently working on a feature where I have to identify the meals from a meal's image for my app [Trendline](https://x.com/data_question/status/2132928685002850673). According to claude, VLM (vision language models) are the best fit for it and looking at their sizes, I had a natural question of: 

> How the hell am I going to run this on my mac?

### Nomenclature

Let's start with the naming scheme first. On hugging face the models are named as `Qwen3.5-397B-A17B`. The first two are self explanatory, the model family and version. `397B` is the total number of parameters in the model and `B` is for `billion`. `A17B` reads as `active 17 billion parameters`. The `A or (active)` indicates that it's a mixture of expert model. You will also see models named like `Qwen2.5-7B-Instruct` or `gemman-2-9b-it`, the `Instruct` or `it` means that the model is instruction tuned. To our question, the number of parameters is important. 

### Calculation

I have a macbook pro with M5 chip, 24GB RAM and 1TB hard disk. Given this RAM and chip, I wasn't sure if I will be able to run `Qwen` models or not. `Qwen3.5-9B` looks like a candidate which can easily run on this machine but I wanted to try `Qwen3.5-27B`. 

At 9 billion parameters the size of the model will be: 9GB at 8 bit precision (9 billion * 1 byte). At 16 bit it will be roughly 18GB. 
