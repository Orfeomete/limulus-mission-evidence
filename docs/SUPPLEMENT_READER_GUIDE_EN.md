# English reader guide to the D supplementary files

Supplementary Materials 1–3 are the original three research archives. Supplementary Material 4 is an additional CSV table. This guide supplies English instructions because legacy Turkish documentation in Supplementary Material 1 contains character-encoding damage. It does not replace or alter any data, verifier, manifest, source digest or result.

Use Python 3.11 or later. The portable checks below require only the Python standard library. They do not execute the aircraft simulator, load a policy or require NumPy or Torch.

1. Extract `D_monitor_portable_20261128.zip` into a clean directory named `base`.
2. Extract `D70_paired_evidence_delta_20261128.zip` into a sibling directory named `delta`.
3. Extract `D_unified_bank16_summary.zip` into a sibling directory named `bank`.
4. Run these commands from their common parent directory:

```text
python -B base/verify_monitor.py
python -B base/test_monitor.py
python -B base/check_sampling_phase.py
python -B delta/verify_paired_d70.py --base base
python -B delta/test_paired_d70.py
python -B bank/verify_bank16.py
```

Supplementary Material 1 contains 848 JSONL records from two archived episodes, a nominal case and the D70 closure case. Each line declares its case, record kind and schema. Times are integer milliseconds from the world origin; positions are north-east-down metres and core-temperature rises are kelvins. Policy-state samples have a nominal 0.5 s cadence. The package does not contain the complete 10 ms state trajectory or a presentation-video clock.

The source mode uses retained producer extrema and events. The sample modes recompute from the available records. A sampled violation witnesses a breach. Absence of a sampled breach yields `UNDECIDABLE`, not a supported pass. `INVALID_EVIDENCE` is reserved for inconsistent identity, timing, units or event/lifecycle information. The declared inclusive limits are 25 m minimum separation and 25 K maximum core-temperature rise. These are simulation-study thresholds.

The nominal source supports both threshold passes. Its sample-only views remain undecidable. In D70, both source violations are visible in the 0.5 s view and neither is visible in the selected 5 s view. Across ten uniform 5 s phases, separation is witnessed in five phases and undecidable in five. Uniform phases miss the thermal violation. Appending the exact 213.13 s world-end snapshot witnesses that thermal violation in every phase. The phases reuse the same episodes.

Supplementary Material 2 retains 427 matching complete-row fingerprints after omission of only the network probability vectors, together with the actual two sets of probability vectors. They differ in 286 rows. The optional original-source mode recomputes the complete comparison; portable checking alone verifies the supplied fingerprints and probability arrays. The same-seed executions add no independent case.

Supplementary Material 3 contains summaries for eight nominal and eight closure development worlds, their original RESULT/COMMIT digests and the bank-acceptance digest. It records fixed network weights, zero optimizer steps and 21 guidance-assisted decisions. It is not a held-out bank or evidence of PPO gain. When authorised access to the original archive is available, its digests can be checked with:

```text
python -B bank/verify_bank16.py --cowork <path-to-original-_COWORK>
```

The optional D70 original-source comparison is:

```text
python -B delta/verify_paired_d70.py --base base --project-root <authorised-project-root>
```

Archive SHA-256 identities:

| Material | Archive | SHA-256 |
|---|---|---|
| 1 | `D_monitor_portable_20261128.zip` | `70793cd342b4f02a684d12aaf4a7c598b6bd26755c407b21218650a0c9bec67f` |
| 2 | `D70_paired_evidence_delta_20261128.zip` | `868f171f300eded39f4bb9be1fba0d2b222a8b51568e75149fbd9c04309c492b` |
| 3 | `D_unified_bank16_summary.zip` | `1682ef232a32bbb0cf006ead0cef3e0e0a6847931a5585e51453e752e2ba1dad` |

These checks do not reconstruct missing intermediate states, establish continuous-time aircraft safety or protect against coordinated malicious replacement of both data and declared hashes. The complete simulator, weights and raw project archive are not included.

## Supplementary Material 4. Non-routine execution records

Open D_nonroutine_record_dispositions.csv as a UTF-8 comma-separated text file. Each row corresponds to one scheduled policy and condition. BC means imitation, CENTRAL means centralised PPO and FED means federated PPO. T01–T04 are isolated thrust-loss conditions. C01 and C02 combine wind and thrust loss. Each condition was shared by the three policies.

The table identifies the source record for each entry by its SHA-256 digest. A completed run also has a completion-receipt digest. For an incomplete run, the table reports the aircraft-level terminal and the last complete joint decision. The available aircraft terminal rules out a safe mission, but a complete joint trajectory and verified exposure are unavailable. For C01, the three entries refer to one decision file. Blank cells indicate that the corresponding value does not apply to that type of record. No simulated flight corresponds to a C01 entry.

The original supplement filenames and frozen receipts retain their historical numbering. For example, D70_REFERENCE11_RECEIPT.json supports reference [10] in this manuscript. The four supplementary materials keep their original item numbers.
