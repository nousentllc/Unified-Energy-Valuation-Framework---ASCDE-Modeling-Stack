# Unified Energy Valuation Framework

[Modeling repository](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack) · [Model inputs](#inputs) · [Nous research](https://nousentllc.github.io/Nous-enterprises/#findings)

The [foundation paper](https://github.com/nousentllc/UEVF/blob/55ccee76173f300948586b1b7362f2938f406d99/UEVF.tex#L1072-L1124) defines Adjusted System-Level Cost of Delivered Electricity (ASCDE) in dollars per value-adjusted MWh. The Python model uses the same label for a different quantity. The [scoring function](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/530929e311691c9fa5a1f2c4c9ac40002ff5356f/uevf/ascde.py#L9-L39) divides expected outage cost by adjusted capacity.

**Read the model score as dollars per adjusted MW over the input period.** For example, 10 MWh of expected unserved energy at USD 10,000/MWh costs USD 100,000. A 100 MW project with a capacity factor adjustment of 0.5 has 50 adjusted MW. The score is USD 2,000 per adjusted MW. A separate comparison against a reference system is needed to measure avoided outages.

<a id="studies"></a>
## Three planning tests

*December 2026 · Preprints and replication packages*

These studies use constructed planning cases. Each paper includes its own model and inputs. The figures below describe the examples in those papers and do not estimate outcomes for a particular power market.

### Can one set of capacity credits work across network conditions?

Two transmission regimes on a modified 14-bus network selected the same best resource pair. Each regime admitted an exact score on its own. A common set of credits forced a worst-case error of at least **55.03 MWh** in expected unserved energy over 72 hours, even with separate risk curves. Check the risk ranking of the other portfolios before carrying credits from one regime to another.

[Scalar accreditation paper and files](https://doi.org/10.5281/zenodo.25311445) · [First-edition replication package](https://zenodo.org/records/25310779)

### What if the operator must commit before a line fails?

On a modified 118-bus network, the operator could limit worst-case shortage to **5.68 MWh** by choosing a charging plan after learning which line failed. Committing to one plan in advance raised the minimum to **39.24 MWh**. Only two of 27 comparisons established a positive gap. The other 25 were inconclusive.

[Preventive security paper and files](https://doi.org/10.5281/zenodo.25311314) · [First-edition replication package](https://zenodo.org/records/25310771)

### Can a cheaper expansion be harder to fund?

None of the **14** cheaper reference plans widened the funding gap. At other prices, two designs with reserved access did. The alternatives available to customer groups became cheaper faster than the joint project did, lowering what those groups would be willing to pay together.

[Transmission funding paper and files](https://doi.org/10.5281/zenodo.25311474) · [First-edition replication package](https://zenodo.org/records/25310768)

<a id="inputs"></a>
## Model inputs and code

The [Python runner](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/main.py) checks for all six input files before running a stage. The public repository contains the code. Supply your own configuration and data using the [input schema](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/data/Readme.md).

| Stage | What the code computes | Inputs |
| --- | --- | --- |
| [Peak-hour contribution](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/uevf/elcc.py) | A capacity factor estimate during high net-load hours, adjusted for penetration | Resource and net-load profiles with timestamps, plus penetration and decay parameters |
| [Queue outcomes](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/uevf/survival.py) | Entropy in bits for operational status by region and queue year | Queue and operation dates, status and region |
| [Capacity-based score](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/uevf/ascde.py) | Expected unserved energy times value of lost load, divided by adjusted capacity | Queue, project-level expected unserved energy, value of lost load and the preceding capacity estimates |

The runner reads `data/modeling_config.json` and `data/penetration_ratios.json` by default. Pass CSV files with `--resources`, `--netload`, `--queue` and `--eue`. Two default filenames end in `.xlsx`, but the [input reader](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/uevf/utils.py) expects CSV. Running the scoring stage alone also requires `outputs/elcc_summary.csv`.

[Repository inventory](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/main/docs/ARTIFACT_CATALOG.md) · [Complete publication catalog](https://nousentllc.github.io/Nous-enterprises/#publications)
