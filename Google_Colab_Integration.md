# Google Colab Integration

BEAST can be run entirely in the cloud using Google Colab, requiring no local installation. This is ideal for quick analyses, teaching, demonstrations, or users without Python environments.

---

## Quick Start

### Launch Template Notebook

**Click to open in Google Colab**:  
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_template.ipynb)

**Direct link**:  
[https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_template.ipynb](https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_template.ipynb)

---

## Features

### Cloud-Based Execution
- **No installation required** - Runs entirely in browser
- **No Python knowledge needed** - Pre-configured cells
- **Free compute resources** - Powered by Google
- **Accessible anywhere** - Just need internet connection

### Interactive Interface
- **Upload CSV files** via intuitive file picker
- **Real-time visualization** of fits and residuals
- **Download results** directly to your computer
- **Modify parameters** easily in notebook cells

### Educational Benefits
- **Perfect for teaching** - Students don't need local setup
- **Reproducible examples** - Share exact notebook with colleagues
- **Interactive learning** - Experiment with different models instantly
- **Collaborative** - Share notebooks with collaborators

---

## Step-by-Step Guide

### 1. Open the Template

Click the Colab badge above or visit the direct link. You'll see a notebook interface with pre-written code cells.

**First time using Colab?**
- Sign in with your Google account (free)
- Colab will open in a new browser tab
- You'll see a notebook with text and code cells

---

### 2. Install BEAST

**Run the first code cell** to install BEAST and dependencies:

```python
# Cell 1: Installation
!git clone https://github.com/Deam0on/B_E_A_S_T.git
%cd B_E_A_S_T
!pip install -r binding_analysis/requirements.txt
```

**What this does**:
- Downloads BEAST from GitHub
- Installs required Python packages (scipy, numpy, pandas, etc.)
- Takes ~30-60 seconds

**How to run**: Click the ▶️ play button or press `Shift+Enter`

---

### 3. Upload Your Data

**Run the file upload cell**:

```python
# Cell 2: Upload CSV files
from google.colab import files
import shutil
import os

# Create data directory
os.makedirs('data_input', exist_ok=True)

# Upload files
print("Click 'Choose Files' to upload your CSV data:")
uploaded = files.upload()

# Move uploaded files to data_input directory
for filename in uploaded.keys():
    shutil.move(filename, f'data_input/{filename}')
    print(f"✓ Uploaded: {filename}")
```

**What happens**:
1. A "Choose Files" button appears
2. Select one or more CSV files from your computer
3. Files upload to Colab's temporary storage
4. Files moved to `data_input/` directory

**Supported files**:
- `.csv` format only
- Must have columns: `H`, `G`, `delta`
- See [Input Format](Input-Format-and-File-Structure) for details

**Don't have data yet?**
Skip this step and use the included example data (see Step 4).

---

### 4. Run Analysis

**Option A: Use Example Data**

```python
# Cell 3a: Run with example data
!python binding_analysis/binding_analysis_tool.py \
    --input_dir example_data \
    --output_dir results
```

**What this does**:
- Analyzes pre-loaded example datasets
- Fits all binding models
- Generates plots and CSV files
- Takes ~10-30 seconds per file

---

**Option B: Analyze Your Uploaded Data**

```python
# Cell 3b: Run with uploaded data
!python binding_analysis/binding_analysis_tool.py \
    --input_dir data_input \
    --output_dir results
```

**What this does**:
- Analyzes your uploaded CSV files
- Same fitting and diagnostic process
- Output saved to `results/` directory

---

**Option C: Custom Configuration**

```python
# Cell 3c: Run with custom settings
!python binding_analysis/binding_analysis_tool.py \
    --input_dir data_input \
    --output_dir results \
    --config binding_analysis/config.yaml \
    --skip_tests
```

**Custom flags**:
- `--config`: Use modified configuration
- `--skip_tests`: Faster processing (skips optional diagnostics)
- `--no_normalized`: Simpler plots (raw residuals only)

See [CLI Usage and Flags](CLI-Usage-and-Flags) for all options.

---

### 5. View Results

**Display plots in notebook**:

