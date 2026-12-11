# Preserving Mission Judgements Under Temporal Downsampling in Multi-Aircraft eVTOL Simulation

Code and supplementary material for the manuscript of the same title by Mete Cantekin and İbrahim Furkan İnce.

The manuscript examines how temporal downsampling of multi-aircraft eVTOL simulation records changes the evidence available for separation, thermal and mission-outcome judgements. A record contract binds each judgement to its source, aircraft, time domain, units and terminal scope, and keeps an explicit undecidable outcome when sparse observations cannot support a conclusion.

## Contents

The seven files in `supplements/` are byte-identical to the supplementary material submitted with manuscript revision R12. Their SHA-256 digests are listed in `SHA256SUMS.txt` and match the digests printed in the manuscript. `CHANGELOG.md` lists the changes from version 1.0.0.

| Supplementary Material | File | Contents |
|---|---|---|
| 1 | `D_monitor_portable_20261128.zip` | Portable mission-record verification and sampling-phase audit, 848 records from two archived episodes |
| 2 | `D70_paired_evidence_delta_20261128.zip` | Paired D70 record evidence from two executions with the same seeds |
| 3 | `D_unified_bank16_summary.zip` | Per-world summaries and original digests for eight nominal and eight closure development worlds |
| 4 | `D_nonroutine_record_dispositions.csv` | Status of the eighteen planned thrust-loss and combined disturbance combinations |
| 5 | `D_thrust_mission_evidence_20261211.zip` | Mission-evidence replay for the T01 and T03 thrust-loss worlds |
| 6 | `D_TeSSLa_RTLola_evidence_replay_20261211.zip` | TeSSLa and RTLola specifications, input traces and verdicts for 128 evidence views |
| 7 | `D_historical_evidence_and_provenance_20261211.zip` | Historical counterexamples, finite-oracle code and results, paired development summaries and source digests |

`specs/` holds browsable copies of the two monitor specifications from Supplementary Material 6. `docs/` holds the English reader guides and the supplementary captions.

## Running the checks

Python 3.11 or later is required. The verifiers use only the Python standard library and need no simulator, policy weights, NumPy or Torch.

Supplementary Materials 1 to 3, after extracting them into sibling directories named `base`, `delta` and `bank`:

```text
python -B base/verify_monitor.py
python -B base/test_monitor.py
python -B base/check_sampling_phase.py
python -B delta/verify_paired_d70.py --base base
python -B delta/test_paired_d70.py
python -B bank/verify_bank16.py
```

Supplementary Material 5, from its extraction directory:

```text
python -B replay_thrust.py
```

Supplementary Material 6 can be checked against the archived engine outputs without installing TeSSLa or RTLola:

```text
python -B compare_results.py --tessla QA/TESSLA_OUT_01.txt --rtlola QA/RTLOLA_OUT.csv --out archive-check.json
```

With TeSSLa 2.1.0, Java 17 and RTLola CLI 0.1.2 installed, the engines can be rerun as described in `docs/SUPPLEMENT_6_READER_GUIDE_EN.md`. The expected result is agreement in all 128 views and 384 verdict fields, with 2 supported safe, 49 unsafe and 77 undecidable joint verdicts.

Supplementary Material 7, from its extraction directory:

```text
python -B test_transport.py
```

Readers with authorised access to the original source archive can run the optional source modes of Supplementary Materials 2 and 3 with `--source-archive <source-archive-root>`. The source identifiers in the manifests are paths relative to the root of that archive.

## What is not included

The full simulator implementation, policy checkpoints and complete raw flight archives are not part of this release. They remain in the authors' project archive. The included checks verify the supplied records and their internal relationships. They do not rerun the flight dynamics, validate the learned policies numerically or establish continuous-time safety.

The 25 m separation and 25 K core-temperature limits are declared simulation thresholds. They are not calibrated physical damage limits or certification criteria.

## License

Source code is licensed under the MIT License, see `LICENSE`. Data, results and documentation are licensed under CC BY 4.0, see `LICENSE-DATA`.

## Citation

Please cite the archived release through its Zenodo DOI and the manuscript where relevant. See `CITATION.cff`.

Mete Cantekin, ORCID 0009-0001-6990-6340, Istanbul Beykent University and Istanbul Nişantaşı University
İbrahim Furkan İnce, ORCID 0000-0003-1570-875X, Istanbul Beykent University
