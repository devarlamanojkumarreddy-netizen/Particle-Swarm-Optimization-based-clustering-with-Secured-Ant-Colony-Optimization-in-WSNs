# Particle-Swarm-Optimization-based-clustering-with-Secured-Ant-Colony-Optimization-in-WSNs

# PSO-SACO: PSO-based Clustering with Secured ACO Routing for WSNs

Reference implementation of the **PSO-ACO-ECC-IDS** framework described in the manuscript
*"PSO–SACO – Particle Swarm Optimization based clustering with Secured Ant Colony Optimization Routing in WSNs"*
(A. Nunna, B. S. Venkat, D. M. K. Reddy, S. K. SVN, Vellore Institute of Technology).

The framework runs four tightly coupled components in a single per-round pipeline (Algorithm 9):

1. **PSO cluster-head selection** with a multi-objective fitness (intra-cluster distance, CH-to-BS distance,
   load balance, residual energy) – Section 4.2, Eqs. (9)–(19)
2. **Hybrid Dijkstra–ACO multi-hop routing** between cluster heads and the base station – Section 4.3, Eqs. (20)–(25)
3. **Elliptic curve cryptography (secp160r1)** for key generation, EC-ElGamal encryption and signed key revocation,
   with its energy cost charged in the energy model – Section 4.4.1–4.4.2, Eqs. (6), (26)–(28)
4. **Trust-based intrusion detection** with energy, channel and consistency checks; blacklisted nodes are
   excluded from both PSO and ACO in the next round – Section 4.4.3, Eqs. (29)–(30)

It is compared against **LEACH, PSO-Direct, Random-ACO, DEEC and SEP** in two scenarios (BS at the center, BS outside
the field), with 30-run statistics (95% CI, Wilcoxon rank-sum, one-way ANOVA, Welch ANOVA, Tukey HSD, Games–Howell).

---

## Repository layout

```
pso-saco-wsn/
├── psosaco/                    # library
│   ├── config.py               # all parameters (Table 4) – Config dataclass
│   ├── energy.py               # first-order radio model + ECC cost (Eqs. 1–6)
│   ├── pso.py                  # PSO CH selection, fitness, cluster formation (Eqs. 9–19, Alg. 2–4)
│   ├── aco.py                  # Dijkstra-seeded ACO routing (Eqs. 20–25, Alg. 5)
│   ├── ecc.py                  # secp160r1, EC-ElGamal, ECDSA (Eqs. 26–28, Alg. 6–7)
│   ├── ids.py                  # trust-based IDS with multi-factor checks (Eqs. 29–30, Alg. 8)
│   ├── protocols.py            # proposed framework + LEACH, PSO-Direct, Random-ACO, DEEC, SEP
│   ├── simulator.py            # round-based simulator implementing the pipeline of Algorithm 9
│   ├── stats.py                # CI, Wilcoxon, ANOVA, Welch, Tukey HSD, Games–Howell
│   └── experiments.py          # parallel batch runner, CSV output, plots
├── scripts/                    # one script per experiment in Section 5
│   ├── run_experiments.py      # Scenarios 1 & 2, all protocols (Tables 5–10, 13–15, Figs. 2–5)
│   ├── run_ablation.py         # ablation study, --scenario 1 or 2 (Tables 12 and 16)
│   ├── run_sensitivity.py      # sensitivity to K, P, rho, T_IDS, fitness weights (Section 5.9)
│   ├── run_ids_sweep.py        # IDS confusion matrix vs malicious-node percentage (Table 19)
│   ├── run_aco_convergence.py  # Dijkstra-seeded vs standard ACO convergence (Table 20)
│   ├── run_scalability.py      # component execution time for N = 40…500 (Table 18)
│   ├── overhead_tables.py      # key-revocation traffic and memory overhead (Tables 21–22)
│   ├── run_extras.py           # PSO/ACO convergence and route length at round 1 (Table 17)
│   └── ecc_demo.py             # ECC encryption, tamper/replay rejection, signed revocation
├── tests/test_core.py          # unit tests (pytest)
├── results/                    # outputs written by the scripts (CSV, JSON, PNG)
├── requirements.txt
└── LICENSE
```

## Installation

Python 3.9+ is required.

```bash
git clone https://github.com/<your-account>/pso-saco-wsn.git
cd pso-saco-wsn
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -q tests                             
```

