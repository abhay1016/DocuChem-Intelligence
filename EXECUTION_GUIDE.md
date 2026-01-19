# 🚀 Step-by-Step Execution Guide

## Complete Instructions to Run the OCR Pipeline with LayoutLMv3

This guide provides detailed step-by-step instructions to install, configure, and run the OCR pipeline.

---

## 📋 Pre-Execution Checklist

Before starting, ensure you have:
- [ ] Windows 10/11, macOS, or Linux
- [ ] Python 3.7+ installed
- [ ] Internet connection (for downloading packages)
- [ ] ~5GB free disk space
- [ ] A PDF file ready to process

---

## Step 1: Navigate to Project Directory

### Windows (Command Prompt or PowerShell)
```bash
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline
```

### macOS/Linux (Terminal)
```bash
cd ~/Downloads/ocr_pipeline/ocr_pipeline
```

**Verify you're in correct directory:**
```bash
# Windows
dir
# Output should show: README.md, src/, data/, requirements.txt

# macOS/Linux
ls
# Output should show: README.md, src/, data/, requirements.txt
```

---

## Step 2: Create Virtual Environment (Recommended)

### Windows
```bash
# Create virtual environment
python -m venv venv

# Activate it
venv\Scripts\activate

# You should see (venv) at the beginning of your prompt
```

### macOS/Linux
```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate

# You should see (venv) at the beginning of your prompt
```

**Verify activation:**
```bash
python --version
# Should show Python 3.7 or higher
```

---

## Step 3: Upgrade pip

```bash
python -m pip install --upgrade pip
```

**Wait for completion** - This may take a minute.

---

## Step 4: Install All Dependencies

### Standard Installation (CPU Only)
```bash
pip install -r requirements.txt
```

**Time estimate**: 5-10 minutes (depends on internet speed)

**Expected output includes downloading**:
- paddleocr
- paddlepaddle
- transformers
- torch
- opencv-python
- And other dependencies

### GPU Installation (NVIDIA Only)

If you have an NVIDIA GPU and want to use it:

**First, check your CUDA version:**
```bash
nvidia-smi
# Look for "CUDA Version: XX.X"
```

**For CUDA 11.8:**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
```

**For CUDA 12.1:**
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

---

## Step 5: Verify Installation

### Quick Verification
```bash
python -c "import paddleocr, transformers, torch; print('✓ All packages installed')"
```

**Expected output**: `✓ All packages installed`

### Detailed Verification
```bash
python << 'EOF'
print("=== Installation Verification ===\n")

# Check Python
import sys
print(f"✓ Python: {sys.version}")

# Check PaddleOCR
try:
    import paddleocr
    print("✓ PaddleOCR: Installed")
except:
    print("✗ PaddleOCR: Missing")

# Check Transformers
try:
    import transformers
    print(f"✓ Transformers: {transformers.__version__}")
except:
    print("✗ Transformers: Missing")

# Check PyTorch
try:
    import torch
    cuda_available = torch.cuda.is_available()
    print(f"✓ PyTorch: {torch.__version__}")
    print(f"  CUDA Available: {cuda_available}")
    if cuda_available:
        print(f"  GPU: {torch.cuda.get_device_name(0)}")
except:
    print("✗ PyTorch: Missing")

# Check other packages
try:
    import cv2, pandas, numpy, PIL
    print("✓ OpenCV, Pandas, NumPy, Pillow: Installed")
except:
    print("✗ Some optional packages missing")

print("\n✅ Installation verification complete!")
EOF
```

---

## Step 6: Prepare Your PDF File

### Option A: Use Existing PDF
If you already have a PDF file, copy it to `data/input/`:

```bash
# Windows
copy "C:\Path\To\Your\Document.pdf" data\input\

# macOS/Linux
cp /path/to/your/document.pdf data/input/
```

### Option B: Create Test Directory
```bash
# Windows
mkdir data\input
mkdir data\output

# macOS/Linux
mkdir -p data/input
mkdir -p data/output
```

**Verify directories exist:**
```bash
# Windows
dir data\

