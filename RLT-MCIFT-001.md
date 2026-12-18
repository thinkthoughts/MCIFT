# RLT-MCIFT-001 — Independent verification roadmap

Date: 2026-12-18. Status: initial research specification; independent package replay pending.

## Scope and provenance

- Upstream: https://github.com/corpobear/MCIFT
- Fork: https://github.com/thinkthoughts/MCIFT
- Baseline (both main branches confirmed identical at intake): `4861d291cefec07d888c6b6d6c1453dfe13e6d9c`.
- Baseline tree: `9acbbcdbef017d8ad0d3dddcf98efd09103d3128`.
- Experimental release: 0.1.0a1; Python 3.11–3.13 documented; NumPy >=1.26.
- Upstream license: AGPL-3.0-only. Preserve attribution, licensing and stable profile semantics.
- Related research: https://www.mcift.com/ ; independent RLT kernel: https://github.com/thinkthoughts/rlt ; reciprocal verification: https://github.com/thinkthoughts/rlt-rv.

This is a fork-side research document, not an upstream scientific decision record or an endorsement of a physical theory. The upstream source and tests remain unchanged. No publication, release, production-readiness, predictive-superiority, causality, or physical-validation claim follows from this plan.

## Verification order

Follow AGENTS.md: scientific decision records (SDRs), golden fixtures, frozen benchmark configurations, implementation, then general documentation. Keep four distinct layers: conventions and assumptions; written definitions; formal relationships; physical records. A passing mathematical checker cannot establish that a sensor record corresponds to a physical mechanism.

## 001A — Baseline and evidence inventory

1. Create a fresh checkout of the pinned upstream revision. Record OS, architecture, Python, NumPy and resolved development dependencies; record git state and hashes of fixtures.
2. Reproduce upstream required checks, including lint, types, tests, coverage, security, package build and metadata checks; report each separately with observed exit code and logs. Check the supported Python/OS matrix and minimum NumPy profile, not just the local interpreter.
3. Inventory SDRs 0001–0006, golden JSON fixtures, unit/integration/property/security suites, profile IDs, and schema versions. Establish a written requirement → source → test → result ledger.
4. Verify that evaluation does not refit the reference or calibration state; distinguish determinism within a frozen environment from cross-platform numerical agreement. Preserve any disagreement.
5. Seal results with reproducible commands and SHA-256 manifest. No test count is asserted until run.

Local initial replay (run in a disposable, resource-bounded environment; install dependencies before offline execution):

```bash
git clone https://github.com/thinkthoughts/MCIFT.git mcift-rlt-baseline
cd mcift-rlt-baseline
git checkout --detach 4861d291cefec07d888c6b6d6c1453dfe13e6d9c
git status --porcelain
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev,security]'
python -VV
python -m pip freeze
ruff check .
mypy src
pytest -q
pytest -q --cov=mcift --cov-report=term-missing
bandit -q -r src/mcift
pip-audit
python -m build
twine check dist/*
```

The script is proposed, not executed. Record each outcome even if one check fails; vulnerability audit and dependency acquisition require separate network handling. Repeat in isolated environments for matrix and installation checks; do not infer a complete matrix result from this initial command set.

## 001B — Formal gate and numerical invariants

Primary targets:
- SDR-0006: strict comparison; semantics of unavailable gates; G3 and G6 mandatory for high confidence; counted passes; separation of confidence from the API's final decision (which may be not_calibrated).
- SDR-0004 and SDR-0005: bounded history, current positive, persistence count, progression coordinates, missing evidence.
- SDR-0001 and SDR-0003: symmetric exchange, non-negativity, bounded exchange under positive scale and nonnegative gain, unique-edge RMS and node incident-damage normalization. Check exact hypotheses and zero-denominator cases; approximate float64 correspondence is separate from real-number proofs.

### Initial independent abstract enumeration

For six gates in order global, local, persistence, directional, progression, conventional, count abstract statuses 0=unavailable, 1=available-fail, 2=available-pass. Only an available gate can pass. The screening policy is global OR local; persistent additionally needs persistence and (directional OR progression); high confidence additionally requires conventional and at least five passing gates. High-confidence availability requires persistence and conventional availability. This is an abstract SDR-0006 model, not execution of MCIFT and not an assertion that all states are reachable by real histories.

| Abstract state space | States | Screening true | Persistence true | High confidence true | High confidence unavailable | Hierarchy violations |
|---|---:|---:|---:|---:|---:|---:|
| All gates available | 64 | 48 | 18 | 5 | 0 | 0 |
| Three statuses per gate | 729 | 405 | 75 | 9 | 405 | 0 |

