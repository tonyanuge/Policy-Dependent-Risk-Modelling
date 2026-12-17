# Dataset references

The project uses the sources below for workload calibration, component evaluation and controlled simulation. Downloaded files are stored locally rather than distributed through this repository. The source links and filenames correspond to the recorded acquisition dated 16 December 2026.

## Environment 1 — Real operational data

### BPI Challenge 2014 (Rabobank Group ICT)

- Provider: Rabobank Group ICT; archived by 4TU.ResearchData.
- Official challenge and documentation: <https://ais.win.tue.nl/bpi/2014/challenge.html>
- Collection DOI: <https://doi.org/10.4121/uuid:c3e5d162-0cfd-4bb0-bd82-af5268819c35>
- Local folder: `data/raw/environment_1/rabobank_2014/`
- Use: Exploratory analysis, arrival patterns and workload calibration. Elapsed processing time is not active reviewer effort. IT incident and change-management traces are not financial policy-failure records.
- Licence: check the licence displayed on each individual 4TU dataset record before redistribution.

| Local filename | Dataset | Official download / DOI landing page |
| --- | --- | --- |
| `detail_interaction.zip` | Interaction details | [Download from 4TU](https://doi.org/10.4121/uuid:3d5ae0ce-198c-4b5c-b0f9-60d3035d07bf) |
| `detail_incident.zip` | Incident details | [Download from 4TU](https://doi.org/10.4121/uuid:3cfa2260-f5c5-44be-afe1-b70d35288d6d) |
| `detail_incident_activity.zip` | Activity log for incidents | [Download from 4TU](https://doi.org/10.4121/uuid:86977bac-f874-49cf-8337-80f26bf5d2ef) |
| `detail_change.zip` | Change records | [Download from 4TU](https://doi.org/10.4121/uuid:d5ccb355-ca67-480f-8739-289b9b593aaf) |

**Citation:** BPI Challenge 2014. (2014). *BPI Challenge 2014* [Dataset collection]. 4TU.ResearchData. https://doi.org/10.4121/uuid:c3e5d162-0cfd-4bb0-bd82-af5268819c35. Cite the individual dataset DOIs above when reporting their analyses.

### BPI Challenge 2017

| Local filename | Official download / DOI landing page |
| --- | --- |
| `BPI Challenge 2017_1_all.zip` | [Download from 4TU](https://doi.org/10.4121/uuid:5f3067df-f10b-45da-b98b-86ae4c7a310b) |

- Local folder: `data/raw/environment_1/bpi_2017/`
- Use: separate loan-application process and workload validation; not a DAT or policy-failure dataset.
- Licence: verify the official dataset record before redistribution.
- Citation: BPI Challenge 2017. (2017). *BPI Challenge 2017* [Dataset]. 4TU.ResearchData. https://doi.org/10.4121/uuid:5f3067df-f10b-45da-b98b-86ae4c7a310b

## Environment 2 — External NLP, RAG and SQL benchmarks

### BANKING77

- Provider: PolyAI and the authors of the associated paper.
- Dataset card: <https://huggingface.co/datasets/PolyAI/banking77>
- Original source: <https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data>
- Local folder: `data/raw/environment_2/banking77/`
- Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as declared on the dataset card.
- Use: Banking intent classification and component error analysis. Preserve the original training/test split (10,003 / 3,080 examples, 77 intents); assess cross-split leakage separately. No historical arrival sequence or verified SQL resolutions is supplied by this dataset.

| Local filename | Direct download |
| --- | --- |
| `train.csv` | [Training data](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/train.csv) |
| `test.csv` | [Testing data](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/test.csv) |
| `categories.json` | [Intent categories](https://raw.githubusercontent.com/PolyAI-LDN/task-specific-datasets/master/banking_data/categories.json) |

**Citation:** Casanueva, I., Temčinas, T., Gerz, D., Henderson, M., & Vulić, I. (2020). *Efficient Intent Detection with Dual Sentence Encoders*. https://arxiv.org/abs/2003.04807

### τ-Bench / τ-Knowledge — banking_knowledge

| Local filename | Direct download |
| --- | --- |
| `tau2-bench-1.0.1.zip` | [Version 1.0.1 source archive](https://github.com/sierra-research/tau2-bench/archive/refs/tags/v1.0.1.zip) |

- Official repository: <https://github.com/sierra-research/tau2-bench>
- Pinned release: <https://github.com/sierra-research/tau2-bench/releases/tag/v1.0.1>
- Local folder: `data/raw/environment_2/tau_banking/`
- Domain path after extraction: `tau2-bench-1.0.1/data/tau2/domains/banking_knowledge/`
- Licence: MIT repository licence (included in the archive); confirm terms for embedded data and dependencies separately.
- Use: Banking policy retrieval and detection error analysis, including tests with outdated or conflicting policies. This is a simulated benchmark, not production banking data. Keep the benchmark version fixed and document any task-definition inconsistencies or grading changes before comparison.
- Citation: *τ-Knowledge: Evaluating Conversational Agents over Unstructured Knowledge* (2026). https://arxiv.org/abs/2603.04370
- Version notes: <https://github.com/sierra-research/tau2-bench/releases>

### DySQL-Bench — SQL evaluation

- Official repository: <https://github.com/Aurora-slz/DySQL-Bench>
- Database repository: <https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/tree/main>
- Local folder: `data/raw/environment_2/dysql_bench/`
- Use: multi-turn text-to-SQL, database mutation, query validation and state comparison. Three database domains are selected for possible use, subject to licensing and suitability checks. The code archive does not contain the SQLite databases.
- Licence: confirm the repository terms and each database's underlying source rights before redistribution; do not assume a repository-level licence covers all constituent data.

| Local filename | Direct download |
| --- | --- |
| `DySQL-Bench-main.zip` | [Code, tasks and evaluation archive](https://github.com/Aurora-slz/DySQL-Bench/archive/refs/heads/main.zip) |
| `complex_oracle.sqlite` | [Retail transaction database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/complex_oracle.sqlite?download=true) |
| `retail_world.sqlite` | [Retail operations database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/retail_world.sqlite?download=true) |
| `human_resources.sqlite` | [Human resources database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/human_resources.sqlite?download=true) |

The upstream `scripts/db_manifest.json` lists the database names and their source repository. Use disposable copies for all mutating SQL; preserve original foreign-key anomalies and record benchmark deviations rather than silently repairing them. AI-generated verification labels are not independently validated ground truth.

**Citation:** *Rethinking Text-to-SQL: Dynamic Multi-turn SQL Interaction for Real-world Database Exploration*. [Published paper (ACL Anthology)](https://aclanthology.org/2026.findings-acl.1654/) · [Preprint](https://arxiv.org/abs/2510.26495).

## Environment 3 — Project-generated synthetic data

| Local filename | Source |
| --- | --- |
| `DAT_Phase0_Dataset_Starter.zip` | Project-generated fixture; no external download URL |

- Local folder: `data/raw/environment_3/synthetic_dat/`
- Generator within archive: `dat_dataset_pilot/generate_pilot.py`.
- Documentation and seed/fixture provenance: `dat_dataset_pilot/README.md` and `dat_dataset_pilot/manifest.json`.
- Reproduce the engineering fixture by extracting the archive, entering `dat_dataset_pilot/` and running `python generate_pilot.py`. The generator is planned for publication with the project code; it is not yet confirmed available in this repository.
- The starter contains 60 fictional accounts and 60 requests. It is not the calibrated confirmatory dataset, and constructed labels are not independently adjudicated outcomes. Keep `evaluation_only/expected_resolutions.csv` separate from observable inputs.
- The full synthetic experiment dataset is pending workload calibration and design approval; no public download exists. Version the generator, configurations, seeds, oracle and validation tests before confirmatory evaluation.

## File versions and licensing

The [manifest](manifest.csv) and [SHA-256 checksums](SHA256SUMS.txt) identify the recorded file versions. All paths are relative to `data/`. The BANKING77 `master`, DySQL-Bench `main` and Hugging Face `main` links may change; exact upstream revisions for these files have not yet been recorded. Compare checksums before using a new download and document any differences.

Individual dataset licences and suitability must be checked before use. A software repository licence does not necessarily cover its bundled data or external databases. No redistribution rights are granted by this project.

E1 and E2 inform the simulation but are not evidence of strategy performance. Component error measurements inform detection-error assumptions only; policy repair-success rates are separately stated assumptions. The full synthetic experiment data will cover four financial domains under the revised research scope (v1.5).

Source links are based on the recorded acquisition references; remote downloads have not been repeated for this revision.
