# Unified Energy Valuation Framework – ASCDE Modeling Stack

**[Can Incomplete Generator Outage Records Reverse Transmission Investment Decisions?](https://nousentllc.github.io/Nous-enterprises/findings.html#generator-outage-records)**

[Read the PDF](https://nousentllc.github.io/Nous-enterprises/papers/generator-outage-records/OutageRecords.pdf) · [TeX, Lean and experiments (ZIP)](https://nousentllc.github.io/Nous-enterprises/papers/generator-outage-records/OutageRecords-Preprint.zip) · [Nous summary](https://nousentllc.github.io/Nous-enterprises/findings.html#generator-outage-records)

On a synthetic 17-bus grid, two patterns of generator availability produce the same distribution of reports. Each favors a different upgrade by 1 MWh of expected unserved energy. In one pattern, the reports hide available generation on just 2/3977 of the probability mass (about 0.05%). Equalizing the line ratings removes this reversal. The example shows how network limits can magnify a reporting error. Whether this happens in Texas or California remains open. The study uses no operator event histories.

## Research guide

Reviewed 30 December 2026 · [Transmission study](docs/index.md#outage-chronology) · [Scoring function](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/530929e311691c9fa5a1f2c4c9ac40002ff5356f/uevf/ascde.py#L9-L39) · [Framework definition](https://github.com/nousentllc/UEVF/blob/55ccee76173f300948586b1b7362f2938f406d99/UEVF.tex#L1072-L1124)

### Manuscript and publication

**[When do outage records identify the better transmission upgrade?](https://zenodo.org/records/25832356/files/When-do-outage-records-identify-the-better-transmission-upgrade-v1.1.pdf)** · [DOI 10.5281/zenodo.25832356](https://doi.org/10.5281/zenodo.25832356) · [Hexagon](https://hexagonmath.org/abs/2612.13252v1) · [Summary](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/#outage-paper-ii)

A transmission upgrade helps when a shortage at one end of the line coincides with spare generation at the other. Can a weekly outage report tell a planner which of two lines will help more?

On a 73-bus test grid, every distribution consistent with the report in the original simulation library favored CA-1. Pairing the same generator histories with different histories in neighboring areas made CB-1 the better choice under both storage policies. The weekly report and the expected shortfall on the existing grid were unchanged.

The size of the lead matters. In this August 2025 example, no distribution matching the report exactly could give CB-1 a lead of 1% of baseline shortfall. We then allowed each of six reported distributions to differ from its reference by 0.15% in total variation, while limiting the underlying probability shift to 1%. A cap of 847 parts per million on the new combinations still ruled out that lead. At 848 it became possible.

These limits describe what a report permits. To see whether a choice would hold up in a new simulation, we also drew outages using failure and repair rates from another region. Across five August weeks, four of thirty comparisons supported a choice. Only two of those four decisions survived fresh draws on the same calendars. We recommend neither line for construction on this evidence.

**[B22.7 · Can a day of outage data identify the better transmission upgrade?](docs/papers/Outage_Data_and_Upgrade_Choice_v1.0.pdf)** · [Summary](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/#outage-day)

Two outage distributions agree on every thermal unit’s status throughout the second day and on expected unserved energy for the existing grid. They still favor different transmission upgrades. The earlier 0.727771 MW threshold was specific to its sample. Seven blocks in the final series of 64 allow a reversal even with zero measurement error. All 16 tests on reconstructed 2021 and 2022 weather windows already favor CB-1 without the measurement. Validation on independent native grid years remains open.

[Which outage measurements settle a transmission upgrade ranking?](docs/papers/Outage_Chronology_and_Transmission_Rankings_v1.0.pdf) is a separate 41-page working paper. [Read the study summary](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/#outage-chronology).

The UEVF paper defines **Adjusted System-Level Cost of Delivered Electricity** in dollars per value-adjusted MWh. This repository contains a Python screening model. The output column named `ASCDE` uses a different calculation.

### Findings and implications

In the 73-bus study, changing outage order in seven of 512 histories reverses the ranking under weekly foresight. One dated mean selected on this sample restores CB-1. The pooled sample and causal operation retain CB-1 throughout.

The code multiplies expected unserved energy (MWh) by the value of lost load (USD/MWh), then divides by capacity (MW) times `AdjustedELCC` (a fraction). The result is **USD per adjusted MW over the input period**. Compare only like periods and energy definitions.

### Verification and Lean coverage

For a direct check of [compute_ascde](uevf/ascde.py), use 10 MWh, USD 10,000/MWh, 100 MW and a factor of 0.5. The score is USD 2,000 per adjusted MW. This arithmetic check covers the Python function. No Lean proof accompanies the pipeline. The transmission paper’s Lean results concern identification and a storage example. Its network calculations are numerical.

### Negative results and counterexamples

Doubling capacity to 200 MW halves that score even if expected unserved energy stays fixed. A lower score alone cannot establish an avoided outage. Zero adjusted capacity makes the ratio undefined.

### Open questions

Will the chosen hour transfer to independent weather years? Which reference system would establish the change in unserved energy caused by a project? A cost per delivered MWh also requires a delivered-energy series and the remaining system costs.

### Versions and reproduction

Start with the [input schema](data/Readme.md) and [runner](main.py). The [three planning studies](docs/index.md#studies) have separate data and replication packages.

[December 2026 grid studies and model inputs](https://nousentllc.github.io/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/) · [Research catalog](https://nousentllc.github.io/Nous-enterprises/#publications)


## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The catalog identifies the files actually present and distinguishes manuscript artifacts from code, data, or a web resource.


## What the runner writes

| Output | How to interpret it |
| --- | --- |
| `outputs/elcc_summary.csv` | [Mean capacity factor during high net-load hours](uevf/elcc.py), by region and technology, adjusted for penetration. The estimate is a proxy for effective load carrying capability. |
| `outputs/survival_entropy_report.csv` | [Entropy in bits](uevf/survival.py) of operational status within each region and queue year. The runner groups all other statuses together. |
| `outputs/ascde_scores.csv` | [Expected outage cost per adjusted MW](uevf/ascde.py) for each project over the specified period. The caller supplies expected unserved energy. No avoided-energy comparison is implicit. |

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
