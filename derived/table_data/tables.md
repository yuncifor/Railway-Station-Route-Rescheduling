### Table 1 Experimental design

| Experiment | Inputs | Resources | Event seeds | Search seeds | Levels | Conditions | Replays |
| --- | --- | --- | --- | --- | --- | --- | --- |
| main algorithm comparison | 27 | platform/throat | 2001-2005 | 101/211 | base | full, cp, cp_warm, tabu, vns | 2700 |
| information conditions | 6 | platform/throat | 2001-2005 | 101 | base | u0, u1, u2, u3, u4, u1_periodic_w0, u1_value_w0, u1_periodic_w600 | 480 |
| information quality sensitivity | 3 | platform/throat | 2001-2005 | 101 | base, assumed450, assumed750, acc06, acc10, delay0, delay120 | u1, u2 | 420 |
| disruption severity sensitivity | 3 | platform/throat | 2001-2005 | 101 | base, dur05, dur20, inc05, inc15 | u1, u2 | 300 |
| decision budget | 6 | platform/throat | 2001-2005 | 101 | base | full_b2, full_b5, full_b10, cp_b2, cp_b5, cp_b10 | 360 |
| independent confirmation | 27 | platform/throat | 4001-4005 | 101 | base | full_u1, full_u2, cp_u2 | 810 |

### Main algorithm performance (paired by event, search seeds averaged)

Decisions without a feasible plan (%): cp 1.04, cp_warm 0.80, full 0.00, tabu 0.00, vns 0.00

| Baseline | Subset | Events | Full total | Baseline total | Baseline vs full [95% CI] | Full better/tie/worse | Median diff (train-s) | Wilcoxon p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cp | all | 270 | 984848 | 1122306 | +14.0% [+9.8, +18.6] | 198/25/47 | 176 | 3.15e-26 |
| cp | 20-25 trains | 120 | 316292 | 346277 | +9.5% [+5.3, +17.5] | 75/21/24 | 83 | 7.63e-11 |
| cp | 30-40 trains | 90 | 279806 | 324704 | +16.0% [+8.5, +24.1] | 72/4/14 | 192 | 5.53e-11 |
| cp | 45-50 trains | 60 | 388750 | 451324 | +16.1% [+8.6, +27.7] | 51/0/9 | 669 | 8.02e-08 |
| cp | training-exposed | 90 | 210520 | 243287 | +15.6% [+6.8, +24.3] | 63/8/19 | 95 | 2.3e-07 |
| cp | not weight-trained | 180 | 774328 | 879019 | +13.5% [+8.8, +18.9] | 135/17/28 | 219 | 1.75e-20 |
| cp_warm | all | 270 | 984848 | 1170611 | +18.9% [+11.4, +26.3] | 198/29/43 | 182 | 6.75e-28 |
| cp_warm | 20-25 trains | 120 | 316292 | 346692 | +9.6% [+5.0, +17.9] | 70/24/26 | 58 | 7.92e-10 |
| cp_warm | 30-40 trains | 90 | 279806 | 327690 | +17.1% [+9.3, +26.4] | 74/5/11 | 182 | 7.57e-12 |
| cp_warm | 45-50 trains | 60 | 388750 | 496228 | +27.6% [+12.6, +41.3] | 54/0/6 | 824 | 1.21e-08 |
| cp_warm | training-exposed | 90 | 210520 | 251594 | +19.5% [+8.9, +29.9] | 65/9/16 | 121 | 6.33e-09 |
| cp_warm | not weight-trained | 180 | 774328 | 919016 | +18.7% [+9.7, +27.9] | 133/20/27 | 228 | 1.2e-20 |
| tabu | all | 270 | 984848 | 1755172 | +78.2% [+48.2, +124.9] | 241/10/19 | 820 | 2.67e-41 |
| tabu | 20-25 trains | 120 | 316292 | 502026 | +58.7% [+31.7, +88.1] | 99/5/16 | 364 | 7.51e-17 |
| tabu | 30-40 trains | 90 | 279806 | 555482 | +98.5% [+37.9, +210.4] | 87/0/3 | 1055 | 4.59e-16 |
| tabu | 45-50 trains | 60 | 388750 | 697664 | +79.5% [+35.1, +228.9] | 55/5/0 | 1806 | 1.11e-10 |
| tabu | training-exposed | 90 | 210520 | 492456 | +133.9% [+54.4, +252.7] | 81/2/7 | 786 | 1.88e-15 |
| tabu | not weight-trained | 180 | 774328 | 1262716 | +63.1% [+36.6, +109.9] | 160/8/12 | 850 | 1.9e-27 |
| vns | all | 270 | 984848 | 1851810 | +88.0% [+56.3, +138.8] | 251/8/11 | 1096 | 7.2e-43 |
| vns | 20-25 trains | 120 | 316292 | 538616 | +70.3% [+42.2, +102.4] | 109/3/8 | 534 | 9.51e-19 |
| vns | 30-40 trains | 90 | 279806 | 614376 | +119.6% [+55.4, +244.5] | 88/0/2 | 1622 | 2.79e-16 |
| vns | 45-50 trains | 60 | 388750 | 698818 | +79.8% [+36.0, +227.5] | 54/5/1 | 2220 | 1.31e-10 |
| vns | training-exposed | 90 | 210520 | 519958 | +147.0% [+70.4, +258.1] | 88/0/2 | 1246 | 2.98e-16 |
| vns | not weight-trained | 180 | 774328 | 1331853 | +72.0% [+43.8, +125.4] | 163/8/9 | 1056 | 3.08e-28 |

