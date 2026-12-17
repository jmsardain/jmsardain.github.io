---
layout: page
title: Robust Text-to-SQL
description: How do LLMs cope with messy databases ?
img: assets/img/projects/robust/results.png
importance: 4
category: fun
# related_publications: true
---

LLMs do quite well on text-to-SQL benchmarks like <a href="https://bird-bench.github.io/">BIRD</a>, where you ask a question in plain English and the model writes the SQL query. 
But real-world databases are rarely clean: column names have typos, abbreviations, or are written in another language. 
In physics, we always check how a result holds up against systematic uncertainties, so I wanted to do the same with LLMs. 

Using the mini dev set of BIRD, I built a pipeline that applies controlled perturbations to the database schemas and measures the accuracy of the model for each type of noise: 
- **Nominal**: the unperturbed schema, used as baseline,
- **Typos**: character changes simulating spelling mistakes,
- **Abbreviations**: common short forms (e.g. "no." for "number"),
- **Synonyms**: alternative words (e.g. "clients" for "customers"),
- **Translations**: round-trip translation through French, introducing paraphrases.

I evaluated GPT-4o-mini and two Qwen models (Qwen2.5-7B-Instruct and Qwen2.5-Coder-0.5B-Instruct): 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/robust/results.png" title="Robustness results" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

GPT-4o-mini holds up well against synonyms and translations, but completely breaks down with typos and abbreviations. 
The Qwen models struggle with every kind of noise, and their accuracy is already low on the nominal schemas. 
Robustness to this kind of noise is still an open problem, and it shows the gap between benchmark accuracy and what you would get on a real database. 

The code is on <a href="https://github.com/jmsardain/robust">GitHub</a>.
