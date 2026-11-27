# References

Bibliography of the article, with full records in [`references.bib`](references.bib).
The documents themselves are not redistributed here; the records give their DOIs or URLs.
Reference *numbers* differ between versions of the article, so documents are identified
here by their **BibTeX keys**, which are those of the article's bibliography. Sources
marked "not cited" are background for the notebooks.

## Legislation and Commission guidance

| Source | BibTeX key | Role |
|---|---|---|
| Regulation (EU) 2024/1689 (AI Act) | `AIAct2024` | Annex III point 5(c); Article 3(1) definition; Article 6 |
| Regulation (EU) 2026/1744 (Digital Omnibus on AI) | `Omnibus2026` | Deferral of high-risk obligations to 2 December 2027; not cited in the article |
| European Commission (2025) | `ECDefGuidelines2025` | Commission view that linear/logistic regression may fall outside |
| European Commission (2026) | `ECHighRiskDraft2026` | Draft high-risk classification guidelines (general part and Annex III use cases); timetable to end of 2026; not cited in the article |

## Supervisory and professional positions

| Source | BibTeX key | Role |
|---|---|---|
| EIOPA, letter of 13 April 2026 | `EIOPALetter2026` | Proposed exclusion of "systems relying solely on GLMs … and GAMs" |
| EIOPA, technical annex (2026) | `EIOPAAnnex2026` | Article 7(2) reasoning; "hybrid models" left undefined |
| EIOPA, letter of 10 July 2026 | `EIOPAFurtherLetter2026` | Further input, transmitting the technical annex |
| DAV (2025) | `DAVErgebnisbericht2025` | DAV committee's earlier analysis |
| DAV (2026) | `DAVPosition2026` | Definitional route; "professionally pre-specified" criterion |
| AAE (2026), consultation response | `AAEResponse2026` | GLMs outside the definition; actuarial sign-off as human oversight |
| AAE (2026), note to the AI Office | `AAENote2026` | Premise stated explicitly; risk located in data and feature engineering |

## Academic literature

| Source | BibTeX key | Role |
|---|---|---|
| Poretschkin and Naeven (2026) | `Poretschkin2026` | The inference-level framework (Levels 0–4) |
| Blier-Wong and Kusmenko (2026) | `BlierWong2026` | Section 5.3: conventional covariates plus embeddings in a GLM (WF4) |
| Blier-Wong et al. (2021) | `BlierWong2021` | Background on the two-step representation-then-GLM scheme; not cited in the article |
| Wüthrich and Merz (2023) | `Wuthrich2023` | Preprocessing of freMTPL2freq; open access |
| Devriendt et al. (2021) | `Devriendt2021` | Penalised band merging (WF2) |
| Frees, Meyers and Cummings (2011) | `Frees2011` | Ordered Lorenz curve and Gini index used in the notebooks; not cited in the article |
| Ebers (2025) | `Ebers2025` | Breadth of the AI-system definition (his Section III.6): no threshold for autonomy, adaptiveness not required |

`CASdatasets` supplies the motor data. The health companion uses the
[Spanish health portfolio, version 4](https://data.mendeley.com/datasets/386vmj2tbk/4)
(`SpanishHealthV4`, CC BY 4.0), described by
[Lledó, Espinosa and Pérez](https://www.nature.com/articles/s41597-025-06372-z)
(`Lledo2026`, *Scientific Data* 13, 54). The notebooks download the original data and
verify their checksums; no data files are stored in this repository.
