---
layout: page
title: Graph-RAG for Scientific Q&A
description: What if retrieval followed citations instead of just embeddings ?
img: assets/img/projects/graphRAG/graph.png
importance: 1
category: LLMs
# related_publications: true
---

Usual RAG pipelines rely on vector search: embed the documents, embed the question, grab whatever is closest. 
That works well most of the time, but in scientific literature "semantically close" is not always "relevant". 
As a physicist, I know that the papers that actually matter are usually the ones connected through citations. 
So I wanted to build a RAG where the retrieval follows those connections. 

The idea is simple. Given a query, I run an arXiv search and keep a handful of papers. 
Each paper is converted from pdf to text to extract its references (for now, only the arXiv ones). 
Every paper becomes a node in a knowledge graph, with its metadata and abstract as node features, and the edges encode citations and shared entities. 
The retrieval is then done by traversing the graph, and the context collected along the way is passed to an LLM to answer the question. 

Here is an example of the graph built from only 3 initial arXiv results. Each cluster is one of the initial papers surrounded by its references, and the links between clusters are the papers they have in common: 

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/graphRAG/graph.png" title="Citation graph" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

I compared the answers from a vector-based retrieval (using only the text of the nodes) and from the graph traversal. 
The graph approach retrieves context that is structurally relevant, staying within the same subfield and following citation chains, 
while the vector search sometimes pulls in papers that sound similar but are topically off. 

There is still a lot to improve. Extracting references from pdf-to-text misses quite a few of them, and something like the Connected Papers API would do a better job. 
The hardest part is the metric: deciding which answer is more relevant really needs an expert, and semantic similarity scores don't capture that well. 

The code is on <a href="https://github.com/jmsardain/graphRAG">GitHub</a>.
