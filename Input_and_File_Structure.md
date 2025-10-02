# Input Format and File Structure

This page describes the required format for input CSV files and the recommended project folder structure.

---

## Input CSV Format

BEAST expects CSV files with specific column headers. Each row represents one titration point.

### Required Columns

| Column  | Description                        | Units  | Example |
|---------|------------------------------------|--------|---------|
| `H`     | Total host concentration           | mol/L  | 0.001   |
| `G`     | Total guest concentration          | mol/L  | 0.0005  |
| `delta` | Observed chemical shift change     | Hz     | 25.3    |

### Important Notes

- **Column names are case-sensitive** - Use exactly `H`, `G`, and `delta`
- **Decimal separator**: Use period (`.`) not comma (`,`)
- **Missing values**: Not supported - all rows must have complete data
- **Units**: 
  - Concentrations must be in mol/L (M)
  - Chemical shifts can be in Hz or ppm (the tool treats them as relative changes)
  - Be consistent across all files in a batch

### Example File Structure

```csv
H,G,delta
0.001,0.0,0.0
0.001,0.0001,5.2
0.001,0.0002,9.8
0.001,0.0003,13.7
0.001,0.0005,19.4
0.001,0.001,28.1
0.001,0.002,35.6
```

**Example files** are provided in the `example_data/` folder:
- `SYN_1_TCNB.csv`
- `ANTI_1_TCNB.csv`
- Additional test datasets

### File Naming

- Use descriptive filenames (e.g., `host_guest_system.csv`)
- Avoid spaces - use underscores (`_`) or hyphens (`-`)
- The filename (without `.csv`) will be used in output file names

---

## Folder Structure

### Recommended Layout

```
B_E_A_S_T/
├── binding_analysis/           # Main package directory
│   ├── __init__.py
│   ├── analysis.py            # Core analysis functions
│   ├── binding_analysis_tool.py  # CLI entry point
│   ├── models.py              # Binding isotherm models
│   ├── utils.py               # Helper functions
│   ├── config.yaml            # Configuration file
│   └── requirements.txt       # Python dependencies
│
├── data_input/                # Default input folder (create this)
│   └── your_data.csv          # Place your CSV files here
│
├── results/                   # Default output folder (auto-created)
│   ├── *_results.csv          # Per-file results
│   ├── *_plot.png             # Visualization outputs
│   └── log.txt                # Execution log
│
├── example_data/              # Example datasets
│   ├── SYN_1_TCNB.csv
│   ├── ANTI_1_TCNB.csv
│   └── colab_template.ipynb
│
├── tests/                     # Unit tests (optional)
│
├── setup.py                   # Package installation script
├── README.md                  # Main documentation
├── LICENSE                    # MIT License
└── MODEL_PROOFS.md           # Mathematical derivations
```

### Directory Descriptions

#### `binding_analysis/`
The core package containing all analysis code. You don't need to modify this unless extending functionality.

#### `data_input/`
**Create this folder** and place your experimental CSV files here. You can use a custom folder with the `--input_dir` flag.

#### `results/`
Auto-created on first run. Contains all output files:
- CSV files with fit parameters and diagnostics
- PNG plots showing fitted curves and residuals
- `log.txt` with detailed execution information

#### `example_data/`
Pre-loaded example datasets for testing and learning. These demonstrate proper CSV formatting.

---

## Input Data Guidelines

### Data Quality Requirements

1. **Minimum data points**: At least 8-10 points recommended for reliable fitting
2. **Concentration range**: Should span from low (near zero binding) to saturation
3. **Data ordering**: Not required - the tool will sort by host concentration
4. **Replicates**: Not currently supported - average replicates before input

### Common Issues

| Issue | Solution |
|-------|----------|
| "Column 'H' not found" | Check column names are exactly `H`, `G`, `delta` |
| "Invalid concentration value" | Ensure no negative or non-numeric values |
| Poor fit quality | Check that concentration range shows saturation behavior |
| Empty results | Verify CSV file is in the correct input directory |

### Tips for Best Results

- **Include saturation points**: Add data points where Δδ plateaus
- **Avoid outliers**: Pre-screen data for experimental errors
- **Check concentration accuracy**: Errors in pipetting affect fitted constants
- **Use consistent units**: Don't mix mM and M in the same file

---

## Batch Processing

BEAST automatically processes **all CSV files** in the input directory.

### To process multiple datasets:

1. Place all CSV files in `data_input/` (or your custom folder)
2. Run once: `python binding_analysis/binding_analysis_tool.py`
3. Each file generates its own set of output files in `results/`

### Output file naming:

For input file `my_experiment.csv`, outputs will be:
- `my_experiment_results.csv` - Fit parameters and diagnostics
- `my_experiment_plot.png` - Visualization
- `my_experiment_combined.csv` - All models compared

---

## Custom Directory Usage

Override default directories using command-line flags:

```bash
# Use custom input and output folders
python binding_analysis/binding_analysis_tool.py \
  --input_dir /path/to/my/data \
  --output_dir /path/to/my/results
```

See [CLI Usage and Flags](CLI_Usage_and_Flags) for more options.

---

## Related Pages

- [Configuration Guide](Configuration_Guide) - Customize analysis parameters
- [CLI Usage and Flags](CLI_Usage_and_Flags) - Command-line options
- [Binding Models and Theory](Binding_Models_and_Theory) - Model descriptions

---

[← Return to Wiki Home](Home)