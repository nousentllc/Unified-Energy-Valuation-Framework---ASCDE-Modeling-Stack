# Unified Energy Valuation Framework – ASCDE Modeling Stack

[December 2026 grid studies and model inputs](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/) · [Research catalog](https://nousentllc.github.io/Nous-enterprises/#publications)


## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The catalog identifies the files actually present and distinguishes manuscript artifacts from code, data, or a web resource.


This repository hosts the modeling architecture, scripts, and analytics pipeline for the **Unified Energy Valuation Framework (UEVF)** and **Adaptive System Capacity & Deliverability Evaluation (ASCDE)**. This stack quantifies project viability, reliability-adjusted contribution, and queue dynamics using empirical queue data, probabilistic modeling, and interconnection-specific friction metrics.

---

## 🧠 Core Concepts

- **UEVF-IQ**: A predictive scoring model that converts raw interconnection queue data into reliability- and finance-adjusted viability scores.
- **ELCC Calibration**: Effective Load Carrying Capability modeled by technology, season, and ISO penetration saturation.
- **ASCDE ($/MWh)**: A monetized reliability value metric based on the project’s ability to reduce Expected Unserved Energy (EUE) under probabilistic demand/generation scenarios.
- **Queue Survival Entropy (bits)**: An information-theoretic measure of uncertainty across queue cohorts or vintages.

---

## 📁 Repository Structure

uevf-ascde-modeling/
├── data/                    # User-supplied inputs (see docs/index.md)
├── notebooks/               # Jupyter notebooks for interactive modeling and charting
├── docs/                    # Documentation and GitHub Pages site content
├── outputs/                 # Generated CSVs, ASCDE rankings, plots, charts
├── uevf/                    # Core Python package modules (config, elcc, survival, ascde, utils)
├── main.py                  # Unified CLI runner for ELCC → Survival → ASCDE pipeline
├── setup.py                 # Package installation script for editable install
├── requirements.txt         # Python dependencies
├── LICENSE                  # MIT license
└── .gitignore               # Files and folders to ignore in Git

---

## ⚙️ Key Scripts

- `main.py` : Unified entry point for running ELCC, survival entropy, and ASCDE in one CLI  
- `uevf/elcc.py` : Core ELCC calculation functions (baseline + penetration decay)  
- `uevf/survival.py` : Survival curve estimation and entropy computation  
- `uevf/ascde.py` : ASCDE score calculation module  
- `uevf/utils.py` : I/O helper functions for CSV loading and saving  

---

## 📊 Key Outputs

- `outputs/ascde_scores.csv`: Project-level ASCDE valuations
- `outputs/survival_entropy_report.csv`: Entropy levels by ISO, year, and technology
- `outputs/elcc_summary.csv`: Peak-hour estimates by region and technology

---

## Data and setup

The public checkout requires external inputs. See the [input guide](docs/index.md#inputs) and [command-line runner](main.py) for the file names and parameters. The three related planning studies each supply a separate replication package.

From the repository root, inspect the available options with the following commands.

```bash
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
python3 main.py --help
```

Pass both JSON files and the four CSV files explicitly to avoid the spreadsheet defaults. Run the full pipeline to generate the capacity estimates before reusing them in standalone scoring.

---

## 🧠 Future Enhancements

- Integrate battery dispatch behavior for hybrid ELCC scoring
- Expand LMP-based curtailment penalty analysis
- Monte Carlo variant for multi-scenario EUE risk modeling

---

## 📄 License

MIT License © 2025 [Nous Enterprise LLC](https://www.linkedin.com/in/justin-candler-83971090/)

---

## 🤝 Contributions

Open to collaboration with grid modelers, ISO economists, or regulatory analysts.  
Contact: nousentllc@gmail.com