# macOS/Linux
ls -la data/
```

---

## Step 7: Run Your First Extraction

### Test Run (Skip LayoutLMv3 for Speed)
This is the fastest option to verify everything works:

```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --skip-layoutlm
```

**Expected output:**
```
============================================================
OCR Pipeline with LayoutLMv3 Semantic Understanding started
============================================================
Input: data/input/sample.pdf
Output: data/output/result.csv
Mode: all
Use LayoutLMv3: False
Processing Page 1
✓ Total records extracted: X
============================================================
Pipeline completed successfully
============================================================
```

**Time**: 5-10 seconds

---

## Step 8: Full Extraction with LayoutLMv3

### Run with Semantic Understanding
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

**Expected output:**
```
============================================================
OCR Pipeline with LayoutLMv3 Semantic Understanding started
============================================================
Input: data/input/sample.pdf
Output: data/output/result.csv
Mode: all
Use LayoutLMv3: True
Initializing LayoutLMv3 processor...
✓ LayoutLMv3 processor initialized successfully

--- Processing Page 1 ---
Enhancing records with LayoutLMv3...
✓ Semantic enhancement completed
Document type detected: [type]

============================================================
✓ Total records extracted: X
============================================================
✓ Results exported to: data/output/result.csv
============================================================
Pipeline completed successfully
============================================================
```

**Time**: 30-60 seconds (first run includes model download)

---

## Step 9: Check Results

### View Output CSV File
```bash
# Windows
type data\output\result.csv

# macOS/Linux
cat data/output/result.csv

# Or open in Excel/Spreadsheet application
# Windows:
start data\output\result.csv
# macOS:
open data/output/result.csv
```

### View Execution Logs
```bash
# Windows
type data\output\run.logs

# macOS/Linux
cat data/output/run.logs

# Or open in text editor
# Windows:
notepad data\output\run.logs
# macOS:
open -a TextEdit data/output/run.logs
```

---

## Step 10: Run with GPU (If Available)

### Check for GPU
```bash
python -c "import torch; print(f'GPU Available: {torch.cuda.is_available()}')"
```

### If GPU is Available
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result_gpu.csv --device cuda
```

**Expected output**: Same as Step 8, but:
```
[LayoutLMv3] Using device: cuda
```

**Time**: 20-30 seconds (faster than CPU)

---

## 📊 Common Execution Scenarios

### Scenario 1: Quick Text Extraction
```bash
python -m src.main \
    --input data/input/document.pdf \
    --output data/output/text_only.csv \
    --mode text \
    --skip-layoutlm
```

**Time**: 5-10 seconds

### Scenario 2: Full Analysis with Semantic Understanding
```bash
python -m src.main \
    --input data/input/document.pdf \
    --output data/output/full_analysis.csv \
    --mode all
```

**Time**: 30-60 seconds (first run), 20-30 seconds (subsequent)

### Scenario 3: Table Extraction Only
```bash
python -m src.main \
    --input data/input/data.pdf \
    --output data/output/tables.csv \
    --mode tables
```

**Time**: 5-10 seconds

### Scenario 4: GPU Accelerated (All Features)
```bash
python -m src.main \
    --input data/input/document.pdf \
    --output data/output/gpu_result.csv \
    --device cuda
```

**Time**: 20-30 seconds

### Scenario 5: Batch Process Multiple Files
```bash
# Windows PowerShell
Get-ChildItem data/input/*.pdf | ForEach-Object {
    python -m src.main `
        --input $_.FullName `
        --output "data/output/$($_.BaseName).csv"
}

# Windows Command Prompt
for %%F in (data\input\*.pdf) do (
    python -m src.main --input "%%F" --output "data\output\%%~nF.csv"
)

# macOS/Linux
for file in data/input/*.pdf; do
    python -m src.main --input "$file" --output "data/output/$(basename $file .pdf).csv"
done
```

---

## 🔧 Execution Commands Reference

### By Extraction Mode
```bash
# Extract everything (default)
python -m src.main --input data/input/file.pdf --output data/output/result.csv

# Tables only
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode tables

# Text only
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode text
```

### By Processing Type
```bash
# Fast (no semantic analysis)
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm

# Standard (with semantic analysis)
python -m src.main --input data/input/file.pdf --output data/output/result.csv

# GPU accelerated
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda

# CPU only (if GPU causing issues)
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu
```

---

## 📈 Expected Performance

### Time Per Page
| Configuration | Speed | Memory |
|---|---|---|
| Text + Skip LayoutLMv3 | 5-10s | 1-2GB |
| Text + LayoutLMv3 (CPU) | 40-60s | 3-4GB |
| Text + LayoutLMv3 (GPU) | 20-30s | 4-6GB |