## Quick start

```bash
# ECC demonstration (secp160r1 key generation, encryption, tamper/replay rejection, signed revocation)
python scripts/ecc_demo.py

# Main comparison: 6 protocols x 2 scenarios x 30 runs (~10 min on 2 CPU cores)
python scripts/run_experiments.py --scenario both --runs 30

# Fast check (3 runs, scenario 1 only)
python scripts/run_experiments.py --scenario 1 --runs 3

# Other experiments of Section 5
python scripts/run_ablation.py --runs 30
python scripts/run_ablation.py --runs 30 --scenario 2 --out results/ablation_s2
python scripts/run_extras.py --runs 30
python scripts/run_sensitivity.py --runs 30            # or --params K T_IDS
python scripts/run_ids_sweep.py --runs 30
python scripts/run_aco_convergence.py --runs 30
python scripts/run_scalability.py --runs 5
python scripts/overhead_tables.py
```

Each experiment writes `runs.csv` (one row per run), `summary.csv` (mean and 95% CI), `statistics.json`
(ANOVA, Welch, Tukey HSD, Games–Howell, Wilcoxon) and figures (`lifetime.png`, `alive_nodes.png`) under `results/`.

### Using the library

```python
from psosaco.config import scenario_config
from psosaco.simulator import run_once

cfg = scenario_config(2, seed=7, k_ch=5, malicious_frac=0.10)    # Scenario 2: BS at (50, 120)
res = run_once(cfg, 'PSO-ACO-ECC-IDS')
print(res['FND'], res['HND'], res['LND'], res['PDR'], res['detected'])

# Ablation variants
run_once(cfg.replace(use_ecc=False, use_ids=False), 'PSO-ACO-ECC-IDS')             # PSO + ACO
run_once(cfg.replace(use_ecc=False, use_ids=False), 'PSO-ACO-ECC-IDS', use_aco=False)  # PSO only
```

## Parameters (Table 4)

| Parameter | Value | `Config` field |
|---|---|---|
| Field / nodes / initial energy | 100 × 100 m², N = 40, E₀ = 0.1 J | `area`, `n_nodes`, `e0` |
| BS position | (50, 50) Scenario 1; (50, 120) Scenario 2 | `bs` |
| Cluster heads | K = 5 | `k_ch` |
| E_elec / E_fs / E_mp / E_DA | 50 nJ/bit, 10 pJ/bit/m², 0.0013 pJ/bit/m⁴, 5 nJ/bit | `e_elec`, `e_fs`, `e_mp`, `e_da` |
| Packet size / ECC cost | 8000 bits, 50 nJ/bit (encryption and decryption each) | `packet_bits`, `e_ecc` |
| PSO | P = 30, 100 iterations, w 0.9 → 0.4, c₁ = c₂ = 2, weights (0.3, 0.2, 0.2, 0.3) | `pso_*`, `w_max`, `w_min`, `c1`, `c2`, `fitness_w` |
| ACO | M = 10 ants, 50 iterations, α = 1, β = 2, ρ = 0.1, Q = 100 | `aco_*`, `alpha`, `beta`, `rho`, `q_deposit` |
| IDS | T_IDS = 3 consecutive failures, 10% malicious nodes, channel tolerance 15% | `t_ids`, `malicious_frac`, `channel_loss_tol` |

## Modelling details and choices

The main modelling choices, all of which are stated in the revised manuscript:

* **Rounds.** Every alive, non-blacklisted node produces one 8000-bit packet per round. Members encrypt and send
  to their CH; the CH decrypts, aggregates, re-encrypts and forwards along the ACO route; relays decrypt and
  re-encrypt (Algorithm 9, Step 6). Baselines do not use ECC or the IDS.
* **Attack model.** 10% of nodes are malicious (same nodes for every protocol with the same seed). A malicious node
  fails each expected transmission with probability `malicious_drop_prob` (1.0 by default). Legitimate nodes suffer
  transient losses with probability `env_loss_prob` (2%).
* **Lifetime metrics** (FND/HND/LND) are computed over the *legitimate* nodes; malicious nodes that never transmit
  would otherwise survive indefinitely.
* **IDS counter.** `ids_counter='consecutive'` (default, Table 4) resets the suspicion counter after a successful
  transmission; `'cumulative'` never resets the counter (a variant for comparison; Eq. (29) uses the consecutive counter).