```python
# Cell 4: Display results
from IPython.display import Image, display
import glob

# Find all generated plots
plot_files = glob.glob('results/*_plot.png')

# Display each plot
for plot_file in plot_files:
    print(f"\n{'='*60}")
    print(f"Results: {plot_file}")
    print('='*60)
    display(Image(filename=plot_file))
```

**What you'll see**:
- Fitted curves for all models (colored lines)
- Experimental data points (black circles)
- Residual plots showing fit quality
- Legend with model names and R² values

---

**View diagnostic tables**:

```python
# Cell 5: Display diagnostic summary
!cat results/log.txt | grep -A 20 "=== Model:"
```

**What you'll see**:
- Fitted parameters for each model
- Diagnostic test results (pass/fail)
- Best model recommendations
- Statistical metrics (R², AIC, BIC)

---

### 6. Download Results

**Download all results as ZIP**:

```python
# Cell 6: Package and download results
!zip -r results.zip results/
files.download('results.zip')
```

**What's included**:
- `*_results.csv` - Fitted parameters and diagnostics
- `*_combined.csv` - Model comparison summary
- `*_plot.png` - Visualization plots
- `log.txt` - Comprehensive execution log

**Or download individual files**:

```python
# Download specific file
files.download('results/my_experiment_plot.png')
```

---

## Advanced Usage

### Modify Configuration in Colab

Edit config before running:

```python
# Cell: Modify configuration
config_content = """
general:
  maxfev: 200000
  advanced_residuals: true

models:
  "1:1 (HG)":
    initial_guess: [5000.0, 25.0]  # Higher affinity system
    bounds:
      lower: [1000.0, -1000.0]
      upper: [1.0e10, 1000.0]
"""

# Save custom config
with open('binding_analysis/config_custom.yaml', 'w') as f:
    f.write(config_content)

# Run with custom config
!python binding_analysis/binding_analysis_tool.py \
    --config binding_analysis/config_custom.yaml \
    --input_dir data_input \
    --output_dir results
```

---

### Process Multiple Datasets Sequentially

```python
# Cell: Batch processing
datasets = ['dataset1.csv', 'dataset2.csv', 'dataset3.csv']

for dataset in datasets:
    print(f"\n{'='*60}")
    print(f"Processing: {dataset}")
    print('='*60)
    
    # Create separate output directory for each
    output_dir = f"results/{dataset.replace('.csv', '')}"
    
    !python binding_analysis/binding_analysis_tool.py \
        --input_dir data_input/{dataset} \
        --output_dir {output_dir}
```

---

### Interactive Parameter Exploration

Use widgets for interactive parameter adjustment:

```python
# Cell: Interactive fitting
from ipywidgets import interact, FloatSlider
import matplotlib.pyplot as plt
import numpy as np

def plot_1to1_binding(K_HG, d_inf):
    """Interactive 1:1 binding curve"""
    H0 = 0.001  # 1 mM host
    G0 = np.linspace(0, 0.005, 50)  # 0-5 mM guest
    
    # Calculate [HG]
    term = H0 + G0 + 1/K_HG
    HG = 0.5 * (term - np.sqrt(term**2 - 4*H0*G0))
    
    # Calculate Δδ
    delta = d_inf * HG / G0
    
    # Plot
    plt.figure(figsize=(8, 5))
    plt.plot(G0*1000, delta, 'b-', linewidth=2)
    plt.xlabel('Guest Concentration (mM)', fontsize=12)
    plt.ylabel('Δδ (Hz)', fontsize=12)
    plt.title(f'1:1 Binding: K = {K_HG:.0f} M⁻¹, Δδ∞ = {d_inf:.1f} Hz', fontsize=14)
    plt.grid(alpha=0.3)
    plt.tight_layout()
    plt.show()

# Interactive sliders
interact(plot_1to1_binding,
         K_HG=FloatSlider(min=100, max=100000, step=100, value=5000, description='K (M⁻¹)'),
         d_inf=FloatSlider(min=5, max=100, step=5, value=30, description='Δδ∞ (Hz)'))
```

**Benefits**:
- Explore how parameters affect curves
- Develop intuition for model behavior
- Estimate reasonable initial guesses
- Educational demonstrations

---

### Save Session for Later