### First Run
- **First execution**: Includes model download (~350MB) + initialization
- **Typical time**: 2-5 minutes for first run
- **Subsequent runs**: 20-60 seconds (model cached)

### Model Size
- PaddleOCR model: ~350MB
- LayoutLMv3 model: ~350MB
- Total download: ~700MB
- Disk space needed: ~1-2GB

---

## 🆘 Execution Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'src'"
**Solution**: Ensure you're in correct directory
```bash
# Check you're in the right place
dir src\main.py  # Windows
ls src/main.py   # macOS/Linux

# If not found, navigate to correct directory
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline
```

### Issue: "No such file or directory: 'data/input/file.pdf'"
**Solution**: Verify PDF exists in correct location
```bash
# List files in data/input/
dir data\input\       # Windows
ls -la data/input/    # macOS/Linux

# Make sure PDF is there, then try again
```

### Issue: "CUDA out of memory"
**Solution**: Use CPU instead
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu
```

### Issue: "ModuleNotFoundError: No module named 'transformers'"
**Solution**: Reinstall dependencies
```bash
pip install -r requirements.txt --force-reinstall
```

### Issue: Program hangs on first run
**Solution**: Normal behavior - model is downloading
- Wait 2-5 minutes for first run
- Subsequent runs will be much faster

---

## ✅ Execution Checklist

- [ ] Current directory is `ocr_pipeline/`
- [ ] Virtual environment activated (if using)
- [ ] Dependencies installed (pip install -r requirements.txt)
- [ ] Installation verified
- [ ] PDF file in `data/input/` folder
- [ ] `data/output/` folder exists
- [ ] First extraction runs successfully
- [ ] Output CSV file generated
- [ ] Results look correct

---

## 🎯 Next Steps After Execution

### View and Analyze Results
1. Open `data/output/result.csv` in Excel or text editor
2. Check `data/output/run.logs` for execution details
3. Verify extracted data looks correct

### Adjust Settings (If Needed)
1. Try different extraction modes: `--mode tables`, `--mode text`
2. Use GPU if available: `--device cuda`
3. Skip LayoutLMv3 for faster extraction: `--skip-layoutlm`

### Process More Files
1. Add more PDFs to `data/input/`
2. Run extraction for each file
3. Combine or analyze results

### Integrate with Your Application
1. Read the generated CSV file
2. Process data as needed
3. Use the pipeline in your workflow

---

## 📊 Understanding Output

### Output CSV Columns
```
text              - Extracted text
confidence        - OCR confidence (0-1)
line              - Line number in page
word              - Word position in line
page              - Page number
semantic_metadata.document_type  - Document type detected
semantic_metadata.enhanced       - True if LayoutLMv3 was used
```

### Example Output
```csv
text,confidence,line,word,page,semantic_metadata.document_type,semantic_metadata.enhanced
"Invoice",0.95,0,0,1,"invoice",True
"Number",0.93,0,1,1,"invoice",True
"INV-2024-001",0.92,0,2,1,"invoice",True
```

---

## 🚀 Ready to Execute!

You now have all the information needed to run the OCR pipeline with LayoutLMv3.

### Quick Start Command
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

### For More Information
- [QUICKSTART.md](QUICKSTART.md) - Quick reference
- [README.md](README.md) - Complete documentation
- [EXAMPLES.md](EXAMPLES.md) - Real-world examples
- [INSTALLATION.md](INSTALLATION.md) - Installation help

---

## 📞 Getting Help

### Check Logs
```bash
# View execution logs
cat data/output/run.logs  # macOS/Linux
type data\output\run.logs  # Windows
```

### Verify Installation
```bash
python -c "import paddleocr, transformers, torch; print('✓ OK')"
```

### Review Documentation
- [INSTALLATION.md](INSTALLATION.md) - Installation troubleshooting
- [README.md](README.md) - Feature documentation
- [EXAMPLES.md](EXAMPLES.md) - Usage examples

---

## 🎉 Success!

Once you see:
```
============================================================
✓ Total records extracted: X
============================================================
✓ Results exported to: data/output/result.csv
============================================================
Pipeline completed successfully
============================================================
```

**Congratulations!** Your OCR pipeline with LayoutLMv3 is working correctly.

Check `data/output/result.csv` for your extracted data with semantic metadata.

---

**Last Updated**: January 2026  
**Status**: Ready for Production  
**Questions?** See [INSTALLATION.md](INSTALLATION.md) troubleshooting or [README.md](README.md)
