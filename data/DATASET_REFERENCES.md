# Dataset references

**Project:** Policy-Dependent Risk Modelling in Intelligent Financial Data Operations  
**Project folder:** `Policy-Dependent-Risk-Modelling`  
**Research protocol:** Version 1.3  
**Reference register updated:** 16 December 2026

This register documents the 14 source files in the local `DAT_Project_Data.zip` acquisition package: 13 external files and one project-generated starter archive. Keep the datasets locally and publish this register, the manifest, checksums and permitted reconstruction code in Git. External sources retain their respective attribution and licence requirements; the project licence does not supersede them.

## Environment 1 — Real operational data

### BPI Challenge 2014 (Rabobank Group ICT)

- Provider: Rabobank Group ICT; archived by 4TU.ResearchData.
- Official challenge and documentation: <https://ais.win.tue.nl/bpi/2014/challenge.html>
- Collection DOI: <https://doi.org/10.4121/uuid:c3e5d162-0cfd-4bb0-bd82-af5268819c35>
- Local folder: `data/raw/environment_1/rabobank_2014/`
- Use: SQL reconciliation, exploratory analysis, arrival forecasting, workload and handling-time calibration. IT incident and change-management traces are not mortgage-servicing request or financial policy-failure records.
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
- Use: English banking-intent classification, NLP, clustering and model evaluation. Preserve the original training/test split (10,003 / 3,080 examples, 77 intents); assess cross-split leakage separately. No historical arrival sequence or verified SQL resolutions is supplied by this dataset.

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
- Use: banking policy retrieval, RAG, tool-use and account-state evaluation. This is a simulated benchmark, not production banking data. Keep the benchmark version fixed and document any task-definition inconsistencies or grading changes before comparison.
- Citation: *τ-Knowledge: Evaluating Conversational Agents over Unstructured Knowledge* (2026). https://arxiv.org/abs/2603.04370
- Version notes: <https://github.com/sierra-research/tau2-bench/releases>

### DySQL-Bench — SQL evaluation

- Official repository: <https://github.com/Aurora-slz/DySQL-Bench>
- Database repository: <https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/tree/main>
- Local folder: `data/raw/environment_2/dysql_bench/`
- Use: multi-turn text-to-SQL, database mutation, query validation and state comparison. Only three of the available database domains are included in the current project scope. The code archive does not contain the SQLite databases.
- Licence: confirm the repository terms and each database's underlying source rights before redistribution; do not assume a repository-level licence covers all constituent data.

