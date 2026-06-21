# Accorma RGAA Corpus

Labeled test-case corpus used to evaluate LLM-augmented accessibility conformance
testing against the RGAA 4.1 referential, as described in the paper *"[paper title —
see CITATION.cff]"* (Ndiaye & Chifu, 2026).

## Contents

```
cases/<id>/page.html      # the HTML test page
cases/<id>/labels.json    # ground-truth labels and metadata for that page
```

1,435 cases, each targeting one or more of the 33 RGAA 4.1 criteria that are
judgment-dependent ("ia") rather than fully mechanizable by axe-core alone.
Balanced to at least 20 cases per polarity (conforming / non-conforming) for
every targeted criterion.

| Source | Count | Description |
|---|---|---|
| `act-r` | 135 | Adapted from official [W3C ACT Rules](https://www.w3.org/WAI/standards-guidelines/act/rules/) test cases. Each retains `actRule`, `actTestcaseId`, and `actUrl` pointing to the original W3C source. |
| `seeded` | 1,300 | Synthetic pages authored for this study to cover criteria and polarities underrepresented in the ACT corpus. |

## `labels.json` schema

```json
{
  "id": "act-0va7u6-neg-v1",
  "source": "act-r",
  "description": "Human-readable description of the case",
  "targetCriteria": ["1.8"],
  "labels": { "1.8": "non-conforming" },
  "heldOut": false,
  "actRule": "0va7u6",
  "actTestcaseId": "80ff3d6a9f2de0b2b9f179a13d91d47ce8c9ab26",
  "actUrl": "https://www.w3.org/WAI/content-assets/wcag-act-rules/testcases/0va7u6/80ff3d6a9f2de0b2b9f179a13d91d47ce8c9ab26.html"
}
```

- `targetCriteria` — RGAA 4.1 criterion number(s) this case is designed to exercise.
- `labels` — gold verdict per targeted criterion (`conforming` / `non-conforming`).
- `heldOut` — partition flag used during the original study (646 cases marked
  `true`, 789 `false`). It records which cases were withheld from the exploratory
  evaluation runs reported in the paper, to serve as a contamination probe for a
  planned confirmatory run. **This release publishes both partitions in full.**
  Anyone reusing this corpus for a similar contamination check will need to draw
  a fresh held-out split, since the original partition is now public and can no
  longer serve that purpose.
- `actRule` / `actTestcaseId` / `actUrl` — present only for `act-r` sourced cases;
  link back to the original W3C ACT Rules test case.

## License

- **Data and `seeded` test pages**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see `LICENSE`.
- **`act-r` test pages**: adapted from W3C ACT Rules test cases; original W3C
  licensing terms apply to those 135 pages (see each case's `actUrl`).

## Citing this corpus

```
Ndiaye, Akhmadou. (2026). Accorma RGAA Corpus (1.0.0) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.20785145
```

See also `CITATION.cff`.

## Provenance

Generated as part of an M2 MIAGE research project (Aix-Marseille Université) on
LLM-augmented accessibility conformance testing. Corpus construction and labeling
methodology are described in Section 4.3 ("Corpus and ground truth") of the paper.
