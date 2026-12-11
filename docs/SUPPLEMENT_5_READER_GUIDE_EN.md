# Thrust-loss mission evidence replay

This package illustrates the interpretation of retained mission evidence for two LIMULUS development worlds. T01 and T03 used the same frozen imitation policy and prescribed isolated thrust loss. The two worlds have contrasting source outcomes. The replay concerns information lost under representation changes within each archived flight.

Use Python 3.11 or later. Extract the complete package, and run:

```text
python -B replay_thrust.py
```

The script checks the extract and helper digests, reproduces the retained result and prints the per-phase evidence as JSON. It uses the numerical measurement functions from Supplementary Material 1. Source digests and source identifiers, relative to the root of the original source archive, appear in MANIFEST.json. The supplied excerpt permits offline recalculation from archived 0.5 s decision snapshots, declared source extrema, discrete source events and aircraft terminals. The original 10 ms state sequence is outside the extract.

The initial evidence contains sampled positions and core-temperature rise. Terminal times define the thermal domain, while terminal outcome labels are withheld in this view. The second view retains outcome labels present in the sampled snapshots. The third view appends the original exact world-end snapshot to each of the ten 5 s phases. The source view additionally uses retained source extrema and independently checks the terminal and event records against the recorded acceptance label. Each phase is a view of its original world.

Archive SHA-256  `6e9e2ad6246e71888a03b5748ac6b7e892e29b90c19ba3aecc69f512602d99ef`
