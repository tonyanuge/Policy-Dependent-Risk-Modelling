# TraceLogic DAT research data — acquisition package

Project: Policy-Dependent Risk Modelling in Intelligent Financial Data Operations (v1.3; Phase 0).

Extract the outer ZIP into the project root. It contains a top-level `data/` directory. Back up any existing data folder before merging; do not delete existing files. All 14 source files are preserved byte-for-byte, with original names. The three environments are separate. No data has been cleaned or modified and the inner source ZIPs remain compressed. `manifest.csv` and `SHA256SUMS.txt` document the raw files relative to `data/`.

## Layout and use
- `raw/environment_1/rabobank_2014/`: four operational archives for EDA and workload calibration.
- `raw/environment_1/bpi_2017/`: lending event log archive for separate validation.
- `raw/environment_2/banking77/`: original training/testing split and labels.
- `raw/environment_2/tau_banking/`: pinned banking benchmark archive.
- `raw/environment_2/dysql_bench/`: benchmark archive and three selected SQLite source databases. Execute benchmark mutations only against disposable copies. Other ten domains are outside the current acquisition scope.
- `raw/environment_3/synthetic_dat/`: small engineering starter dataset, not the calibrated final research dataset.

Keep extracted/processed outputs separate from these originals. The full synthetic experiment dataset is not yet generated. Licensing, source suitability and benchmark execution remain Phase 0 checks. This package does not assert production data validity or research readiness.

## Duplicate uploads excluded
`DAT_Phase0_Dataset_Starter(1).zip` is byte-identical to the included starter archive. The following separately uploaded JSON files are byte-identical to entries inside the included DySQL-Bench archive; no unique content is omitted:

| Uploaded filename | Archive entry |
| --- | --- |
| `ddl_dbv2_gpt41_0722_multiTurn_500 (1).json` | `DySQL-Bench-main/test_output_data/extract_qa/ddl_dbv2_gpt41_0722_multiTurn_500.json` |
| `ddl_dbv2_gpt41_0722_multiTurn_500.json` | `DySQL-Bench-main/test_output_data/generated_qa/ddl_dbv2_gpt41_0722_multiTurn_500.json` |
| `refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json (2).json` | `DySQL-Bench-main/test_output_data/extract_qa/refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json` |
| `refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json` | `DySQL-Bench-main/test_output_data/generated_qa/refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json` |
| `split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json` | `DySQL-Bench-main/test_output_data/verified_qa/split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json` |
| `split_verify_refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json.json.json` | `DySQL-Bench-main/test_output_data/verified_qa/split_verify_refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json.json.json` |
| `verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json` | `DySQL-Bench-main/test_output_data/verified_qa/verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json` |
| `verify_refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json.json` | `DySQL-Bench-main/test_output_data/generated_qa/verify_refine_split_verify_ddl_dbv2_gpt41_0722_multiTurn_500.json.json.json.json.json` |
