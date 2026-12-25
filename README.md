# Healthcare Graph Analysis

This project uses graph analysis on synthetic healthcare data. It shows how patients, hospitals and diagnoses connect, which hospitals sit at the centre of the network, and how care moves from one visit to the next.

All data is synthetic. It was generated with Synthea, so no real patients are involved.

## Key findings

- The data holds 1,171 patients, 53,346 encounters and 1,103 healthcare organisations. Patients use about 2.6 hospitals each, and 98% of patients and hospitals are linked into one large network.
- Different measures pick different hospitals. Cambridge Health Alliance serves the most patients (70), but Norwood Hospital ranks in the top ten on all three centrality measures: degree, betweenness and closeness.
- Hospitals form 36 communities of 20 or more nodes, and the communities follow geography. 92% of connections stay inside one community.
- Care is organised around diagnoses. Chronic conditions lead mainly to medication, and normal pregnancy leads mainly to procedures.
- 54% of urgent care visits are followed within 30 days by a visit at a different organisation, compared with 15% of all visits. The data has no referral records, so this is only a rough sign of referral-like movement.
- 52 of 129 diagnoses are never recorded as the reason for a treatment. For most of them, a treatment is recorded at the same visit.

## What the notebook covers

1. Understanding healthcare data
2. Introduction to graph theory
3. Patient journey analysis
4. Graph centrality analysis
5. Community detection
6. Healthcare pathway analysis
7. Findings and interpretation

## What is in this repository

```
healthcare_graph_analysis.ipynb   The full analysis, in one notebook
graphs/                           Interactive network graphs (HTML files)
requirements.txt                  Python packages and versions
```

## Viewing the results

Open the notebook on GitHub to read the analysis. The charts appear as images. GitHub does not run the network graphs inside a notebook, so those cells look empty there. Each graph is saved as an interactive page. Drag the nodes, zoom with the scroll wheel and hover over a node or line for details.

| Graph | What it shows | Notebook part |
|---|---|---|
| [First care graph](https://kduffuor.github.io/healthcare-graph-analysis/graphs/first_care_graph.html) | Four patients with their doctors and hospitals | Part 2 |
| [Directed care graph](https://kduffuor.github.io/healthcare-graph-analysis/graphs/care_digraph.html) | The same patients, with arrows from patient to doctor to hospital | Part 2 |
| [Hospital hub](https://kduffuor.github.io/healthcare-graph-analysis/graphs/hospital_hub.html) | 60 patients of the three busiest hospitals | Part 2 |
| [Patient journey](https://kduffuor.github.io/healthcare-graph-analysis/graphs/patient_journey.html) | One patient's 43 visits, with their providers and hospitals | Part 3 |
| [Community network](https://kduffuor.github.io/healthcare-graph-analysis/graphs/community_network.html) | Links between the 15 largest communities | Part 5 |
| [Diagnosis and treatment network](https://kduffuor.github.io/healthcare-graph-analysis/graphs/pathway_network.html) | Diagnoses and the treatments given for them | Part 6 |

The HTML files are also in the `graphs` folder if you prefer to download them.

## Running it yourself

```
pip install -r requirements.txt
jupyter lab
```

Open the notebook and run all cells. On the first run, the notebook downloads the Synthea sample data into a `data` folder, so it needs an internet connection. The charts use Plotly with Kaleido to save static images. If Kaleido reports that Chrome is missing, run `plotly_get_chrome` once.

## Data

The notebook uses the 1K sample CSV files from Synthea (April 2020). The sample is named for its 1,000 living patients. Adding 171 patients who have died, the files hold 1,171 patients in total. Direct identifiers, such as names, social security numbers and addresses, are removed in Part 1.

## Limitations

- The records are generated from clinical rules, so they show how Synthea models care and not how clinicians behave.
- The patients are simulated residents of Massachusetts, with records ending in 2020. The results do not describe Ontario or current care.
- Almost every organisation has one active provider, so the analysis covers hospitals and not individual doctors.
- There are no referral records, and about a third of treatment records have no diagnosis.

## References

Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *Journal of Statistical Mechanics: Theory and Experiment, 2008*(10), P10008. https://doi.org/10.1088/1742-5468/2008/10/P10008

Hagberg, A. A., Schult, D. A., & Swart, P. J. (2008). Exploring network structure, dynamics, and function using NetworkX. In G. Varoquaux, T. Vaught, & J. Millman (Eds.), *Proceedings of the 7th Python in Science Conference* (pp. 11–15). https://proceedings.scipy.org/articles/TCWV9851/

Walonoski, J., Kramer, M., Nichols, J., Quina, A., Moesel, C., Hall, D., Duffett, C., Dube, K., Gallagher, T., & McLachlan, S. (2018). Synthea: An approach, method, and software mechanism for generating synthetic patients and the synthetic electronic health care record. *Journal of the American Medical Informatics Association, 25*(3), 230–238. https://doi.org/10.1093/jamia/ocx079
