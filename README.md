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

## Deviations from `02_model/method.md` (all logged in `smoke_test_report.md` and the LOG)
1. **B3-L, B4-0, B4-AN use the published privacy metrics with our first-order solver.** The SDP and penalty-SCA routes of `lifted.py` fail numerically (Clarabel or SCS on the CRB rows; `solver_notes_r2.md`). B3 (vector) runs with the authors' algorithm but is sensing-infeasible under our CRB constraint (CRB ratio 11); it is repaired by the Lemma 4 mixing and both versions are recorded.
2. **O1 outcome is unreachable** (bracket gap about 1 dB), see above.
3. **H and B0-D own optima are not bisected**; their feasibility is reported at each matched level.
4. **Marginalized Eve** uses fewer draws than planned (cost about 0.13 s per draw at `zeta_nodes = (3, 2)`), see jobs.json.
5. LB uses starts S1, S2, S3 and one random start (S4); polish only the best FO output, `T_max = 6`.

## Writing-stage addendum (2026-12-18)
`experiments/exp_loadmatch.py` (V scaled to CRB ratio 0.995, designs in `raw/designs/lm/`), certification and audit of suite `lm` with the usual `exp_certify.py` / `exp_audit_r2.py` (`--suite lm --out_tag lm`), `experiments/exp_tightness_q60.py` (I_low, I_up, exact MI on the same Q = 60 channels), plots `plots/plot_loadmatched.py`, `plot_budget_proxy.py`, `plot_tightness_q60.py`. Commands are in `05_results/manifest.json`. These runs are not in `jobs.json` (time-boxed, about 40 min).

## Revision round 1 addendum (2026-12-18)
Bound evaluations on stored designs (no re-design): `experiments/exp_r3_bounds.py --mode session|offsector` (certificate versus the number of REs `L'` Eve processes, and versus Eve poses outside the design sector; `L' = 64` reproduces `cert_hl_light.csv` to 1e-15), `experiments/exp_r3_ie.py` (response-matrix MI I_e of Zou et al.), plots `plots/plot_r3_p1.py` (tab_hl_main, tab_paired_hl with eps_c), `plot_r3_sess_off.py`, `plot_r3_ie.py`, `plot_r3_budget.py`, `plot_r3_frontier.py`, `plot_r3_bracket.py`, and `plot_zz_manifest_r3.py` (adds the new entries to `manifest.json`; the older `plot_zz_manifest.py` does not know the load-matched, budget-proxy, Q = 60 and round-1 entries and must not be re-run after it).
New designs: `experiments/exp_r3_design.py --mode bm` (LeakBound with the baselines' budget, suite `r3bm`, method `LB-bm`) and `--mode fr` (frontier, suite `r3fr`). Both write design files with `rec['suite'] = 'hl'` so that the audit draws are the common random numbers of the headline audit. `experiments/exp_r3_bracket.py` and `exp_r3_bracket_probe.py` document the (failed) conditioning fix of the global B0 bisection. `experiments/exp_r3_audit_extra.py` (genie audits at L' and outside poses) was written and not run (compute cap).
The eps_c reported in the revision tables is the light-tier certificate (Q = 200, 6 poses) for every design; `audits/audit_hl.csv` mixes the light and the full tier (Q = 1000, 18 poses) for LB, B0, H on drops 0 to 2, which is why its mean eps_c for LB (1.77) differs from the light-tier value (1.83).
