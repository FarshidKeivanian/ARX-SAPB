# ARX-SAPB

ARX-SAPB studies how a cybersecurity controller decides when to change a policy, retain it or abstain. It combines intrusion detector scores with operating conditions to weigh privacy risk, latency, resource use and operational robustness. Before committing a policy, the controller checks how much of the cumulative exposure budget remains.

The study answers two questions separately. **Recorded testbed traffic** measures how well five classifiers detect malicious activity. **Simulated policy decisions** measure how often policies change, how quickly the controller responds to escalation and when it runs out of admissible choices. The simulations use synthetic observations throughout.

## Downloads

| Archive | Where to start after extraction |
| --- | --- |
| [ARX_SAPB Framework.zip](./ARX_SAPB%20Framework.zip) | Open `Code/RECORDED.md` for the recorded-data experiments or `Code/RUNNING.md` for the original simulations. |
| [ARX_SAPB Results.zip](./ARX_SAPB%20Results.zip) | Open `recorded/summary.csv` for the classifier comparison and `synthetic/README.txt` for the simulation results. |
| [ARX_SAPB_Recorded_Inputs.zip](./ARX_SAPB_Recorded_Inputs.zip) | Three numerical input matrices with labels, test folds and subgroup identifiers. Use these to rerun the classifiers without downloading raw traffic. |

Use the combined results archive for the current study. The earlier `ARX_Results_Data.zip` contains overlapping synthetic results.

## Recorded traffic

We fitted each classifier separately within each dataset. The table reports the ARX-SAPB logistic detector's pooled out-of-fold results at a decision threshold of 0.5. Recall refers to the malicious class.

| Testbed | Observation unit | Records | Macro-F1 | Recall | False-positive rate |
| --- | --- | ---: | ---: | ---: | ---: |
| [WUSTL-EHMS-2020](https://www.cse.wustl.edu/~jain/ehms/index.html) | Healthcare flow | 16,318 | 0.7861 | 44.53% | 0.17% |
| [TON_IoT network subset](https://huggingface.co/datasets/codymlewis/TON_IoT_network) | Network connection | 211,043 | 0.8752 | 99.12% | 31.29% |
| [PowerDuck](https://doi.org/10.5281/zenodo.6974112) | Substation GOOSE packet | 1,133,589 | 0.0599 | 0.038% | 15.53% |

For the two flow datasets, identical numerical feature vectors stayed together in five-fold evaluation. This design does not isolate devices or capture sessions. For PowerDuck, each of four folds held out five complete recordings from the [IPAL collection](https://github.com/ipal-ids/ipal_datasets/tree/2fae8546757f82b4840a492cf6351d28f3727e60/PowerDuck/ipal).

The healthcare detector recognised 910 of 922 data alterations but only one of 1,124 spoofing records. The TON_IoT detector flagged 15,646 of 50,000 benign connections. On PowerDuck, the detector missed all 1,044,000 attacker packets from the two flood captures. These results depend on the features, class proportions and partitions used in each testbed.

See `recorded/*_subgroups.csv` and `recorded/PowerDuck_breakdown.csv` for category and capture counts. The compressed score files contain held-out predictions. Supplementary Section S12 describes the full evaluation.

## Reproduce the recorded-data experiments

Extract the framework. Place the three extracted NPZ files in a folder named `matrices` alongside `Code`. From `Code`, run the following in a clean Python 3.12 environment. The original runs used Python 3.12.16.

```sh
python -m pip install -r recorded-requirements.txt
python evaluate.py ../matrices ../rerun
python checks.py ../rerun
python recheck_arx.py ../matrices ../rerun
```

To start from source files instead, follow `Code/RECORDED.md`. The download script verifies the 22 input files against the SHA-256 digests in `Code/sources.json`. See the original providers for access and reuse terms.

## Synthetic experiments

The following paths are inside the combined results archive.

| File | Contents |
| --- | --- |
| `synthetic/detector_baselines.csv` | Five classifiers evaluated over five seeds. The ARX detector's mean macro-F1 was 0.9964. |
| `synthetic/detector.json` | Clean, perturbed and label-corruption results. The field `f1` denotes malicious-class F1. |
| `synthetic/seq.json` | Five governance methods on 36 shared ten-epoch trajectories. Match by `scen`, `cond` and `run`. |
| `synthetic/ARX_Nominal_Exposure.csv` | Exposure and commitment outcomes for 30 nominal runs in each of six scenarios. |
| `synthetic/ARX_Paired_Stats.csv` | Paired differences, unadjusted bootstrap intervals and Holm-adjusted significance tests. |

Across simulated healthcare, industrial and smart-grid scenarios, mean transition magnitude was 24.9% lower under nominal inputs and 59.4% lower under perturbed inputs than in the reduced controller. Under perturbation the full controller met the post-escalation target in six of nine runs, compared with eight for the reduced controller. Transition metrics exclude adjacent epochs involving abstention.

All 180 extended nominal runs stayed within the modelled exposure budget. The controller abstained in 266 of 1,800 decisions. The first three nominal runs per scenario also appear in the comparative experiment. **Do not pool these samples.**

Feature perturbations and label corruption were tested on synthetic data. The study does not measure live policy enforcement, service continuity or the feasibility of generating protocol-valid adversarial traffic. A separate local Merkle benchmark checks record inclusion against a trusted root. It does not verify the policy calculations.

## PowerDuck citation

Zemanek, S., Hacker, I., Wolsing, K., Wagner, E., Henze, M., and Serror, M. (2022). *PowerDuck: A GOOSE Data Set of Cyberattacks in Substations* (Version 1.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.6974112
