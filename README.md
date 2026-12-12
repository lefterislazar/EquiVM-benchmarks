# EquiVM benchmarks

Refinement proofs, built with [EquiVM](https://github.com/lefterislazar/EquiVM), that the
deployed bytecode of real-world contracts implements their Stele specifications. These
developments used to live in the EquiVM repository under `Benchmarks/` and `Proofs/`; their git
history came with them.

- **Benchmarks** ([`Benchmarks/`](Benchmarks/)): case studies of real contracts proved correct
  by LLMs. [`Benchmarks/README.md`](Benchmarks/README.md) is the per-contract status index.
- **Proofs** ([`Proofs/`](Proofs/)): high-level proofs on two of those specifications, the
  Dss `Pot` invariant and the `Auction` escrow.

## Building

EquiVM is a Lake dependency (`main` of `lefterislazar/EquiVM`). It must be a revision without
`Benchmarks/` and `Proofs/{Pot,Auction}`, or the module names collide; run `lake update` to pin it
in `lake-manifest.json`. Install the
toolchain from [`lean-toolchain`](lean-toolchain) (easiest via
[`elan`](https://github.com/leanprover/elan)), then:

```sh
lake exe cache get                 # prebuilt Mathlib cache
lake build Benchmarks.Dss.Pot.Correct   # one contract
lake build BenchmarkProofs         # the Pot and Auction proofs
lake build Benchmarks              # everything (very large: expect many hours)
```

## Scripts

The generators (`scaffold.py`, `generate_rd_blocks.py`, `proof_skeleton.py`, ...) stay in EquiVM's
`scripts/`. This repository's [`scripts/`](scripts/) holds the benchmark-only tools
(`check_all_benchmark_blocks.py`, `audit_safe.py`), and the per-contract helpers under
`Benchmarks/` import EquiVM's scripts. Put those on the Python path:

```sh
export PYTHONPATH=.lake/packages/EquiVM/scripts
python3 scripts/check_all_benchmark_blocks.py --contract UniswapV3/Pool --jobs 4
```
