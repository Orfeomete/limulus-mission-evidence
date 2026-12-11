# Offline replay of mission-evidence specifications

This comparison uses four archived LIMULUS development worlds. There are 32 views per world. Each world contributes one source summary, one all-sample view, ten 5 s phases with position and temperature, the same ten phases with sampled terminal labels, and ten phases with the exact end snapshot appended. These 128 views are repeated representations of four worlds.

The common adapter calculates per-row separation from six pairs and the maximum preterminal temperature rise from the archived snapshots. It checks the input digests and clocks before exporting both trace formats. Both engines receive the same evidence, including a coverage indicator derived from the selected view. The engines separately accumulate witnessed violations and evaluate the 25 m and 25 K limits and observed physical terminals. The serialization clock identifies rows. The original simulation clock defines the accepted physical scope and sampling phases.

This test compares execution of the supplied equivalent specifications. The TeSSLa specification expresses the available-evidence rule explicitly. The 2019 generic Abstract TeSSLa library was outside this execution. Source identity and record validation precede the engines in the common adapter. The comparison measures verdict agreement and provides no runtime or general tool-ranking claim.

With TeSSLa 2.1.0, Java 17, RTLola CLI 0.1.2, and Python 3.11 or later installed, run from a fresh extraction:

```text
java -XX:ActiveProcessorCount=1 -Xmx128m -jar /path/to/teSSLa.jar interpreter SPEC/mission.tessla INPUT/trace.input > tessla.out
rtlola-cli monitor SPEC/mission.lola --offline relative --csv-in INPUT/trace.csv --verbosity streams --output-format csv > rtlola.csv
python -B compare_results.py --tessla tessla.out --rtlola rtlola.csv --out replay-result.json
```

The recorded engine outputs and the common design are included. Run `python -B compare_results.py --tessla QA/TESSLA_OUT_01.txt --rtlola QA/RTLOLA_OUT.csv --out archive-check.json` to check the archived verdicts without installing either engine. No simulator, training code, policy checkpoint, or network access is needed for replay after installing the two engines.

Archive SHA-256 `541271e97bededf6e21765486e0c786230aec21e7ae01dddbf4adbab84d8602f`
