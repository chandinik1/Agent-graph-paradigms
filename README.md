# Choosing the Right Graph for Your AI Agent

A technical writeup on three graph approaches for AI agents — deterministic Knowledge Graphs, GraphRAG, and Vector RAG — and how they combine in a causal diagnostic system built on Pearl's Ladder of Causation.

## What this covers

1. **The three graph approaches** — what Vector RAG, GraphRAG, and a deterministic KG each actually do, and the single question each one answers well
2. **Pearl's causal ladder** — how the pipeline maps to Observe (Rung 1), Intervene (Rung 2), and Counterfactual (Rung 3)
3. **Building the KG deterministically** — tag lookups, string splits, a four-entry status dict; no LLM involved
4. **Causal discovery: PC, GES, FCI** — how the PC algorithm deletes edges via Fisher-Z conditional independence tests, how GES orients them by BIC, and how FCI detects latent confounders
5. **The What-If engine** — Pearl's do-calculus implemented as three steps: mutilate the graph, learn OLS weights from fleet data, propagate through topological order
6. **The agent** — why this system uses full context injection rather than query-time retrieval, and when that breaks down

## Core argument

> Vector RAG answers "A sounds like B."  
> GraphRAG answers "A is connected to B."  
> A deterministic KG + causal discovery answers "A causes B."

The choice of graph technique depends entirely on the nature of your input and the questions you need to answer. When input is structured and the question is causal, statistical causal discovery (PC/GES/FCI) over a deterministic KG outperforms both RAG approaches — neither of which can produce directed causal edges.

## Stack

- `causal-learn` — PC, GES, FCI algorithms
- `networkx` — Knowledge Graph as `nx.DiGraph`
- `numpy` / `pandas` — feature matrix and OLS regression
- LLM (GPT-4 class) — agent reasoning over serialised context

## References

- Pearl, J. (2009). *Causality*. Cambridge University Press.
- Spirtes, P., Glymour, C., Scheines, R. (2000). *Causation, Prediction, and Search*. MIT Press.
- [causal-learn](https://github.com/py-why/causal-learn)

## Publishing

This is a single `index.html` file with no dependencies, no build step, and no framework.

To publish on GitHub Pages:
1. Create a repository named `yourusername.github.io`
2. Upload `index.html` to the root
3. Go to Settings → Pages → Source: Deploy from branch → main → / (root) → Save
4. Live at `https://yourusername.github.io` within ~60 seconds
