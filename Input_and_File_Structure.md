# Input Format and File Structure

## Input CSV Format

Required columns:

| Column  | Description                        |
|---------|------------------------------------|
| `H`     | Host concentration (mol/L)         |
| `G`     | Guest concentration (mol/L)        |
| `delta` | Observed chemical shift (Hz)       |

Example provided in `example_data/test.csv`.

## Folder Layout

```
mysak_delta_iso/
├── binding_analysis/
│   ├── analysis.py
│   ├── binding_analysis_tool.py
│   ├── models.py
│   ├── utils.py
│   ├── config.yaml
├── results/
├── example_data/
└── tests/
```

---

[Return to Main Wiki](https://github.com/Deam0on/mysak_delta_iso/wiki)