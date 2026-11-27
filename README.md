# Inference beyond model classes: Actuarial workflows under the EU AI Act

Supplementary material (code, results and references) to the article of the same title
by Simon Hatzesberger, Maximilian Poretschkin and Anja Bettina Schmiedt. All authors
contributed equally. A link to the article will be added once it is available.

**The final GLM does not describe the whole modelling workflow.** Two companion
notebooks illustrate this argument through the same five workflows: quantile bands (WF1),
selected bands (WF2), tree-derived bands (WF3), human-fixed bands (WF3H),
and conventional covariates plus a learned representation in a GLM (WF4). The aim is explanation,
not maximising predictive quality.

## Read the pair

| | Motor frequency | Health expected costs |
|---|---|---|
| Executed notebook | [motor_poisson.ipynb](notebooks/motor_poisson.ipynb) | [health_tweedie.ipynb](notebooks/health_tweedie.ipynb) |
| Browser reading copy | [Motor HTML](notebooks/motor_poisson.html) | [Health HTML](notebooks/health_tweedie.html) |
| Data | French `freMTPL2freq` | Spanish Mendeley health portfolio, version 4 |
| Response | Claim count / exposure | Claim cost / exposure |
| Final estimator in every workflow | Unpenalised Poisson GLM, log link | Unpenalised Tweedie GLM, log link, fixed power 1.5 |
| WF4 design | WF1 covariates plus 256 frozen pretrained embedding components | WF1 covariates plus four frozen, locally learned neural embedding components |
| Purpose | Familiar actuarial benchmark and pretrained-embedding example | Individual health pricing, the use context named in Annex III 5(c) |

Both notebooks follow the same seven sections, show where the bands come from, and
report deviance, concentration Gini, aggregate observed/expected outcomes and final
GLM parameter counts. Read motor first for continuity with the article. Health is also
self-contained. Neither notebook requires the other's outputs.

In both examples, WF4 retains WF1's exact banded and categorical covariates, appends
the embedding components and jointly refits all final GLM coefficients without a penalty.
This follows the augmentation construction in
[Blier-Wong and Kusmenko (2026), Section 5.3](https://arxiv.org/html/2606.29371v1#S5.SS3).
The notebooks use fixed embedding dimensions and training procedures, rather than
replicating that paper's models or searching for better scores. Both check the combined
design rank, likelihood score and training-likelihood improvement over the nested WF1.
Motor's embedding template also adds area class; health uses the same raw inputs
throughout. Retaining conventional covariates does not remove the learned representation
or establish that test performance must improve.

The final family and estimation criterion are fixed **within each notebook**. The
families and WF4 implementations differ between notebooks, so the pair is not a
controlled comparison of insurance lines, representation methods or absolute deviance
values. Health WF4 illustrates local supervised representation learning; it is not a
replication of motor's pretrained language-model example.

## Health design and simple cleaning

The [Spanish dataset](https://data.mendeley.com/datasets/386vmj2tbk/4), described in
[Scientific Data](https://www.nature.com/articles/s41597-025-06372-z), is released under
CC BY 4.0. We select 2019 individual standard/premium policies and model expected
claim costs, the pure-premium component of pricing. We do not use observed premium
as the target or present issued-policy data as an underwriting rejection sample.

Of 48,599 selected rows, exclude 1,492 with zero exposure (29 with positive costs),
then four with recorded tenure exceeding age by more than one year. Retain 47,103
insureds, including zero-cost observations and large claims. The notebook reports
excluded exposure and costs in [health_cleaning.csv](results/health_cleaning.csv).
It does not invent small exposures, winsorise costs or try to explain anomalies the
public extract cannot resolve.

All health workflows use age, tenure reconstructed at 1 January/inception, product and
channel. Splitting and WF2 cross-validation keep shared policies together. Current-year
claims, services, premium and lapse information are not predictors; clustered/contextual
features are omitted to keep provenance clear. Annual age remains an approximation
to quotation-date age. This is an educational retrospective pricing example.

Tweedie power 1.5 accommodates zero and positive costs without a distribution search.
The notebook fits annualised costs in thousand EUR with exposure weights and checks
the equivalent offset formulation. Its tiny neural model has a fixed architecture
and training budget; the final GLM penalty is exactly zero in all five workflows.

## Run

Use Python 3.12 from this repository:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

On macOS/Linux activate with `source .venv/bin/activate`. Open either notebook, restart
the kernel and run all cells in order. The workbook read and motor WF2/WF4 fits take most
of the runtime. Numerical-library threading is limited to four threads.

Original data are downloaded into ignored `data/` folders or read locally. SHA-256
checksums identify the exact files; changed upstream bytes cause an error. Data are
not redistributed here. For manual health download, place `Dataset of health insurance
portfolio.xlsx` from version 4 in `data/spanish_health_v4/`.

Motor WF4 additionally needs `data/embeddings/motor_text-embedding-3-small_256.npz`.
If the file is missing, the notebook downloads it from the [embeddings-v1 release](https://github.com/simonhatzesberger/inference-beyond-model-classes/releases/tag/embeddings-v1);
it can also be placed there by hand. Without it, the notebook explicitly skips WF4 and runs
the banding examples. Invalid caches fail validation. **Neither notebook makes paid
API calls; health needs no embedding cache.**

## Results and interpretation

- [Results](results/): separate tables, plots and run manifests for motor and health.
- [References](references/README.md): bibliography and source index.

WF3 uses a minimum 5% of training **exposure** per leaf. [article_comparison.csv](results/article_comparison.csv)
checks the rounded values in the article's Table 2 against the executed motor results.
Scores are not forced to match a preferred ordering.

Framework levels are analytical labels, not statutory risk classes. A health dataset
is not itself a high-risk AI system. The AI-system definition, intended purpose and
Article 6 assessment remain distinct. EIOPA's technical annex excludes hybrids from
its assessment; a GLM endpoint alone does not establish eligibility for the proposed
exclusion. Scores do not establish fairness or adequate human supervision.
