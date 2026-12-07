# Two-phase Rubik's Cube solver (WASM)

![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)
![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/CZUtwit/rubiks-cube-solver-20261206/rank.svg)
![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/CZUtwit/rubiks-cube-solver-20261206/reward.svg)

Entry for the [make.fun](https://make.fun) bounty "Build the best Rubik's Cube solver, 6 December 2026".

A Kociemba two-phase solver written in C and compiled to WebAssembly, embedded in
`main.ts`. Phase 1 is searched with beam search plus a complete depth-first enumeration
over the three axes, guided by pruning tables (twist/flip/slice joints, a symmetry-reduced
corner joint table, and a UD-edge joint table). Phase 2 is solved optimally with IDA*.
Incumbent solutions are improved by window re-optimisation. All budgets count search
nodes rather than time, so the output is deterministic.

v3 speeds the same search up so a larger node budget fits the wall clock: table
construction uses packed transition tables and deduplicated BFS frontiers, the DFS
enumerates its last two moves directly and passes lower bounds down instead of
recomputing them, per-cube DFS progress survives interleaved allocation rounds, and
the budget allocation (80M nodes, 40% in round 1, then 12M chunks to the longest
solutions) was tuned on the practice set.
