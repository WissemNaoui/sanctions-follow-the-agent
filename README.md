# Sanctions That Follow the Agent

Simulator, acceptance tests, and seed-level outputs for
*Sanctions That Follow the Agent: Attachment, Persistence, and the Welfare Cost
of Deterrence in Open Multi-Agent Systems* — Wissem Naoui (Independent
Researcher, Manouba, Tunisia).

## Layout

| path | contents |
|---|---|
| `simulator.ipynb` | simulator, acceptance tests, sweeps, Proposition 6 check |
| `out/fig1_seedlevel.csv` | phase map: 360 cells x 50 seeds = 18,000 runs |
| `out/fig3_seedlevel.csv` | turnover: 55 cells x 50 seeds = 2,750 runs |
| `out/fig4_seedlevel.csv` | attachability: 40 cells x 50 seeds = 2,000 runs |
| `out/fig5b_seedlevel.csv` | welfare frontier, matched h = pB: 144 cells x 50 seeds = 7,200 runs |
| `out/fig6_seedlevel.csv` | robustness sweep: 30 cells x 50 seeds = 1,500 runs |
| `out/sens_wall_seedlevel.csv` | wall sensitivity to phi and Lambda: 182 cells x 50 seeds = 9,100 runs |
| `out/figS1_wall_sensitivity.png` | measured vs predicted wall |
| `out/PROTOCOL.txt` | protocol tag (v3.2); the simulator checks this string |
| `out/*.png` | figures |

## CSV columns

One row per seed. Every file carries `seed, final_f, C_bar, W, W_game`; the
sweeps add their cell parameters and event counts.

| file | cell parameters | event counts |
|---|---|---|
| fig1 | `arm, p, kappa, mu` (`mu` unused, NaN) | `n_dc, n_flags, n_forks, n_ff` |
| fig3 | `arm, mu, p, kappa` (`kappa` unused, NaN) | same |
| fig4 | `arm, attach, p, mu, eps, kappa, k, B, h` | + `n_fp` |
| fig5b | `arm, mu, eps, p, r, kappa, B, h, k, attach` | + `n_fp` |
| fig6 | `part, arm, G, mu, eps, p, attach, k, B, h, beta, kappa, N` | none |

`arm` carries the instrument label as a string (`B=0`, `none`, `prob k=2`, ...).
`out/fig5_seedlevel.csv` (unmatched h = 0.5) is superseded by
`fig5b_seedlevel.csv` and is not part of this release.

## Reproducing

1. Open `simulator.ipynb` in Colab.
2. Cell 0 runs the acceptance tests (8 tests, ~6 s) and the F1 + F3 sweeps.
3. Run the remaining cells in order. `out/` is expected at `/content/out`.

The simulator writes `PROTOCOL.txt` and wipes `out/` when the tag does not
match, so partial runs cannot be resumed across protocols.

Measured on a Colab CPU runtime: acceptance 6 s, F1 272 s, F3 40 s, F4 35 s,
F5b 139 s, F6 31 s, sensitivity sweep 150 s.

## Licence

Code MIT. Seed-level CSVs and figure files CC BY 4.0.