### Information handling (reference U1 with value trigger and commitment window)

| Condition | Events | Total delay | vs U1 [95% CI] | U1 better/tie/worse | Median diff | Wilcoxon p | Full solves | Platform revisions |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| u1 | 60 | 395837 | +0.0% [+0.0, +0.0] | 0/60/0 | 0 | 1 | 531 | 1515 |
| u0 | 60 | 389337 | -1.6% [-4.3, -0.1] | 13/12/35 | -14 | 0.00236 | 123 | 60 |
| u2 | 60 | 394239 | -0.4% [-2.7, +1.2] | 20/13/27 | 0 | 0.371 | 417 | 734 |
| u3 | 60 | 402593 | +1.7% [-1.3, +4.0] | 16/18/26 | 0 | 0.532 | 346 | 969 |
| u4 | 60 | 401320 | +1.4% [-2.1, +3.3] | 22/14/24 | 0 | 0.37 | 119 | 494 |
| u1_value_w0 | 60 | 399865 | +1.0% [-3.3, +3.6] | 15/17/28 | 0 | 0.158 | 533 | 1576 |
| u1_periodic_w600 | 60 | 398370 | +0.6% [-0.8, +1.3] | 5/45/10 | 0 | 0.427 | 766 | 1632 |
| u1_periodic_w0 | 60 | 394133 | -0.4% [-3.4, +1.1] | 14/17/29 | 0 | 0.106 | 766 | 1754 |

Value of the stochastic solution D(U2)-D(U1): -1598 train-s; value of progress reports D(U3)-D(U1): 6756; value of prediction over waiting D(U4)-D(U1): 5483; remaining information gap D(U1)-D(U0): 6500.

### Forecast misspecification and report quality

| Level | Events | U1 total | U2 total | U2 vs U1 [95% CI] | U1 better/tie/worse | Median diff | Wilcoxon p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| base | 30 | 147831 | 143098 | -3.2% [-3.5, -3.0] | 6/7/17 | -28 | 0.00648 |
| acc06 | 30 | 144618 | 143855 | -0.5% [-4.4, +0.0] | 7/6/17 | -4 | 0.0556 |
| acc10 | 30 | 145950 | 143096 | -2.0% [-3.4, -1.4] | 5/7/18 | -46 | 0.00082 |
| assumed450 | 30 | 147895 | 145113 | -1.9% [-2.9, +0.0] | 6/6/18 | -17 | 0.0231 |
| assumed750 | 30 | 148348 | 143723 | -3.1% [-7.2, -0.5] | 1/10/19 | -24 | 0.00078 |
| delay0 | 30 | 148268 | 142982 | -3.6% [-4.3, -2.1] | 4/7/19 | -30 | 0.00425 |
| delay120 | 30 | 147420 | 143589 | -2.6% [-4.0, -2.1] | 4/7/19 | -55 | 0.00648 |

### Disruption severity

