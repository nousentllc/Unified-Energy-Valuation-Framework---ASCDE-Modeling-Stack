# Inputs for the UEVF screening model

The [runner](../main.py) needs two JSON files and four CSV files. Prepare these locally. Two default paths use spreadsheet extensions, while the [reader](../uevf/utils.py) expects CSV. Pass each path explicitly.

| Flag | Format | Required fields or structure |
| --- | --- | --- |
| `--config` | JSON | `modeling_parameters` with `peak_percentile` as a fraction and `voll` in USD/MWh. Map technology names to decay constants in `elcc_decay_parameters`. |
| `--penetration` | JSON | A map from ISO to technology to penetration fraction. |
| `--resources` | CSV | `Timestamp`, `ISO`, `TechType`, `CapacityFactor` as a fraction. |
| `--netload` | CSV | `Timestamp`, `ISO`, `NetLoad` on a consistent scale and time basis. |
| `--queue` | CSV | `ProjectID`, `ISO`, `TechType`, `Capacity` in MW, `QueueDate`, `CODDate`, `Status`. The runner marks only `Operational` as a positive event. It derives `QueueYear` if absent. |
| `--eue` | CSV | `ProjectID` and `EUE` in MWh for a common study period. Use one value per project. |

Check the ISO and technology labels, timestamp overlap and project identifiers before running. Missing peak-hour observations can produce zero capacity credit. Require a finite positive adjusted capacity before interpreting any score.

From the [repository root](../Readme.md#data-and-setup), substitute your file paths.

```sh
python3 main.py --pipeline full \
  --config data/modeling_config.json --penetration data/penetration_ratios.json \
  --resources data/resources.csv --netload data/netload.csv \
  --queue data/queue.csv --eue data/eue.csv
```

The [scoring function](../uevf/ascde.py) writes `ASCDE` as `EUE × voll / (Capacity × AdjustedELCC)`. With the units above this is USD per adjusted MW for the input period. The [framework manuscript](https://github.com/nousentllc/UEVF/blob/55ccee76173f300948586b1b7362f2938f406d99/UEVF.tex#L1072-L1124) uses value-adjusted energy in its denominator. The separate scoring stage reads `outputs/elcc_summary.csv` from an earlier run.
