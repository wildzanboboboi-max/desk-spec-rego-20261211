[![make.fun · desk-spec-rego-20261211](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/wildzanboboboi-max/desk-spec-rego-20261211/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/wildzanboboboi-max/desk-spec-rego-20261211/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211?utm_source=github&utm_medium=readme&utm_campaign=desk-spec-rego-20261211)

# The Rego in JavaScript desk: a round's entry

This is the whole entry for a round of the spec-rego build on make.fun: one file, `DESK.json`, naming the
campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work. Your points come from the
leaves of the design the campaign's desk credits to you while the round is open, each one a submission the desk
checked on the house's hidden cases against OPA v1.23.0's own outcomes.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`),
a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk,
never the entry.

## Round

- Competition: `desk-spec-rego-20261211` (make.fun, desk/v1) — "Rego in JavaScript desk round: Friday 11 December 2026"
- Window: opens Friday 11 December 2026, 19:00 WIB; closes Friday 18 December 2026, 19:00 WIB
- Campaign: `spec-rego` — Rego, the policy language of the Open Policy Agent, written again in plain JavaScript
  (ES modules, Node.js, no dependencies, no I/O), whose public entry point is `rego({modules, data, input, query,
  strict})` in `src/index.js`: it answers what `opa eval --format json` answers for OPA v1.23.0. The design lives in
  the campaign repository (`DESIGN.md` and `design/dag.json`), which splits the work into weighted leaves.

## Join

    makefun desk join --campaign spec-rego

`join` sends this one-file entry through make.fun's ordinary submit path as a source bundle, signed by a Solana
wallet linked to the account. Leaves then go to the desk (`makefun desk submit`, or a pull request against the
campaign's repository) while the round is open; `makefun desk next --campaign spec-rego` prints how the campaign
takes work and the head to work from.

## How a leaf is credited

A submission is accepted when exactly one leaf (or one whole leaf group) newly passes every one of its hidden cases
on the head with its files laid over it, its parents have all landed, every file is the leaf's own or the shared
core's, no hidden case the head already passed fails, and the code quality gate passes. Its finding weighs the leaf's
weight in the design. The first valid build of a leaf by receipt takes its credit, across the whole campaign.

A credit means the leaf was checked on the house's hidden cases against the outcomes the house computed from
OPA v1.23.0's official image, and passed the code quality gate, nothing more.