Independent enumeration was performed at intake. Reproduction (standard-library Python; equivalent finite enumeration, not yet separately executed in Python):

```python
from itertools import product

for alphabet in ((1, 2), (0, 1, 2)):
    totals = [0] * 6
    for state in product(alphabet, repeat=6):
        g1, g2, g3, g4, g5, g6 = (x == 2 for x in state)
        s = g1 or g2
        p = g3 and s and (g4 or g5)
        h = p and g6 and state.count(2) >= 5
        unavailable = state[2] == 0 or state[5] == 0
        violation = (h and not p) or (p and not s)
        for i, flag in enumerate((True, s, p, h, unavailable, violation)):
            totals[i] += int(flag)
    print(totals)
```

Expected outputs: `[64, 48, 18, 5, 0, 0]` and `[729, 405, 75, 9, 405, 0]`.

Implement independent Lean specifications with explicit unavailable-state semantics. Prove warning implication hierarchy, mandatory gates, minimum count, strict threshold behavior, and relevant mathematical invariants. Audit theorem dependencies and assumptions; reject sorry or unregistered axioms; consider a second checker where supported. No Lean theorem is claimed yet.

## 001C — Source correspondence and adversarial checks

Map each formal rule to exact source symbols, notably `src/mcift/api.py::_ims_six_gate_confidence`, API decision selection, `src/mcift/gates.py`, exchange/scoring/localization and serialization modules. Compare the independent model to real Python on abstract inputs where constructible; separately verify the invariant unavailable implies not passed, and ensure unreachable states do not masquerade as observed histories.

Pre-register positive witnesses and negative controls: strict-to-inclusive comparison, missing compulsory gate, reduced count threshold, conflation of unavailable with pass/fail, incorrect warning priority, chronological leakage, history reset, invalid or nonfinite data, edge double-counting, zero-scale handling, and malformed persisted schema. Mutations are test-only; do not modify stable behavior or existing profile IDs. Record equivalent or surviving mutants rather than silently excluding them.

Model-level coverage is distinct from production correspondence and numerical agreement.

## 002 — Physical benchmark replication

The upstream README reports a NASA IMS Set 2 evaluation: 536 recordings, 438 screening positives, five persistent warnings, three stronger warnings, and no full-decision positives on the 96-recording healthy holdout. The first strong warning was 8h10m before the terminal recording, not verified fault onset. Bearing localization failed (both reported top-1 and top-2 metrics zero). These are author-reported, not independently reproduced.

REPRODUCIBILITY.md identifies benchmark revision `7ae4383fd642f1ab99e64bebdb1e7047b39496dc` in corpobear/MCIFT-Benchmarks and package-source provenance `27663fab8a9b164fbe8143537af24b988c5e109c`, described as private history. The referenced benchmark repository was not accessible (404 at intake); do not infer deletion or publication status. Request the frozen benchmark artifact or an authorized public reproducible equivalent, exact package correspondence, protocol, data manifest and licensing terms.

Freeze independent datasets and disjoint reference/calibration/holdout/evaluation partitions, sampling and channel conventions, seed, threshold and profiles before evaluation. Compare conventional baselines with pre-registered metrics, including false alarms, missed detections, warning interval, and localization. Preserve negative results. Exathlon status requires current artifacts; packaging activity is not proof of a completed validated run.

## RH and other research tracks — Separate scope

MCIFT's public RH research page explicitly describes an open proof programme, with internal results and unresolved branches: https://www.mcift.com/research/riemann-hypothesis. Request exact derivations and hypotheses before proposing formalization. Particle-physics and cosmology mappings require separately specified observables and falsifiable correspondence tests. No physical or mathematical conclusions follow from the present software review.

## Acceptance and reporting

Use PASS only when the named scoped check is executed and satisfied; FAIL when it gives a contrary result; UNSUPPORTED when a required feature or artifact is outside available capability; TIMEOUT when the resource/time bound is reached. Pending work is not PASS. Record observed inputs, expected result, actual outcome, artifact hash and toolchain. Report incomplete or inconclusive coverage explicitly. Keep source tests, kernel proofs, implementation correspondence and physical validation separate.

Deliver a one-page summary, detailed commit-pinned report, reproduction instructions, logs, checksums and a list of disagreements (including unexpected successes and failures). Do not publish raw datasets or personal correspondence. Any changes proposed to upstream require its contributor and licensing process.
