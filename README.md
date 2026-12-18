# LeakBound (MS-002): code, round 2

Estimator-agnostic sensing privacy for ISAC with leakage-bounded artificial-noise (AN) beamforming.
CPU only (no GPU). Python 3.13 in `04_code/.venv` (scripts re-launch themselves with it through `experiments/_boot.py`).

```
pip install -r requirements.txt          # numpy scipy torch cvxpy clarabel scs pandas matplotlib
python run_all.py --smoke                # tiny end-to-end test of every experiment (see smoke_test_report.md)
python run_all.py                        # every job of jobs.json in order (about 9 h), then plots/
python run_all.py --only hl_lb           # selected jobs by name
python run_all.py --plots-only           # figures and tables from 05_results/raw (analysis stage)
```

## Layout
| Path | Content |
|---|---|
| `src/leakbound/scenario.py` | geometry, channels, SNR normalization, user drops, Eve poses |
| `src/leakbound/leakage.py`, `certify.py`, `stats.py` | rank-two leakage evaluation (Lemma 1), certification (betting UCB, per-frame and per-channel quantile, Fano / distance-Fano with exact pi_max, ZZB), drop-clustered statistics |
| `src/leakbound/sdp.py` | global B0 SDP (Prop. 4), min-data-power designs B0-AN(t), H(t), B0-D(t), lifting |
| `src/leakbound/design.py`, `init.py` | first-order ALM solver (LeakBound-FO), starts S1 to S5, privacy metrics of B1, B2, B5 and of the published B3-L / B4 metrics |
| `src/leakbound/polish.py` | trust-region polish (replaces SCA / Prop. 1), exact-feasibility repair |
| `src/leakbound/lifted.py` | B3 (Musallam and Li, vector Dinkelbach-SCA), Zou surrogate, SDP versions of B3-L and B4 (not used in jobs: solver failure) |
| `src/leakbound/r2.py` | `Drop`: every design family of one user drop at a matched utility level |
| `src/leakbound/eve/` | audit Eves: exact Bayes grid Eve (zeta-genie and zeta-marginalized adaptive Gauss-Hermite), MUSIC, neural (E1, E2). Frozen by hash (`eve_freeze.sha256`) |
| `experiments/exp_gate.py` | pre-declared Regime B gate |
| `experiments/exp_r2_design.py` | design families `ref simple lb fo prs b3 b4 lbp sweep ablation` (`--workers N`) |
| `experiments/exp_certify.py`, `exp_audit_r2.py`, `exp_stress.py`, `exp_neural.py`, `exp_tightness.py`, `exp_fidelity_b3.py`, `exp_collect.py` | certification, audit, stress, neural positive control, tightness, B3 fidelity check, design index |
| `experiments/shard_run.py`, `par_run.py` | run a script in N single-thread shards and merge; run commands in parallel |
| `tests/`, `theory_checks/` | unit tests (leakage vs dense numerics, sensing, statistics, B4 reduced form, theory identities) |
| `solver_notes_r2.md` | solver diagnostics and known failures (read before changing the solvers) |

## Conventions
- Noise-normalized units, `||F||_F^2 <= 1`. `F = [W (N,K), V (N,N)]`, `Ks = 0` for every design except B0-PRS, B1_n, B2_n (`Ks = 8` known sensing streams).
- Matched utility `t = tau * t0_lo`, `t0_lo` = min-SINR of an exactly feasible lifted B0 design from the global SDP (`b0_reference`); `t0_up` is a certified upper bound with a gap of about 1 dB (Clarabel is inaccurate with the CRB rows), so the 0.1 dB outcome O1 practically never fires and LBP outcomes are reported as O2/O3.
- One design pose set (3 angles x 2 ranges = 6 poses, `Q_d = 8` samples each) for every candidate.
- Design files: `05_results/raw/designs/<suite>/d<drop>_<method>_<tag>.npz` (metadata: record, parameters, candidate log). Suites: `gate` (qualification drops 100 to 102), `hl` (headline, drops 0 to 9; also LBP and the B0 references), `sw_ne*_k*` (sweeps), `abl_*` (ablations).
- Seeds: master 20261216/20261217, independent streams for design, certification, audit (see the `default_rng([...])` calls). All jobs resume by output file.