```python
# Cell: Save notebook state
# Mount Google Drive
from google.colab import drive
drive.mount('/content/drive')

# Copy results to Drive
!cp -r results/ /content/drive/MyDrive/BEAST_results/

print("✓ Results saved to Google Drive")
print("  Location: MyDrive/BEAST_results/")
```

**Note**: Colab sessions are temporary (max ~12 hours). Save important results to Google Drive.

---

## Troubleshooting

### Common Issues and Solutions

#### "Module not found" error
```python
# Solution: Reinstall dependencies
!pip install --upgrade scipy numpy pandas matplotlib statsmodels pyyaml
```

---

#### "No CSV files found"
**Cause**: Files not uploaded or in wrong directory

**Solution**:
```python
# Check what files are present
!ls -la data_input/

# Re-upload files
from google.colab import files
uploaded = files.upload()
```

---

#### "Runtime disconnected"
**Cause**: Colab session timed out (inactive >90 minutes) or exceeded resources

**Solution**:
1. Reconnect runtime (button at top right)
2. Re-run installation cells
3. Re-upload data if needed
4. Continue analysis

---

#### Upload button not appearing
**Cause**: Browser blocking file picker

**Solution**:
- Check browser console for errors
- Try different browser (Chrome recommended)
- Disable browser extensions temporarily
- Refresh page and re-run cell

---

#### Plots not displaying
**Cause**: Display cell not run or plot files missing

**Solution**:
```python
# Verify plots were generated
!ls -la results/*.png

# Re-display
from IPython.display import Image, display
display(Image(filename='results/your_file_plot.png'))
```

---

#### Out of memory error
**Cause**: Very large datasets or many files

**Solution**:
- Process files one at a time
- Use `--skip_tests` flag
- Restart runtime to clear memory
- Consider local installation for large batches

---

## Colab Tips and Tricks

### Keyboard Shortcuts

- **Run cell**: `Shift + Enter`
- **Insert cell above**: `Ctrl/Cmd + M, A`
- **Insert cell below**: `Ctrl/Cmd + M, B`
- **Delete cell**: `Ctrl/Cmd + M, D`
- **Comment code**: `Ctrl/Cmd + /`
- **Show shortcuts**: `Ctrl/Cmd + M, H`

---

### Runtime Management

**Check available resources**:
```python
# Cell: Check RAM and disk
!free -h  # RAM usage
!df -h    # Disk usage
```

**Upgrade to Colab Pro** (optional, paid):
- More RAM (up to 50GB vs 12GB)
- Longer runtimes (24h vs 12h)
- Faster GPUs (not needed for BEAST)
- Background execution

---

### Save Notebook to GitHub

```python
# File → Save a copy in GitHub
# Specify: Deam0on/B_E_A_S_T/main/my_analysis.ipynb
```

**Benefits**:
- Version control
- Share with collaborators
- Preserve analysis workflow

---

## Example Notebooks

### Basic Analysis
Pre-configured for standard 1:1 binding analysis with example data.

**Launch**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_template.ipynb)

---

### Advanced Multi-Equilibrium
Demonstrates complex system analysis with custom configuration.

**Launch**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_advanced.ipynb)

*(Note: Create this notebook if it doesn't exist)*

---

### Interactive Tutorial
Step-by-step guide with explanations and exercises.

**Launch**: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Deam0on/B_E_A_S_T/blob/main/example_data/colab_tutorial.ipynb)