| Level | Events | U1 total | U2 total | U2 vs U1 [95% CI] | U1 better/tie/worse | Median diff | Wilcoxon p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| base | 30 | 147831 | 143098 | -3.2% [-3.5, -3.0] | 6/7/17 | -28 | 0.00648 |
| dur05 | 30 | 85663 | 83718 | -2.3% [-2.3, -2.1] | 8/7/15 | -21 | 0.128 |
| dur20 | 30 | 304022 | 292531 | -3.8% [-9.8, -0.2] | 7/6/17 | -15 | 0.00932 |
| inc05 | 30 | 137805 | 132670 | -3.7% [-4.3, -2.4] | 3/6/21 | -74 | 0.000255 |
| inc15 | 30 | 151214 | 145707 | -3.6% [-5.7, +0.6] | 6/8/16 | -28 | 0.0142 |

### Decision budget (pinned performance cores)

| Budget (s) | Full total | CP total | CP vs full [95% CI] | Full better/tie/worse | Median diff | Wilcoxon p | Full real s/call median (p95) | CP real s/call median (p95) | Full / CP no-plan decisions (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 421673 | 506393 | +20.1% [+17.4, +24.9] | 54/1/5 | 884 | 2.77e-08 | 1.95 (4.13) | 2.14 (4.95) | 0.00 / 15.94 |
| 5 | 395837 | 443541 | +12.1% [+5.9, +19.6] | 47/3/10 | 327 | 1.75e-07 | 3.62 (7.91) | 4.18 (9.62) | 0.00 / 2.93 |
| 10 | 400190 | 441065 | +10.2% [+2.7, +16.7] | 43/4/13 | 272 | 6.46e-06 | 6.23 (14.29) | 7.26 (17.62) | 0.00 / 1.02 |

### Independent confirmation on fresh event seeds (reference full-U1)

| Condition | Metric | Events | Total | vs full-U1 [95% CI] | full-U1 better/tie/worse | Median diff | Wilcoxon p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| full_u2 | delay_sec | 270 | 922155 | +1.7% [-2.5, +7.6] | 71/76/123 | 0 | 0.00766 |
| cp_u2 | delay_sec | 270 | 929812 | +2.6% [-2.1, +8.0] | 71/70/129 | 0 | 0.015 |
| full_u2 | max_delay_sec | 270 | 143683 | +4.5% [-1.1, +11.9] | 48/160/62 | 0 | 1 |
| cp_u2 | max_delay_sec | 270 | 146788 | +6.7% [+1.0, +14.1] | 62/147/61 | 0 | 0.173 |
| full_u2 | plan_platform_revisions | 270 | 1174 | -49.5% [-64.6, -35.2] | 46/80/144 | -1 | 7.65e-12 |
| cp_u2 | plan_platform_revisions | 270 | 2533 | +9.0% [-12.1, +35.8] | 109/55/106 | 0 | 0.267 |
| full_u2 | full_solves | 270 | 1762 | -8.5% [-16.0, +1.2] | 47/81/142 | -1 | 1.19e-07 |
| cp_u2 | full_solves | 270 | 1755 | -8.8% [-16.1, +0.8] | 44/91/135 | -0 | 1.5e-08 |

### Independent confirmation by closure overrun (actual closure duration / posterior mean remaining time at onset; per-event means, delay in train-min, max delay in min)

| Overrun | Events | full-U1 delay_sec | full-U2 delay_sec | full-U1 max_delay_sec | full-U2 max_delay_sec | full-U1 plan_platform_revisions | full-U2 plan_platform_revisions | full-U2 vs full-U1 delay [95% CI] | full-U1 better/tie/worse | Median diff | Wilcoxon p |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-0.5 | 37 | 20.4 | 18.8 | 4.5 | 4.6 | 4.1 | 4.6 | -8.1% [-19.0, +1.3] | 7/14/16 | 0 | 0.0447 |
| 0.5-1 | 101 | 50.0 | 48.2 | 7.5 | 7.3 | 10.5 | 4.9 | -3.7% [-5.6, -1.9] | 16/31/54 | -4 | 2.68e-05 |
| 1-1.5 | 52 | 48.6 | 47.2 | 7.7 | 7.5 | 11.3 | 6.2 | -2.9% [-7.8, +2.2] | 11/15/26 | -3 | 0.038 |
| 1.5-inf | 80 | 84.6 | 91.9 | 12.1 | 13.7 | 6.5 | 2.4 | +8.6% [+0.6, +20.0] | 37/16/27 | 0 | 0.0226 |
