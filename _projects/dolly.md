---
layout: page
title: Fine-Tuning vs RAG with Mistral-7B
description: Should you fine-tune, retrieve, or both ?
img: assets/img/projects/dolly/results.png
importance: 3
category: LLMs
# related_publications: true
---

Two ways come up all the time when you want an LLM to do better on a task: fine-tune it, or give it the right context with retrieval. 
I wanted to see for myself what each one actually brings, so I set up a small experiment with Mistral-7B and the <a href="https://huggingface.co/datasets/databricks/databricks-dolly-15k">Dolly 15k dataset</a> from Databricks. 

I compared four configurations: 
- the base Mistral-7B,
- the base model with a RAG pipeline,
- Mistral-7B fine-tuned on Dolly 15k,
- the fine-tuned model with RAG.

To evaluate them, I used two metrics: the F1 score, which measures token-level overlap with the reference answer, and BERTScore, which captures how semantically close the prediction is to the truth. 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/dolly/results.png" title="Dolly results" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

The two techniques help in different ways. Fine-tuning gives the best token-level accuracy, while adding RAG improves the semantic similarity and the factual grounding of the answers. 
The fine-tuned model with RAG ends up with the best BERTScore, and it is the best trade-off overall. 
The differences are small though, so this is more a hint of a trend than a definitive answer. 

The code is on <a href="https://github.com/jmsardain/dolly">GitHub</a>.
