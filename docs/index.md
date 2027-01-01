# Unified Energy Valuation Framework

[Modeling repository](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack) · [Weekly outage study](#outage-paper-ii) · [Earlier outage studies](#outage-day) · [Model inputs](#inputs) · [Nous research](https://nousentllc.github.io/Nous-enterprises/#findings)

The [foundation paper](https://github.com/nousentllc/UEVF/blob/55ccee76173f300948586b1b7362f2938f406d99/UEVF.tex#L1072-L1124) defines Adjusted System-Level Cost of Delivered Electricity (ASCDE) in dollars per value-adjusted MWh. The Python model uses the same label for a different quantity. The [scoring function](https://github.com/nousentllc/Unified-Energy-Valuation-Framework---ASCDE-Modeling-Stack/blob/530929e311691c9fa5a1f2c4c9ac40002ff5356f/uevf/ascde.py#L9-L39) divides expected outage cost by adjusted capacity.

**Read the model score as dollars per adjusted MW over the input period.** For example, 10 MWh of expected unserved energy at USD 10,000/MWh costs USD 100,000. A 100 MW project with a capacity factor adjustment of 0.5 has 50 adjusted MW. The score is USD 2,000 per adjusted MW. A separate comparison against a reference system is needed to measure avoided outages.

<a id="generator-outage-records"></a>

## Can Incomplete Generator Outage Records Reverse Transmission Investment Decisions?

*Justin Candler · Preprint v1.0 · January 1, 2027 · 49 pages*

[Read the PDF](https://nousentllc.github.io/Nous-enterprises/papers/generator-outage-records/OutageRecords.pdf) · [TeX, Lean and experiments (ZIP)](https://nousentllc.github.io/Nous-enterprises/papers/generator-outage-records/OutageRecords-Preprint.zip) · [Nous summary](https://nousentllc.github.io/Nous-enterprises/findings.html#generator-outage-records)

A generator returns to service just before peak demand, but its outage report still lists it as unavailable. Could that delay change which transmission line a planner should upgrade?

On a synthetic 17-bus grid, two patterns of generator availability produce the same distribution of reports. Each favors a different upgrade by 1 MWh of expected unserved energy. In one pattern, the reports hide available generation on just 2/3977 of the probability mass (about 0.05%). Equalizing the line ratings removes this reversal.

The example shows how network limits can magnify a reporting error. Whether this happens in Texas or California remains open. The study uses no operator event histories. The companion includes 63 Lean proof targets for selected mathematical steps. CC BY 4.0 excludes the Nous logo and separately licensed third-party material.

<a id="outage-paper-ii"></a>

## When do outage records identify the better transmission upgrade?

*Justin Candler · Working paper v1.1 · December 31, 2026 · 69 pages*

[DOI 10.5281/zenodo.25832356](https://doi.org/10.5281/zenodo.25832356) · [Hexagon](https://hexagonmath.org/abs/2612.13252v1) · [Read the PDF](https://zenodo.org/records/25832356/files/When-do-outage-records-identify-the-better-transmission-upgrade-v1.1.pdf) · [Nous summary](https://nousentllc.github.io/Nous-enterprises/findings.html#outage-paper-ii)

A transmission upgrade helps when a shortage at one end of the line coincides with spare generation at the other. Can a weekly outage report tell a planner which of two lines will help more?

On a 73-bus test grid, every distribution consistent with the report in the original simulation library favored CA-1. Pairing the same generator histories with different histories in neighboring areas made CB-1 the better choice under both storage policies. The weekly report and the expected shortfall on the existing grid were unchanged.

The size of the lead matters. In this August 2025 example, no distribution matching the report exactly could give CB-1 a lead of 1% of baseline shortfall. We then allowed each of six reported distributions to differ from its reference by 0.15% in total variation, while limiting the underlying probability shift to 1%. A cap of 847 parts per million on the new combinations still ruled out that lead. At 848 it became possible.

These limits describe what a report permits. To see whether a choice would hold up in a new simulation, we also drew outages using failure and repair rates from another region. Across five August weeks, four of thirty comparisons supported a choice. Only two of those four decisions survived fresh draws on the same calendars. We recommend neither line for construction on this evidence.

The earlier studies below explain why the analysis moved from [one selected hour](#outage-chronology) to [a complete day](#outage-day) and then to joint weekly records. Both earlier studies use two 100 MW upgrades. The main comparison in the weekly study uses 100 MW for CA-1 and 75 MW for CB-1.

<a id="outage-day"></a>

## Can a day of outage data identify the better transmission upgrade?

*Justin Candler · Working paper 1.0 · December 30, 2026*

[Read the paper (PDF, 40 pages)](papers/Outage_Data_and_Upgrade_Choice_v1.0.pdf) · [Nous summary](https://nousentllc.github.io/Nous-enterprises/findings.html#outage-day) · [Earlier study](#outage-chronology)

Two outage distributions agree on every thermal unit’s status throughout the second day and on expected unserved energy for the existing grid. They still favor different transmission upgrades.

On a 73-bus test grid, changing the order of outages in just three of 512 histories moves the weekly advantage from 1.693 MWh for CA-1 to 0.861 MWh for CB-1. Both upgrades add 100 MW at equal assumed cost. The comparison assumes a full week of foresight.

The earlier 0.727771 MW threshold was specific to its sample. Seven blocks in the final series of 64 allow a reversal even with zero measurement error. All 16 tests on reconstructed 2021 and 2022 weather windows already favor CB-1 without the measurement. Validation on independent native grid years remains open.

<a id="outage-chronology"></a>

## Which outage measurements settle a transmission upgrade ranking?

*Justin Candler · Working paper 1.0 · December 30, 2026*

[Read the paper (PDF, 41 pages)](papers/Outage_Chronology_and_Transmission_Rankings_v1.0.pdf) · [Nous research summary](https://nousentllc.github.io/Nous-enterprises/findings.html#outage-chronology)

A storage operator can use an early charging opportunity to cover a later shortage. Reversing those events changes what the battery can do. A separate 73-bus reliability study compares two equal-cost 100 MW transmission uprates using the same demand and renewable generation calendar.

In one block of 512 simulated histories, changing outage order in seven histories shifted the weekly advantage from **3.819 MWh for CB-1** to **0.095 MWh for CA-1** under perfect foresight. Both distributions preserved mean baseline unserved energy and the counts of each generator-state transition by hour of day. They differed on 413 of 504 dated area means.

**How accurate must an extra measurement be?** With baseline loss fixed, matching the mean unavailable thermal capacity in Area 1 at 17:00 on July 25 kept CB-1 ahead. The first attainable tie required a change of approximately **0.727771 MW** from the native mean of 132.75390625 MW. The bound applies to a simulated population mean. It gives no field instrument specification.

The hour was selected on these data. The reversal did not occur with causal operation, without storage or in the pooled 1,024 histories. Independent weather years remain untested. The Lean results cover mathematical statements about information and ranking. The grid dispatch is numerical.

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
