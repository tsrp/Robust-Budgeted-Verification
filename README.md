# RAVEN: Robust Budgeted Verification for Long-Horizon Agentic AI Workflows



## Overview

RAVEN (Robust Budgeted Verification for Long-Horizon Agentic AI Workflows) is a research framework for investigating how limited verification resources can be allocated across multi-step autonomous workflows under uncertainty. It uses robust dynamic programming to decide when an optional verification check should be performed or skipped, based on the current workflow step, observable risk level, and remaining verification budget.

This repository contains an executed, self-contained Python notebook implementing the mathematical model, exact policy evaluation, Monte Carlo simulation, baseline comparisons, sensitivity analysis, and publication figures. The experiments are synthetic computational studies, not evaluations of deployed large language model (LLM) agents.

## Research objectives

- Develop a risk-aware, budget-constrained verification policy for long-horizon workflows.
- Investigate the trade-off between clean completion, unsafe termination, safe interruption, and verification consumption.
- Compare robust dynamic programming with nominal optimization and conventional verification policies.
- Examine policy behaviour under risk shifts, degraded verifier performance, and out-of-set stress.
- Support transparent and reproducible computational evaluation.

## Methodology

RAVEN models a finite-horizon workflow with three observable risk states (low, medium, high). Each scenario specifies defect likelihood, verifier sensitivity, repair success probability, false-positive stopping probability, and risk-state transition probabilities.

At each step, the controller selects a binary action: check (1) or skip (0). The optimization objective is

$$J = C - \\lambda U,$$

where $C$ is the probability of clean completion, $U$ is the probability of unsafe termination, and $\\lambda$ is the unsafe-termination penalty. Safe interruption is the third terminal outcome. Optional checks have unit cost and are constrained by the remaining budget.

The robust Bellman recursion is