| Local filename | Direct download |
| --- | --- |
| `DySQL-Bench-main.zip` | [Code, tasks and evaluation archive](https://github.com/Aurora-slz/DySQL-Bench/archive/refs/heads/main.zip) |
| `complex_oracle.sqlite` | [Retail transaction database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/complex_oracle.sqlite?download=true) |
| `retail_world.sqlite` | [Retail operations database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/retail_world.sqlite?download=true) |
| `human_resources.sqlite` | [Human resources database](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases/resolve/main/human_resources.sqlite?download=true) |

The included upstream `scripts/db_manifest.json` confirms these three database names and their source repository. Use disposable copies for all mutating SQL; preserve original foreign-key anomalies and record benchmark deviations rather than silently repairing them. AI-generated verification labels are not independently validated ground truth.

**Citation:** *Rethinking Text-to-SQL: Dynamic Multi-turn SQL Interaction for Real-world Database Exploration*. [Published paper (ACL Anthology)](https://aclanthology.org/2026.findings-acl.1654/) · [Preprint](https://arxiv.org/abs/2510.26495).

## Environment 3 — Project-generated synthetic data

| Local filename | Source |
| --- | --- |
| `DAT_Phase0_Dataset_Starter.zip` | Project-generated fixture; no external download URL |

- Local folder: `data/raw/environment_3/synthetic_dat/`
- Generator within archive: `dat_dataset_pilot/generate_pilot.py`.
- Documentation and seed/fixture provenance: `dat_dataset_pilot/README.md` and `dat_dataset_pilot/manifest.json`.
- Reproduce the engineering fixture by extracting the archive, entering `dat_dataset_pilot/` and running `python generate_pilot.py`. Publish the generator and permitted small fixture with the project code rather than relying on a private chat attachment.
- The starter contains 60 fictional accounts and 60 requests. It is not the calibrated confirmatory dataset, and constructed labels are not independently adjudicated outcomes. Keep `evaluation_only/expected_resolutions.csv` separate from observable inputs.
- The full synthetic experiment dataset is pending Phase 0 calibration and approval; no public download exists. Version the generator, configurations, seeds, oracle and validation tests before confirmatory evaluation.

## Optional source — not in the 14-file package

[Help Desk Tickets v3](https://data.mendeley.com/datasets/btm76zndnt/3) (Mendeley Data). Supplementary workload calibration only if Phase 0 identifies a gap; not required for reconstructing the current acquisition package. Verify the licence at acquisition.

## Reproducibility and Git policy

1. Save each file to the local folder indicated above, preserving its original filename. For DOI links, download the corresponding archive from the landing page.
2. Compare downloads against `data/manifest.csv` and `data/SHA256SUMS.txt` (paths in both files are relative to `data/`). Keep raw files immutable; extract and process separately.
3. Record upstream commit IDs or dataset revisions when known. The BANKING77 `master`, DySQL-Bench `main` and Hugging Face `main` links are mutable; the exact historical revisions of the acquired files are not recorded here. A changed checksum requires investigation, not automatic acceptance. ZIP packaging metadata can also change the checksum without changing extracted contents.
4. Commit this Markdown register, manifest, checksum list, data dictionaries and permitted reconstruction scripts. Exclude raw archives, SQLite databases, full synthetic data and processed data from Git. Check individual licences before publishing any source-derived sample.
5. Keep E1 operational traces, E2 benchmark data and E3 synthetic data separate. Report results separately in accordance with research protocol v1.3.

## Acquisition snapshot — SHA-256

The following hashes and byte counts were verified against all 14 files in the supplied acquisition ZIP on 16 December 2026. They identify the local snapshot; they do not prove upstream authenticity or licence compliance.

| Path relative to `data/` | Bytes | SHA-256 |
| --- | ---: | --- |
| `raw/environment_1/rabobank_2014/detail_interaction.zip` | 2,626,279 | `b327d562fda0733883caa50c91d3c9eef69f22c7514c1729748afb2f6063c138` |
| `raw/environment_1/rabobank_2014/detail_incident.zip` | 1,719,126 | `97575c7093736ebe22af6e2e4508dac5ad8925bd64b1894d5f5458a5e2943cf1` |
| `raw/environment_1/rabobank_2014/detail_incident_activity.zip` | 4,468,512 | `c68501482902a9ad1a41416555c69b094bfff4cb73f9ea4992e1afa30115cd4f` |
| `raw/environment_1/rabobank_2014/detail_change.zip` | 595,400 | `2ca01728a1ca91e283e4fe034435c1924f1077198ec77371bdd5447c28a2bbe8` |
| `raw/environment_1/bpi_2017/BPI Challenge 2017_1_all.zip` | 29,666,600 | `63779d5c4701d9d4b71cc9a4fa9e7bd9aa3310dc4a1def349a6a89da78d5b7ee` |
| `raw/environment_2/banking77/train.csv` | 839,073 | `b06e26ac675513959a63135f11b94ea7786ed02da65db93a5650d8838cbc664b` |
| `raw/environment_2/banking77/test.csv` | 239,961 | `d12d6e3bc4c3103966ae786dc435913c0c563dfa328f5a3646d0e62cfeeb474d` |
| `raw/environment_2/banking77/categories.json` | 2,036 | `53261da888122daf2d120d925458631d9619e15d82e56052e7a42e535ce32b63` |
| `raw/environment_2/tau_banking/tau2-bench-1.0.1.zip` | 92,769,984 | `6e4c2e706a82c78eb2846a1e8b5db6c92b38a3c664eb12fb9fefe4dbc044e0ae` |
| `raw/environment_2/dysql_bench/DySQL-Bench-main.zip` | 1,247,770 | `dc35ff44d8906509d9c45a44bce257322b52751dd5951bc607a8e246caf85af1` |
| `raw/environment_2/dysql_bench/complex_oracle.sqlite` | 54,472,704 | `2244dbd99d5205941353024332eb62b1754d3383bcd7c8c20361344d736be00c` |
| `raw/environment_2/dysql_bench/retail_world.sqlite` | 65,536 | `90ac33a038f95e9f2fae7ed4782b3bbe5e65ee94b7df5422915a745419f77d33` |
| `raw/environment_2/dysql_bench/human_resources.sqlite` | 28,672 | `9cc6021a63b07908765954f922f86c4f335706a54b956e7c401f8f0c23aaa6f2` |
| `raw/environment_3/synthetic_dat/DAT_Phase0_Dataset_Starter.zip` | 9,816 | `00d31d24fde3b082d48d3e158fe7d44e0af9c1f9deca9e849c74b793c13d5c37` |

## Verification limitations

Official catalogue listings, challenge DOI mappings, benchmark repository references and the local acquisition manifest were consulted. Individual remote binary downloads were not repeated during this register update. Some links are source landing pages, and direct downloads may change or require access through the provider's interface. Dataset-specific rights and formal research suitability remain Phase 0 checks. No external download URL is claimed for the project-generated dataset.
