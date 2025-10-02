# CLI Usage and Flags

BEAST provides a command-line interface (CLI) for flexible execution with various options to customize analysis behavior, input/output paths, and diagnostic settings.

---

## Basic Usage

### Standard Execution

```bash
python binding_analysis/binding_analysis_tool.py
```

This runs with default settings:
- Input directory: `data_input/`
- Output directory: `results/`
- Configuration: `binding_analysis/config.yaml`
- All diagnostics enabled
- All output files generated

---

## Command-Line Flags

### Directory Control

#### `--input_dir DIR`
**Description**: Specify custom input directory containing CSV files

**Default**: `data_input/`

**Usage**:
```bash
python binding_analysis/binding_analysis_tool.py --input_dir /path/to/data
```

**Examples**:
```bash
# Use example data
python binding_analysis/binding_analysis_tool.py --input_dir example_data

# Use absolute path
python binding_analysis/binding_analysis_tool.py --input_dir C:\Users\Name\Desktop\nmr_data

# Use relative path
python binding_analysis/binding_analysis_tool.py --input_dir ../experimental_data
```

**Notes**:
- Path can be absolute or relative
- Directory must exist before running
- All `.csv` files in directory will be processed
- Supports Windows (`\`) and Unix (`/`) path separators

---

#### `--output_dir DIR`
**Description**: Specify custom output directory for results

**Default**: `results/`

**Usage**:
```bash
python binding_analysis/binding_analysis_tool.py --output_dir /path/to/output
```

**Examples**:
```bash
# Separate output by date
python binding_analysis/binding_analysis_tool.py --output_dir results_2024_10_02

# Use absolute path
python binding_analysis/binding_analysis_tool.py --output_dir C:\Users\Name\Documents\analysis_output

# Create hierarchical structure
python binding_analysis/binding_analysis_tool.py --output_dir results/project_A/batch_1
```

**Notes**:
- Directory will be created automatically if it doesn't exist
- Existing files with same names will be overwritten
- Use unique output directories for different analyses to avoid confusion

---

### Configuration Control

#### `--config PATH`
**Description**: Use custom configuration file instead of default

**Default**: `binding_analysis/config.yaml`

**Usage**:
```bash
python binding_analysis/binding_analysis_tool.py --config /path/to/custom_config.yaml
```

**Examples**:
```bash
# High-affinity system configuration
python binding_analysis/binding_analysis_tool.py --config configs/high_affinity.yaml

# Fast screening configuration
python binding_analysis/binding_analysis_tool.py --config configs/fast_screening.yaml

# Publication-quality configuration
python binding_analysis/binding_analysis_tool.py --config configs/publication.yaml
```

**Use cases**:
- **Different systems**: Maintain separate configs for different types of experiments
- **Testing parameters**: Try different initial guesses or bounds
- **Reproducibility**: Archive config with results for future reference
- **Collaboration**: Share optimized configs for specific systems

**Notes**:
- Config file must be valid YAML format
- Invalid config will generate error messages
- See [Configuration Guide](Configuration-Guide) for config file structure

---

### Diagnostic Control

#### `--skip_tests`
**Description**: Disable optional residual diagnostics (Run ratio, Spectral ratio, Zero-crossings, Cook's Distance, Breusch-Godfrey)

**Default**: Tests enabled

**Usage**:
```bash
python binding_analysis/binding_analysis_tool.py --skip_tests
```

**What remains enabled**:
- All criteria (R², RMSE, wRMSE, AIC, BIC)
- Core tests (Shapiro-Wilk, Ljung-Box, RESET, Pearson/Spearman correlation, Rolling R²)
- Basic residual plots

**When to use**:
- **Large batch analyses** - Significantly faster processing
- **Preliminary screening** - Core tests sufficient for initial assessment
- **Known good data** - Optional tests not necessary
- **Time constraints** - Quick turnaround needed

**Performance impact**:
- ~30-40% faster processing for typical datasets
- More significant speedup with many files

**Example workflow**:
```bash
# First pass: Quick screening with core tests only
python binding_analysis/binding_analysis_tool.py --skip_tests --input_dir raw_data

# Second pass: Full diagnostics on promising candidates
python binding_analysis/binding_analysis_tool.py --input_dir selected_data
```

---

### Output Control

#### `--no_normalized`
**Description**: Suppress normalized residual plots from visualization output

**Default**: Normalized plots included

**Usage**:
```bash
python binding_analysis/binding_analysis_tool.py --no_normalized
```

**What changes**:
- Plot files contain only raw residuals
- Normalized residual subplot omitted
- Simpler, cleaner plots for presentations

**When to use**:
- **Publication figures** - Some journals prefer raw residuals only
- **Simpler visualization** - Focus on primary fit quality
- **Presentation slides** - Less cluttered plots
- **Comparison across datasets** - When normalization isn't meaningful

**Note**: Normalized residuals still calculated and saved in CSV files, only plot generation is affected.

---

## Combining Flags

Flags can be combined in any order for maximum flexibility.

### Common Combinations

#### Quick Screening Mode
```bash
python binding_analysis/binding_analysis_tool.py \
  --input_dir raw_data \
  --output_dir screening_results \
  --skip_tests \
  --config configs/fast_screening.yaml
```

**Purpose**: Rapidly process many datasets with minimal diagnostics

---

#### Publication-Ready Analysis
```bash
python binding_analysis/binding_analysis_tool.py \
  --input_dir final_data \
  --output_dir publication_results \
  --config configs/publication.yaml
```

**Purpose**: Full diagnostics with tight tolerances for final analysis

---

#### Custom Workflow
```bash
python binding_analysis/binding_analysis_tool.py \
  --input_dir ../experimental_data/series_A \
  --output_dir results/series_A_analysis \
  --config configs/weak_binding.yaml \
  --no_normalized
```

**Purpose**: Specific experiment series with tailored configuration

---

#### Batch Processing Multiple Directories
```bash
# Process multiple datasets sequentially
python binding_analysis/binding_analysis_tool.py --input_dir data/batch_1 --output_dir results/batch_1
python binding_analysis/binding_analysis_tool.py --input_dir data/batch_2 --output_dir results/batch_2
python binding_analysis/binding_analysis_tool.py --input_dir data/batch_3 --output_dir results/batch_3
```

---

## Advanced Usage

### Shell Scripting (Bash/Linux/Mac)

Create a script `run_analysis.sh`:

```bash
#!/bin/bash

# Configuration
INPUT_BASE="experimental_data"
OUTPUT_BASE="results"
CONFIG="binding_analysis/config.yaml"

# Process each subdirectory
for dir in "$INPUT_BASE"/*; do
    if [ -d "$dir" ]; then
        dirname=$(basename "$dir")
        echo "Processing $dirname..."
        python binding_analysis/binding_analysis_tool.py \
            --input_dir "$dir" \
            --output_dir "$OUTPUT_BASE/$dirname" \
            --config "$CONFIG"
    fi
done

echo "All analyses complete!"
```

Make executable and run:
```bash
chmod +x run_analysis.sh
./run_analysis.sh
```

---

### Batch Script (Windows)

Create a script `run_analysis.bat`:

```batch
@echo off
setlocal enabledelayedexpansion

set INPUT_BASE=experimental_data
set OUTPUT_BASE=results
set CONFIG=binding_analysis\config.yaml

for /d %%d in (%INPUT_BASE%\*) do (
    echo Processing %%~nxd...
    python binding_analysis\binding_analysis_tool.py ^
        --input_dir "%%d" ^
        --output_dir "%OUTPUT_BASE%\%%~nxd" ^
        --config "%CONFIG%"
)

echo All analyses complete!
pause
```

Run by double-clicking or from command prompt:
```cmd
run_analysis.bat
```

---

### Python Script Integration

Integrate BEAST into larger Python workflows:

```python
import subprocess
import os

# Define analysis parameters
datasets = {
    'high_affinity': {
        'input': 'data/high_K',
        'output': 'results/high_K',
        'config': 'configs/high_affinity.yaml'
    },
    'weak_binding': {
        'input': 'data/weak_K',
        'output': 'results/weak_K',
        'config': 'configs/weak_binding.yaml'
    }
}

# Run analyses
for name, params in datasets.items():
    print(f"Analyzing {name}...")
    
    cmd = [
        'python',
        'binding_analysis/binding_analysis_tool.py',
        '--input_dir', params['input'],
        '--output_dir', params['output'],
        '--config', params['config']
    ]
    
    result = subprocess.run(cmd, capture_output=True, text=True)
    
    if result.returncode == 0:
        print(f"{name} completed successfully")
    else:
        print(f"{name} failed: {result.stderr}")

print("All analyses complete!")
```

---

## Output Structure

When running with custom directories, output structure is preserved:

```
results/
├── dataset1_results.csv          # Fit parameters for all models
├── dataset1_combined.csv         # Model comparison summary
├── dataset1_plot.png             # Visualization
├── dataset2_results.csv
├── dataset2_combined.csv
├── dataset2_plot.png
└── log.txt                       # Comprehensive execution log
```

### Output File Contents

#### `*_results.csv`
- Fitted parameters for each model
- Standard errors
- All diagnostic metrics
- Point-by-point residuals
- Individual test results

#### `*_combined.csv`
- Side-by-side model comparison
- AIC/BIC rankings
- Best model recommendation
- Summary statistics

#### `*_plot.png`
- Experimental data points (black circles)
- Fitted curves for all models (colored lines)
- Residual plots (raw and/or normalized)
- Legend with model names and R² values

#### `log.txt`
- Timestamp and execution details
- File processing sequence
- Parameter estimates with uncertainties
- Diagnostic tables for each model
- Warnings and errors

---

## Error Handling

### Common Errors and Solutions

#### "Input directory not found"
```bash
Error: Input directory 'data_input/' does not exist
```

**Solution**: Create directory or specify correct path
```bash
mkdir data_input
# or
python binding_analysis/binding_analysis_tool.py --input_dir existing_folder
```

---

#### "No CSV files found"
```bash
Warning: No .csv files found in input directory
```

**Solution**: Check file format and location
- Ensure files have `.csv` extension (not `.CSV` or `.txt`)
- Verify files are in specified input directory
- Check file permissions

---

#### "Invalid configuration file"
```bash
Error: Could not parse config.yaml: Invalid YAML syntax
```

**Solution**: Validate YAML syntax
- Check indentation (use spaces, not tabs)
- Verify quotation marks are balanced
- Use YAML validator (e.g., yamllint)

---

#### "Permission denied"
```bash
Error: Permission denied when writing to results/
```

**Solution**: Check directory permissions
```bash
# Linux/Mac
chmod 755 results/

# Windows: Right-click → Properties → Security → Edit permissions
```

---

#### "Module not found"
```bash
ModuleNotFoundError: No module named 'scipy'
```

**Solution**: Install dependencies
```bash
pip install -r binding_analysis/requirements.txt
```

---

## Performance Tips

### Optimize for Speed

1. **Use `--skip_tests`** for large batch analyses
2. **Reduce `maxfev`** in config if fits converge quickly
3. **Disable plots** if only CSV results needed (modify config)
4. **Process files in parallel** using shell scripts with `&` (Unix) or `start` (Windows)

### Optimize for Quality

1. **Enable all diagnostics** (default behavior)
2. **Increase `maxfev`** to 200000+ in config
3. **Use tight tolerances** (1e-8) in config
4. **Run multiple times** with different initial guesses

---

## Troubleshooting Workflow

If analysis fails or gives unexpected results:

1. **Check input files**
   ```bash
   python binding_analysis/binding_analysis_tool.py --input_dir example_data
   ```
   If example data works, issue is with your CSV format

2. **Enable debug logging**
   - Modify config: `log_level: DEBUG`
   - Examine `log.txt` for detailed execution trace

3. **Test single file**
   - Create directory with one problematic CSV
   - Run analysis and examine diagnostics

4. **Validate configuration**
   ```bash
   python -c "import yaml; yaml.safe_load(open('binding_analysis/config.yaml'))"
   ```
   Should complete without errors

5. **Check dependencies**
   ```bash
   pip list | grep -E "(scipy|numpy|pandas|matplotlib|statsmodels)"
   ```
   All should show installed versions

---

## Environment Variables (Advanced)

Set persistent options via environment variables (Unix/Mac):

```bash
# Add to ~/.bashrc or ~/.zshrc
export BEAST_INPUT_DIR="$HOME/nmr_data"
export BEAST_OUTPUT_DIR="$HOME/analysis_results"
export BEAST_CONFIG="$HOME/configs/default.yaml"

# Use in script
python binding_analysis/binding_analysis_tool.py \
    --input_dir "${BEAST_INPUT_DIR}" \
    --output_dir "${BEAST_OUTPUT_DIR}" \
    --config "${BEAST_CONFIG}"
```

Windows (PowerShell):
```powershell
# Add to PowerShell profile
$env:BEAST_INPUT_DIR = "C:\Users\Name\nmr_data"
$env:BEAST_OUTPUT_DIR = "C:\Users\Name\analysis_results"
$env:BEAST_CONFIG = "C:\Users\Name\configs\default.yaml"
```

---

## Quick Reference

### Most Common Commands

```bash
# Standard analysis
python binding_analysis/binding_analysis_tool.py

# Custom input/output
python binding_analysis/binding_analysis_tool.py --input_dir my_data --output_dir my_results

# Fast screening
python binding_analysis/binding_analysis_tool.py --skip_tests

# Custom configuration
python binding_analysis/binding_analysis_tool.py --config my_config.yaml

# Full custom workflow
python binding_analysis/binding_analysis_tool.py \
    --input_dir data/exp1 \
    --output_dir results/exp1 \
    --config configs/high_K.yaml \
    --skip_tests
```

---

## Help and Documentation

### Get Help

Display help message with all available options:
```bash
python binding_analysis/binding_analysis_tool.py --help
```

### Check Version

Display BEAST version information:
```bash
python binding_analysis/binding_analysis_tool.py --version
```

*(Note: Requires version flag implementation in binding_analysis_tool.py)*

---

## Related Pages

- [Configuration Guide](Configuration-Guide) - Detailed config file options
- [Input Format and File Structure](Input-Format-and-File-Structure) - CSV format requirements
- [Google Colab Integration](Google-Colab-Integration) - Web-based usage

---

## Additional Resources

### Example Workflows

See `example_data/` for:
- Sample CSV files with proper formatting
- Example configuration files for different scenarios
- Shell scripts demonstrating batch processing

### Video Tutorials

*(Future addition: Links to video demonstrations of CLI usage)*

### Community Support

- **Issues**: Report bugs or request features on [GitHub Issues](https://github.com/Deam0on/B_E_A_S_T/issues)
- **Discussions**: Ask questions on [GitHub Discussions](https://github.com/Deam0on/B_E_A_S_T/discussions)
- **Email**: Contact author for complex inquiries

---

[← Return to Wiki Home](Home)