$$
V_t(b,z)=\\max_{a\\in\\{0,1\\}:a\\le b}\\min_{m\\in\\mathcal M}
\\left[c_m(z,a)\\sum_{z'} P_m(z,z')V_{t+1}(b-a,z')-\\lambda u_m(z,a)\\right].
$$

Here, $t$ denotes the workflow step, $b$ the remaining budget, $z$ the risk state, $m$ a model in the uncertainty set, $c_m$ the clean-continuation probability, and $u_m$ the unsafe-termination probability. The terminal value is one for a surviving workflow at the horizon. Rectangular uncertainty permits model selection at each state/action, rather than simply taking the minimum score over fixed scenarios.

### Verification policies

| Policy | Description |
|---|---|
| No checks | Skips all optional verification |
| Front loaded | Allocates checks to the earliest steps |
| Periodic | Uses evenly spaced verification slots |
| Random | Randomizes verification using the remaining budget and steps |
| High first | Prioritizes high-risk states or checks when the budget must be spent |
| Risk threshold | Prioritizes medium- and high-risk states or checks when the budget must be spent |
| Nominal DP | Optimizes under the nominal model |
| Robust DP (RAVEN) | Optimizes worst-case utility over the specified uncertainty set |

### Experimental scenarios

| Scenario | Purpose |
|---|---|
| Nominal | Reference risk and verification conditions |
| Risk shift | Increased defect likelihood and persistent high risk |
| Weak verifier | Reduced verifier effectiveness, particularly at high risk |
| Outside set | Severe stress scenario excluded from robust optimization |

## Experimental configuration

| Parameter | Default |
|---|---:|
| Workflow horizon | 30 steps |
| Optional verification budget | 9 checks |
| Unsafe-termination penalty | 2.0 |
| Initial risk distribution (low, medium, high) | (0.65, 0.25, 0.10) |
| Policies | 8 |
| Scenarios | 4 |
| Monte Carlo episodes per policy–scenario pair | 100,000 |
| Total synthetic episodes | 3,200,000 |
| Random seed | 20261207 |

The notebook computes exact trajectory probabilities and cross-checks them using Monte Carlo simulation. Sensitivity analysis varies verification budget, workflow horizon, and unsafe-termination penalty using exact evaluation. The original seed scheme is retained; samples across policies should not be assumed independent.

## Key results

The following exact results are recorded in the executed notebook for RAVEN (Robust DP).

| Scenario | Clean completion | Unsafe termination | Safe interruption | Expected checks | Utility |
|---|---:|---:|---:|---:|---:|
| Nominal | 46.29% | 36.31% | 17.40% | 7.1211 | -0.263380 |
| Risk shift | 11.08% | 61.70% | 27.22% | 6.4165 | -1.123191 |
| Weak verifier | 26.63% | 46.09% | 27.28% | 5.8999 | -0.655417 |
| Outside set | 1.87% | 57.03% | 41.09% | 4.2352 | -1.121894 |

### Rectangular worst-case utility

Higher utility is preferable.

| Policy | Worst-case utility |
|---|---:|
| Robust DP (RAVEN) | -1.166482 |
| Nominal DP | -1.173855 |
| Risk threshold | -1.216599 |
| High first | -1.266961 |
| Front loaded | -1.448010 |
| Random | -1.569545 |
| Periodic | -1.571602 |
| No checks | -1.848106 |

RAVEN achieves the highest rectangular worst-case utility among the eight evaluated policies under the specified uncertainty set. It does not outperform every baseline in each fixed scenario: nominal DP leads in nominal and risk-shift scenarios, while risk threshold leads in weak-verifier and outside-set scenarios by the chosen utility metric. Substantial unsafe-termination probabilities remain, especially under stress; the findings do not constitute a deployment safety guarantee.

## Validation

The saved notebook outputs report:

- Probability conservation and verification-budget compliance: PASS.
- Exhaustive comparison with deterministic policies for horizons 1 and 2 and budgets 0 and 1: PASS.
- Robust recursion versus worst-case policy evaluation: PASS.
- Maximum absolute Monte Carlo probability discrepancy: 0.003947 (0.3947 percentage points), below the specified tolerance of 0.012.

The exhaustive comparison is a finite-instance implementation check, not a general proof.

## Repository structure

The notebook is the supplied source artifact. The following directories and files are generated upon execution; they need not be committed to GitHub.

```text
RAVEN-Agentic-AI/
├── README.md
├── RAVEN_Agentic_AI_Executed.ipynb
├── raven_outputs/
│   ├── results/
│   │   ├── main.csv
│   │   ├── monte_carlo.csv
│   │   ├── worst_case.csv
│   │   ├── budget_sweep.csv
│   │   ├── horizon_sweep.csv
│   │   ├── penalty_sweep.csv
│   │   └── validation.txt
│   └── figures/
│       ├── architecture.{pdf,svg,png}
│       ├── outcomes.{pdf,svg,png}
│       ├── budget.{pdf,svg,png}
│       ├── policies.{pdf,svg,png}
│       └── horizon.{pdf,svg,png}
└── RAVEN_Colab_Results.zip
```

## Installation and execution

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `RAVEN_Agentic_AI_Executed.ipynb`.
3. Select **Runtime → Run all** using a CPU runtime.
4. Inspect the tables, figures, and validation outputs.
5. Download the generated ZIP archive using the Files sidebar or the commented download lines in the final export cell.

No GPU, external datasets, API keys, or LLM service is required.

### Local Jupyter environment

Install the dependencies:

```bash
python -m pip install numpy pandas matplotlib jupyter
```

Start Jupyter from the directory containing the notebook:

```bash
jupyter notebook RAVEN_Agentic_AI_Executed.ipynb
```

Run all cells. For reference, the recorded execution environment used Python 3.13.5, NumPy 2.3.5, pandas 2.2.3, and Matplotlib 3.10.8. Other versions have not been verified here.

## Generated outputs

The notebook exports six CSV files, one validation log, and five figures in three formats (PDF, SVG, and 300-DPI PNG), for a total of 15 figure files. The figures cover:

1. Conceptual risk-aware verification architecture.
2. Trajectory outcome comparisons.
3. Verification-budget sensitivity.
4. Nominal and robust policy maps.
5. Horizon and stress analysis.

All generated outputs are packaged into `RAVEN_Colab_Results.zip`.

## Limitations and future research

The current implementation assumes observable discrete risk states, predefined transition and outcome probabilities, unit-cost checks, and immediate terminal outcomes. The architecture figure depicts mandatory authorization, commit brokering, and evidence logging conceptually; these components are not implemented as a live LLM-agent system. The severe stress scenario is excluded from the optimization uncertainty set.

Future research may investigate empirical calibration of risk and verifier probabilities, heterogeneous verification costs, partially observable risk, and evaluation on public agent benchmarks. Real-world experiments are necessary before conclusions about deployed agent reliability or safety can be drawn.


## Keywords

Agentic AI · Robust Dynamic Programming · Budgeted Verification · Risk-Aware Decision-Making · AI Safety · Long-Horizon Workflows · Monte Carlo Simulation · Uncertainty Quantification · Reproducible Research
