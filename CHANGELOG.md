# Changelog

## 1.0.1, 11 December 2026

This release accompanies manuscript revision R12. The mission records, per-case results, verdicts and source digests are unchanged.

- Supplementary Materials 1, 2 and 5 identified original source files by paths inside the authors' project directory. These keys are now identifiers relative to the root of the original source archive. Regenerating the Supplementary Material 1 extract from that archive with the revised `export_monitor.py` reproduces the new manifest and the record file byte for byte.
- The optional original-source modes now take `--source-archive <source-archive-root>`. This replaces `--project-root` in Supplementary Material 2 and `--cowork` in Supplementary Material 3.
- `check_sampling_phase.py` in Supplementary Material 1 reads only its own package directory.
- The two README files of Supplementary Material 1 were translated into English.
- Supplementary Material 2 no longer contains the internal drafting note `MANUSCRIPT_REPRODUCIBILITY_DELTA.md`, and its README no longer refers to local working files. Its pins for Supplementary Material 1 were updated to the new files.
- In Supplementary Material 5, `measurement_helper_sha256` and `prior_portable_sha256` refer to the revised `verify_monitor.py` and the new Supplementary Material 1 archive.

Supplementary Materials 4, 6 and 7 are byte-identical to version 1.0.0. The `INPUT/DESIGN.json` file of Supplementary Material 6 keeps the version 1.0.0 digests of Supplementary Materials 1 and 5, from which its 128 evidence views were derived. The record files used for that derivation, `monitor_records.jsonl` and `TRACES.json`, are identical in both versions.

| Supplementary Material | File | SHA-256 in 1.0.0 | SHA-256 in 1.0.1 |
|---|---|---|---|
| 1 | `D_monitor_portable_20261128.zip` | `70793cd342b4f02a684d12aaf4a7c598b6bd26755c407b21218650a0c9bec67f` | `c59f2216c3da2bcdbdb575a651290004771a04fe73c78ab570a9f0e9e7b250e6` |
| 2 | `D70_paired_evidence_delta_20261128.zip` | `868f171f300eded39f4bb9be1fba0d2b222a8b51568e75149fbd9c04309c492b` | `59fc75d0ebe35aaaccbe23e9d93918b7de54819790ef1c092fd20f7bb9cc4400` |
| 3 | `D_unified_bank16_summary.zip` | `1682ef232a32bbb0cf006ead0cef3e0e0a6847931a5585e51453e752e2ba1dad` | `91de703836a204cbd132148673f1b8311f8d414352033e1301d7825be115c5d2` |
| 4 | `D_nonroutine_record_dispositions.csv` | `201a3a4c6dcc7b03c5b3df495ab67bbb370b8708f82f863be14c2325dba41160` | unchanged |
| 5 | `D_thrust_mission_evidence_20261211.zip` | `ead31aa707eebcdf8ad580bcc77c3964ad56bd3d23031cf32d1792affd3afd9a` | `6e9e2ad6246e71888a03b5748ac6b7e892e29b90c19ba3aecc69f512602d99ef` |
| 6 | `D_TeSSLa_RTLola_evidence_replay_20261211.zip` | `541271e97bededf6e21765486e0c786230aec21e7ae01dddbf4adbab84d8602f` | unchanged |
| 7 | `D_historical_evidence_and_provenance_20261211.zip` | `d83e9800e7e52e42f5859dcc136a1914100917535bd02e1be840853b624e64bf` | unchanged |

## 1.0.0, 11 December 2026

First public release, accompanying manuscript revision R11.
