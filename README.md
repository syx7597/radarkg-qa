# RadarKG-QA-499 & Strategy-Routed GraphRAG

Benchmark, knowledge graph, and reference code for two papers on
knowledge-graph question answering (KGQA) over a radar / electronic-warfare
domain:

1. **Beyond Top-K: A Typed Operator Suite for Answer-Geometry Mismatches in
   Knowledge Graph Question Answering** — the method.
2. **A Strategy-Routed, Auditable Decision-Support System for Radar
   Electronic-Warfare Intelligence Analysis** — the applied system.

The central claim: top-$K$ retrieval embeds an *answer-geometry* assumption
that fails on enumeration, intersection and complement queries; we replace it
with six typed retrieval operators, each derived from a query class's
information requirement and selected by a lightweight LLM dispatcher.

## What's in here

| Path | Contents |
|------|----------|
| `evaluation/qa_500.json` | **RadarKG-QA-499**: 499 bilingual (ZH/EN) questions across 11 types, with machine-verifiable gold answers, constraints, and expected strategy. |
| `evaluation/bilingual_stress_OOD.json` | 26-question out-of-distribution bilingual stress subset. |
| `graphrag_index/merged_triples.json` | **RadarKG-v2** knowledge graph: 16,513 triples, ~4,827 entities, 98 relations + attributes. |
| `KG_SCHEMA.md`, `EW_SCHEMA.md` | Schema documentation. |
| `data/ew/` | EW countermeasure data: `doctrine_map.json` (17 jamming / 16 ECCM techniques, 14 rules), `threat_radars.json` (89 SAM/IADS radars), `threat_profiles.json` (650 profiles), `documented_cases.json` (4 historical SEAD cases), `ew_systems.json`, `counter_edges.json`. |
| `qa_strategy_pipeline.py`, `qa_router.py`, `qa_rog_baseline.py`, `graphrag_retriever.py`, `reranker.py`, `entity_normalizer.py`, `lexicon/` | Core retrieval engine: six typed operators, dispatcher, hybrid baseline, bilingual alias layer. |
| `agent/` | Plan-execute-verify agent, provenance-tagged reporting, EW advisor & wargame, and evaluation scripts. |
| `experiments/` | Evaluation harnesses (main 3-way, oracle dispatcher, ablations, cost/latency, cross-domain probes, bootstrap CIs). |

## Benchmark at a glance

499 questions: single_hop 80, two_hop_bridge 80, relation_inverse 50,
agg_count 50, agg_enum 50, attr_filter 50, negation 40, set_compare 40,
three_hop_chain 30, unanswerable 20, distractor 9. Gold answers are computed
from the KG's ground-truth content independently of any system under test.

## Reproducing key results

Requires Python 3.10+ and a DeepSeek API key (the LLM dispatcher / parser /
answerer; the knowledge graph itself is queried deterministically):

```bash
pip install -r requirements.txt
export DEEPSEEK_API_KEY=your_key_here     # Windows: set DEEPSEEK_API_KEY=...

# EW countermeasure module: doctrine fidelity (16/16) + 650-profile invariants
python agent/eval_ew.py

# Report auditability: citation coverage + LLM-summary grounding
python agent/eval_report_faithfulness.py

# Main 3-way QA evaluation (Baseline / RoG-style / Strategy) on all 499 Q
python experiments/run_e2e_3way_qa500_full.py
```

`agent/eval_ew.py` is fully deterministic (no API needed). The QA evaluation
calls the LLM dispatcher/answerer and therefore needs the API key.

## Data provenance & license

- **Code**: MIT License (`LICENSE`).
- **Data / annotations** (benchmark, KG compilation, EW doctrine map): CC BY 4.0.
  The knowledge graph is compiled from open and public-domain sources —
  Wikidata (CC0), Wikipedia (CC BY-SA), and public-domain U.S. government
  documents (e.g., DTIC Worldwide Equipment Guide). Upstream sources retain
  their own licenses. EW doctrine is encoded from open-source references
  (Adamy *EW 101*, Schleher, radartutorial.eu, GlobalSecurity, Air Power
  Australia); efficacy judgments are heuristic, doctrine-level annotations
  labeled "non-measured" and are intended for research/education only.

## Citation

See `CITATION.cff`. Please cite the relevant paper(s) above.
