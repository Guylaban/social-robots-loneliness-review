# Social robots and loneliness: review materials

Guy Laban and Dean Ariel

Data and code for the systematic review and meta-analysis. The notebook reproduces the data preparation and analysis in the manuscript and supplement from the data included in this repository. In addition, this repository includes the search strings and the list of papers retrieved from all databases and the decision made by the reviewers to include or exclude. Finally, this repository includes a copy of the registration.

## Contents

| Path | What it holds |
|---|---|
| `analysis.ipynb` | The full analysis, in manuscript order: screening flow and agreement, study characteristics, effect sizes, the three syntheses, sensitivity and small-study analyses, risk of bias and GRADE. Each section names the manuscript or supplement section it reproduces |
| `data/interventions.csv` | The 28 intervention effects (11 controlled, 17 uncontrolled) with the extracted inputs and the route used to compute each effect |
| `data/correlations.csv` | The correlations used for RQ3: 25 from 13 studies for engagement and attribution, and 10 from five studies for the separate analysis of acceptance |
| `data/study_characteristics.csv` | The 53 included studies, their coded characteristics and, for those not pooled, the reason |
| `data/appraisals.csv` | RoB 2, ROBINS-I and MMAT ratings by domain, and the GRADE ratings |
| `data/reviewer_ratings.csv` | Both reviewers' decisions at title and abstract, full text and extraction, in the long format the notebook reads |
| `01_protocol/registration.pdf` | The registration of the review, written after the review was completed |
| `01_protocol/search_strings.pdf` | The full search string for every database, with dates and record counts |
| `01_protocol/search_records.csv` | Every record each database search returned (5,420), with database, search date, title, year and DOI |

Every file that names a study or record carries `doi` and `url` columns. The URL is the DOI
resolver link. A blank DOI means the source database gave none.

## Running it

Python 3.10 or later:

```
pip install -r requirements.txt
jupyter lab analysis.ipynb
```

Run the cells in order with `data/` beside the notebook. The notebook checks its own
inputs as it goes, and each study's effect is recomputed from the extracted statistics and
compared with the stored value.

## Conventions

- Controlled and uncontrolled designs are analysed separately and never pooled together.
- A negative *g* means less loneliness with the robot. For RQ3, a positive *r* means a
  lonelier person attributes more to the robot or engages with it more.
- Publisher PDFs of the included studies are not redistributed. Each study is identified by
  DOI.

## Searches

| Database | Date | Records |
|---|---|---|
| PubMed | 2026-06-06 | 287 |
| Europe PMC | 2026-06-06 | 1,000 |
| Crossref | 2026-06-06 | 200 |
| arXiv | 2026-06-06 | 33 |
| ACM Digital Library | 2026-06-06 | 762 |
| IEEE Xplore | 2026-06-06 | 194 |
| Scopus | 2026-06-06 | 843 |
| Web of Science Core Collection | 2026-07-21 | 738 |
| CINAHL Ultimate | 2026-07-21 | 205 |
| IEEE Xplore (update) | 2026-07-22 | 222 |
| Scopus (update) | 2026-07-22 | 936 |
| **Total** | | **5,420** |

Two further records came from reference lists and citation searching. The search strings are in `01_protocol/search_strings.pdf`.

## Citation

```bibtex
@inproceedings{laban2027loneliness,
  author    = {Laban, Guy and Ariel, Dean},
  title     = {Social Robots and Loneliness: A Meta-Analysis},
  booktitle = {Proceedings of the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27)},
  year      = {2027}
}
```
