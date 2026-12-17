# ARX-SAPB

How often should a security policy change when intrusion detectors disagree? ARX-SAPB examines this question in simulated healthcare IoT, industrial IoT and smart-grid environments.

At each decision point, the controller uses detector scores and local operating conditions to weigh privacy risk, latency, resource use and operational robustness. It checks candidate policies against the remaining exposure budget and accounts for the cost of changing the previous policy. If no candidate meets the mandatory constraints, the controller abstains.

## Getting started

- For the implementation, download and extract [ARX_SAPB Framework.zip](./ARX_SAPB%20Framework.zip). Open `Code/RUNNING.md` for execution instructions and `Code/requirements.txt` for dependencies.
- To inspect the reported experiments without running the framework, open [ARX_Results_Data](./ARX_Results_Data/). The CSV files open in a spreadsheet. The JSON files contain structured experimental results.

## Supporting data

| File | Contents |
| --- | --- |
| [detector_baselines.csv](./ARX_Results_Data/detector_baselines.csv) | Classification metrics for five detectors across five random seeds, including nominal macro-F1 |
| [detector.json](./ARX_Results_Data/detector.json) | Detector results under clean inputs, feature perturbations and training-label corruption. The field `f1` denotes malicious-class F1 |
| [seq.json](./ARX_Results_Data/seq.json) | Trajectory summaries for five governance methods under nominal and adversarial detector inputs |
| [ARX_Nominal_Exposure.csv](./ARX_Results_Data/ARX_Nominal_Exposure.csv) | Budget use, guard outcomes and abstentions for 180 nominal runs |
| [ARX_Paired_Stats.csv](./ARX_Results_Data/ARX_Paired_Stats.csv) | Paired differences, bootstrap intervals, rank-biserial correlations and Holm-adjusted p-values |
| [README.txt](./ARX_Results_Data/README.txt) | Field definitions, method identifiers and adaptation-delay codes |

## Reading the results

The comparative experiment covers six scenarios, two detector-input conditions and three repetitions per scenario and condition. Each of the 36 trajectories spans ten decision epochs. The five methods share each trajectory, giving 180 method-level records in `seq.json`. Group records by `scen`, `cond` and `run` to compare methods under matched conditions.

The nominal exposure experiment includes 30 runs per scenario. Its first three runs per scenario overlap with the nominal comparison. **Do not pool the two samples.**

Switching rates and transition magnitudes use adjacent epochs in which the controller committed a policy at both epochs. Read these metrics alongside abstention and adaptation outcomes. A low switching rate alone does not establish reliable service.

## Scope

All network observations were generated synthetically. The repository contains simulation results and no captured network traffic. The operational objectives and cumulative exposure budget are modelled quantities. The feature perturbation experiments assess detector sensitivity in standardised coordinates and do not establish that modified observations correspond to protocol-valid traffic.

A separate local Merkle-tree benchmark checks record inclusion against a trusted root. It does not verify the underlying policy calculations.
