# asphalt-topics-stage

Staging build of the **FHWA asphalt pavement guides** wiki: concept pages synthesized from three
FHWA guides. The concepts come from topic modelling (step 3 of llm-wiki-ui).

Live: https://ig0r.github.io/asphalt-topics-stage/

| What | Where |
|---|---|
| Concept hierarchy (91 concept pages) | `index.html` |
| Formula cards (rendered formula, symbols, source check) | 13 blocks on 11 pages |
| Calculators for those formulas | `_apps/` (10) |
| Sources | FHWA-HIF-15-002 *Towards Sustainable Pavement Systems: A Reference Document* (2015); FHWA-HRT-07-052 *LTPP Laboratory Materials Testing and Handling Guide* (2007); FHWA-HIF-22-011 *Recycled Tire Rubber: Hybrid GTR Binders and Dry Added GTR* (2021) |
| Known (2026-12-02 build) | References are full citations without links (llm-wiki-tools issue #218) |

## How this repo is produced

Generated; do not hand-edit the HTML. It is a copy of step 13 (html) of the llm-wiki-ui run `test`,
`21-concept-hierarchy-reorg-visual-tabular-fig-ada-formulas-html`, without the `.complete` marker.
`.nojekyll` keeps GitHub Pages from dropping `_apps/`. A sibling build of the same guides, with
concepts from the concept detector instead, is https://ig0r.github.io/asphalt-detector-stage/.

## Sources

The guide extractions behind these pages are **not republished here**; the pages carry figures and
tables from the guides where they apply.

Draft status: nothing here substitutes for the FHWA guides themselves.