*(Note: Create this notebook if it doesn't exist)*

---

## Limitations

### Colab-Specific Constraints

1. **Session timeout** - Maximum ~12 hours of inactivity
2. **Storage limits** - ~100GB disk space (temporary)
3. **No persistent storage** - Files deleted when runtime disconnects
4. **Internet required** - Cannot work offline
5. **Compute limits** - Fair usage policies apply

### Recommendations

- **Large projects** (>50 files): Use local installation
- **Production pipelines**: Use local installation
- **Quick analyses** (<10 files): Colab is perfect
- **Teaching/demos**: Colab is ideal
- **Collaboration**: Colab excellent for sharing

---

## Comparison: Colab vs Local

| Feature | Google Colab | Local Installation |
|---------|--------------|-------------------|
| **Setup time** | Instant | ~10 minutes |
| **Python required** | No | Yes |
| **Internet required** | Yes | No (after install) |
| **Storage** | Temporary | Persistent |
| **Performance** | Good | Depends on hardware |
| **Batch processing** | Limited | Unlimited |
| **Best for** | Quick analysis, teaching | Production, large batches |

---

## Educational Use Cases

### Teaching Binding Models

**Advantages**:
- Students don't need to install software
- Consistent environment for entire class
- Easy to distribute and collect assignments
- Interactive exploration of parameter effects

**Sample exercise**:
```python
# Assignment: Analyze your experimental data
# 1. Upload your CSV file
# 2. Run BEAST analysis
# 3. Answer these questions:
#    - Which model fits best? (check AIC/BIC)
#    - What is the binding constant?
#    - Are all diagnostic tests passed?
# 4. Download and submit results ZIP
```

---

### Research Collaboration

**Workflow**:
1. **Share notebook link** with collaborators
2. **Include data and config** in notebook
3. **Collaborators run analysis** identically
4. **Compare results** in meetings
5. **Version control** via GitHub

**Benefits**:
- Reproducible analysis
- No "works on my machine" issues
- Easy to update and re-share

---

### Presentations and Demos

**Live demonstration**:
1. Open Colab notebook during presentation
2. Upload demo data in real-time
3. Run analysis while audience watches
4. Show plots immediately
5. Answer questions interactively

---

## Best Practices

### Organize Your Notebook

```python
# ==================================================
# SECTION 1: SETUP
# ==================================================

# Cell 1.1: Install BEAST
!git clone https://github.com/Deam0on/B_E_A_S_T.git
# ... installation code

# Cell 1.2: Import libraries
import pandas as pd
import matplotlib.pyplot as plt
# ... imports

# ==================================================
# SECTION 2: DATA UPLOAD
# ==================================================

# Cell 2.1: Upload files
from google.colab import files
# ... upload code

# ==================================================
# SECTION 3: ANALYSIS
# ==================================================

# Cell 3.1: Run BEAST
!python binding_analysis/binding_analysis_tool.py # ...

# ==================================================
# SECTION 4: RESULTS
# ==================================================

# Cell 4.1: Display plots
# ... display code
```

---

### Document Your Analysis

Use markdown cells to explain:
- **Purpose** of analysis
- **Data source** and experimental details
- **Parameter choices** and rationale
- **Interpretation** of results
- **Conclusions** and next steps

---

### Save Important Outputs

```python
# Save key results to variables for later use
import pandas as pd

# Read results
results = pd.read_csv('results/experiment_results.csv')

# Extract best model
best_model = results.loc[results['AIC'].idxmin()]

print(f"Best Model: {best_model['Model']}")
print(f"K = {best_model['K_HG']:.0f} M⁻¹")
print(f"R² = {best_model['R2']:.4f}")
```

---

## Additional Resources

### Video Tutorials

*(Future addition: Links to video walkthroughs)*

- Getting started with Colab
- Uploading and analyzing data
- Interpreting results
- Advanced customization

---

### Support

**Questions about Colab notebook**:
- Open [GitHub Issue](https://github.com/Deam0on/B_E_A_S_T/issues) with "Colab" tag
- Post in [Discussions](https://github.com/Deam0on/B_E_A_S_T/discussions)

**General Colab help**:
- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)
- [Colab Tutorials](https://colab.research.google.com/notebooks/intro.ipynb)

---

## Related Pages

- [CLI Usage and Flags](CLI-Usage-and-Flags) - Command-line reference
- [Input Format and File Structure](Input-Format-and-File-Structure) - CSV requirements
- [Configuration Guide](Configuration-Guide) - Customize analysis
- [Binding Models and Theory](Binding-Models-and-Theory) - Understand the models

---

## Quick Reference Card

### Essential Commands

```python
# Installation
!git clone https://github.com/Deam0on/B_E_A_S_T.git
%cd B_E_A_S_T
!pip install -r binding_analysis/requirements.txt

# Upload data
from google.colab import files
uploaded = files.upload()

# Run analysis
!python binding_analysis/binding_analysis_tool.py

# Display plot
from IPython.display import Image
display(Image('results/file_plot.png'))

# Download results
!zip -r results.zip results/
files.download('results.zip')
```

---

[← Return to Wiki Home](Home)