* **Control traffic.** Centralised protocols receive a 200-bit CH-assignment broadcast per round; all members send a
  200-bit join/status message to their CH. PSO and ACO run at the (energy-unconstrained) BS.
* **ACO.** Pheromone is clamped to [τ_min, τ_max] for numerical stability; the routing tree uses the best ant path
  recorded from each CH (Algorithm 5, Steps 4d–5).
* **ECC.** `ecc.py` is a pure-Python secp160r1 implementation for research and demonstration only (it is not
  constant-time and must not be used to protect real data).

## Results produced by this code (30 runs, Table 4 parameters)

These are the results reported in the revised manuscript (Section 5). Mean ± 95% CI, generated with
`python scripts/run_experiments.py --scenario both --runs 30`; per-run values are in `results/scenario*/runs.csv`.

**Scenario 1 – BS at (50, 50)** (manuscript Tables 5–6)

| Protocol | FND | HND | LND | PDR (%) | Energy / delivered packet (mJ) |
|---|---|---|---|---|---|
| LEACH | 77.6 ± 8.5 | 158.1 ± 2.3 | 204.2 ± 2.4 | 83.7 ± 0.3 | 0.68 |
| PSO-Direct | 104.7 ± 1.8 | 125.8 ± 0.9 | 161.4 ± 3.5 | 68.9 ± 0.3 | 1.12 |
| Random-ACO | 82.5 ± 2.2 | 119.0 ± 0.9 | 157.3 ± 3.1 | 72.6 ± 0.6 | 1.06 |
| DEEC | 88.0 ± 2.7 | 120.7 ± 1.3 | 140.1 ± 1.7 | 69.7 ± 0.5 | 1.17 |
| SEP | 50.3 ± 2.2 | 151.0 ± 2.4 | 199.2 ± 2.9 | 80.2 ± 0.4 | 0.78 |
| PSO-ACO-ECC-IDS | 52.6 ± 0.8 | 63.1 ± 0.3 | 79.9 ± 1.7 | 91.6 ± 0.3 | 1.70 |

**Scenario 2 – BS at (50, 120)** (manuscript Tables 7–8)

| Protocol | FND | HND | LND | PDR (%) | Energy / delivered packet (mJ) |
|---|---|---|---|---|---|
| LEACH | 47.0 ± 2.2 | 103.9 ± 3.3 | 181.8 ± 3.4 | 79.4 ± 0.5 | 1.02 |
| PSO-Direct | 103.7 ± 1.7 | 118.3 ± 0.8 | 144.8 ± 3.3 | 67.6 ± 0.3 | 1.21 |
| Random-ACO | 76.5 ± 2.8 | 109.5 ± 1.4 | 151.3 ± 3.2 | 70.2 ± 0.7 | 1.18 |
| DEEC | 74.0 ± 2.6 | 106.5 ± 1.5 | 127.9 ± 2.3 | 68.4 ± 0.5 | 1.34 |
| SEP | 44.9 ± 2.3 | 103.1 ± 3.8 | 174.1 ± 3.8 | 76.1 ± 0.7 | 1.10 |
| PSO-ACO-ECC-IDS | 53.1 ± 0.7 | 60.3 ± 0.3 | 69.5 ± 1.0 | 91.0 ± 0.4 | 1.81 |

**Ablation (Scenario 1, Table 12)**: LND 161.4 (PSO only) → 162.4 (+ACO) → 90.1 (+ECC) → 79.9 (+IDS);
PDR 68.9 → 67.9 → 66.8 → **91.6**.
In the default attack model the IDS blacklisted all four malicious nodes by round 4 in every run.

### Interpreting these numbers

* The framework delivers the highest PDR in both scenarios because the IDS removes packet-dropping nodes, which
  otherwise keep dropping their own packets and, when elected CH, those of their whole cluster.
* With the Table 4 values, ECC costs 0.8 mJ per secured hop (2 × 8000 bit × 50 nJ/bit), about as much as the radio
  energy of a short hop, so the secured framework has the **shortest** lifetime of the six protocols; the ablation
  isolates this effect. This security–lifetime trade-off is the main result of the paper.
* With E₀ = 0.1 J and 8000-bit packets, a node that transmits every round spends at least 0.4 mJ per round, so no node
  can survive much beyond ~250 rounds under these parameters.


