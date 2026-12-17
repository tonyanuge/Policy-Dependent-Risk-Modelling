# Day 1 — data verification ledger

17 December 2026. Delivery baseline: locked Four_Week_Plan_v1.5.docx (SHA-256 `66bb26f3879b248602fb03eaef55135fc16e46276614721f8ae4f318a3540708`). No change to plan or hypotheses.

Verification target: supplied DAT_Project_Data.zip in the chat execution environment, not the researcher's PC. All 14 raw files match the acquisition manifest's byte lengths and SHA-256 values (188,751,469 bytes total). The Git-tracked manifest and checksum list contain the corresponding expected hashes; use those as the per-file hash register. No raw records have been committed. Counts below are parsed records excluding CSV headers, not cleaned counts.

| File (basename; path in manifest.csv) | Count / structure observed | Licence evidence | Decision / intended use |
|---|---|---|---|
| detail_interaction.zip | 147,004 rows; Interaction ID, Open Time (First Touch), Close Time, Handle Time (secs), Related Incident | Official challenge lists research data and DOI; individual licence not retrieved | Hold for individual terms; candidate E1 arrival and elapsed-time calibration only |
| detail_incident.zip | 46,809 rows; Incident ID, Open/Reopen/Resolved/Close Time, Handle Time (Hours); trailing unnamed header columns | [4TU General Terms of Use](https://data.4tu.nl/articles/_/12692378/1) listed; detailed terms pending | Hold until terms reviewed; E1 only; inspect blank columns |
| detail_incident_activity.zip | 466,737 rows; Incident ID, DateStamp, activity number/type, Assignment Group, Interaction ID | Official challenge lists research data and DOI; individual licence not retrieved | Hold for individual terms; E1 event timing only |
| detail_change.zip | 30,275 rows; Change ID, planned/actual times, record open/close time, related-count fields | Official challenge lists research data and DOI; individual licence not retrieved | Hold for individual terms; E1 context only |
| BPI Challenge 2017_1_all.zip | 31,509 XES traces, 1,202,267 events; time:timestamp, concept:name, lifecycle:transition, EventID, EventOrigin | [4TU General Terms of Use](https://data.4tu.nl/articles/_/12696884/1) listed; detailed terms pending | Hold until terms reviewed; E1 independent workload cross-check |
| train.csv (BANKING77) | 10,003 rows; text, category | [CC BY 4.0; upstream metadata checksum agrees](https://huggingface.co/datasets/PolyAI/banking77/blob/96a234bd25c04939c4a79213eb764ae90e4d0d81/dataset_infos.json) | E2 candidate; retain original split and attribution |
| test.csv (BANKING77) | 3,080 rows; text, category | Same upstream metadata and matching checksum | E2 candidate; preserve held-out partition |
| categories.json | 77 categories | BANKING77 CC BY 4.0; category file snapshot hash verified locally | E2 label reference |
| tau2-bench-1.0.1.zip | 97 banking_knowledge tasks; 698 document JSONs (id, title, content); task schema includes required_documents and evaluation_criteria | Bundled MIT licence; [upstream repository](https://github.com/sierra-research/tau2-bench); embedded data terms not separately verified | E2 candidate; local-only pending data rights review |
| DySQL-Bench-main.zip | 168 ZIP entries; 3 JSON files under verified_qa; bundled MIT text (copyright Sierra 2024) | Embedded licence observed; scope and provenance require review | Optional E2; hold pending rights and task suitability |
| complex_oracle.sqlite | 10 tables; sales 918,843 rows; customers 55,500; read-only quick_check ok | [Database host declares Apache-2.0](https://huggingface.co/datasets/gtysssp/Real-World-SQL-Bench-Databases); constituent source rights unresolved | Optional E2; hold, use disposable copy if approved |
| retail_world.sqlite | 8 tables; Orders 196, OrderDetails 518; read-only quick_check ok | Same host declaration; constituent rights unresolved | Optional E2; hold |
| human_resources.sqlite | 3 tables; location 8, position 4, employee 25; read-only quick_check ok | Same host declaration; constituent rights unresolved | Optional E2; hold |
| DAT_Phase0_Dataset_Starter.zip | 60 accounts, 60 requests, 60 retrieval logs, 60 expected resolutions, 12 policy documents, 6 source rows; generator included | Project-generated fixture; no external licence asserted | E3 engineering prototype only; truth separated; not final dataset |

Official BPI source and all four DOI mappings: https://ais.win.tue.nl/bpi/2014/challenge.html. Individual rights unresolved where landing pages could not be retrieved. No redistribution of source data is authorised by this ledger.

## Outstanding Day 1
- Verify the PC's actual files and Python 3.11 environment using its existing setup; the current requirements.txt pins versions but installation is not proven here.
- Resolve outstanding licence/usage terms and suitability (including timestamp quality and benchmark task compatibility); document exclusion/local-only decisions before modelling.
- Record closest competing research comparison within Phase 0 before claiming originality.
- Keep E1 workload, E2 detection error and E3 simulation separate. Elapsed timestamps are not reviewer labour; repair-success rates are assumptions. No strategy experiments or model fitting performed.

Next planned task after checks: Day 2 E1 profiling and cleaning; do not extend the locked plan.
