# Installation & Setup Guide

## Complete Step-by-Step Installation Instructions

### Prerequisites
- Windows 10/11, macOS, or Linux
- Python 3.7 or higher
- Internet connection for downloading packages
- ~5GB free disk space

---

## Step 1: Install Python

### Windows
1. Download Python from [python.org](https://www.python.org/downloads/)
2. Run the installer
3. **IMPORTANT**: Check "Add Python to PATH"
4. Click "Install Now"
5. Verify installation:
   ```bash
   python --version
   ```

### macOS
```bash
# Using Homebrew
brew install python3

# Verify
python3 --version
```

### Linux
```bash
# Ubuntu/Debian
sudo apt-get install python3 python3-pip python3-venv

# Verify
python3 --version
```

---

## Step 2: Navigate to Project Directory

### Windows (Command Prompt or PowerShell)
```bash
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline
```

### macOS/Linux (Terminal)
```bash
cd ~/Downloads/ocr_pipeline/ocr_pipeline
```

---

## Step 3: Create Virtual Environment (Recommended)

### Windows
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Your prompt should change to show (venv)
```

### macOS/Linux
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Your prompt should change to show (venv)
```

---

## Step 4: Upgrade pip

```bash
# Upgrade pip to latest version
python -m pip install --upgrade pip
```

---

## Step 5: Install All Dependencies

### Standard Installation (CPU)
```bash
pip install -r requirements.txt
```

### GPU Support (NVIDIA CUDA)

#### For CUDA 11.8:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
```

#### For CUDA 12.1:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

#### For CPU Only:
```bash
pip install torch torchvision torchaudio
pip install -r requirements.txt
```

### Install Packages Individually (If needed)
```bash
# Core OCR
pip install paddleocr==2.7.0.3
pip install paddlepaddle>=2.5.0

# PDF Processing
pip install pdf2image==1.17.0

# Image Processing
pip install opencv-python==4.6.0.66
pip install pillow==10.3.0

# Data Processing
pip install beautifulsoup4==4.12.3
pip install pandas==2.2.2
pip install numpy==1.26.4
pip install lxml==5.2.1

# LayoutLMv3 & Deep Learning
pip install transformers>=4.30.0
pip install torch>=2.0.0
pip install torchvision>=0.15.0
```

---

## Step 6: Verify Installation

### Check All Packages
```bash
python -c "import paddleocr, transformers, torch, opencv, PIL, pandas, numpy; print('✓ All packages installed successfully')"
```

### Check Python Version
```bash
python --version
```

### Check pip Packages
```bash
pip list | grep -E "paddle|torch|transformers|opencv"
```

### Full Diagnostic Check
```bash
python -c "
import sys
print(f'Python Version: {sys.version}')
print(f'Python Executable: {sys.executable}')

try:
    import paddleocr
    print('✓ paddleocr installed')
except: print('✗ paddleocr missing')

try:
    import transformers
    print('✓ transformers installed')
except: print('✗ transformers missing')

try:
    import torch
    print(f'✓ torch installed (CUDA available: {torch.cuda.is_available()})')
except: print('✗ torch missing')

try:
    import cv2
    print('✓ opencv-python installed')
except: print('✗ opencv-python missing')

try:
    import pandas as pd
    print('✓ pandas installed')
except: print('✗ pandas missing')
"
```

---

## Step 7: Create Required Directories

```bash
# Create data input and output directories
mkdir data\input
mkdir data\output
```

Or create them manually:
- Right-click in Windows Explorer
- Select "New" → "Folder"
- Name: `input` and `output`
- Place inside `data` folder

---

## Step 8: Test Installation

### Run Test Extraction
```bash
# Create a simple test PDF (or use existing one)
python -m src.main --input data/input/sample.pdf --output data/output/test_result.csv --skip-layoutlm
```

### Expected Output
```
============================================================
OCR Pipeline with LayoutLMv3 Semantic Understanding started
============================================================
Input: data/input/sample.pdf
Output: data/output/test_result.csv
Mode: all
Use LayoutLMv3: False

--- Processing Page 1 ---
✓ Found ... records

============================================================
✓ Total records extracted: X
============================================================
✓ Results exported to: data/output/test_result.csv
============================================================
Pipeline completed successfully
============================================================
```

---

## Step 9: Setup Complete!

You can now use the OCR pipeline. See [QUICKSTART.md](QUICKSTART.md) for usage examples.

---

## 🔧 Troubleshooting Installation Issues

### Issue 1: "pip: command not found"

**Solution:**
```bash
# Windows - Use python -m pip instead
python -m pip install -r requirements.txt

# macOS/Linux - Use pip3
pip3 install -r requirements.txt
```

### Issue 2: "python: command not found" on macOS/Linux

**Solution:**
```bash
# Use python3 instead
python3 --version
python3 -m venv venv
source venv/bin/activate
```

### Issue 3: "No module named paddleocr"

**Solution:**
```bash
# Verify pip is using correct Python
python -m pip install paddleocr

# Or reinstall
pip uninstall paddleocr -y
pip install paddleocr==2.7.0.3
```

### Issue 4: "torch installation fails"

**Solution:**
```bash
# For CPU only
pip install torch torchvision torchaudio

# For NVIDIA GPU (CUDA 11.8)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118

# For Apple Silicon Mac (arm64)
pip install --pre torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/nightly/cpu
```

### Issue 5: "Permission denied" error

**Windows Solution:**
- Run Command Prompt as Administrator
- Retry the pip install command

**macOS/Linux Solution:**
```bash
# Option 1: Use virtual environment (recommended)
source venv/bin/activate

# Option 2: Use --user flag
pip install --user -r requirements.txt

# Option 3: Use sudo (not recommended)
sudo pip install -r requirements.txt
```

### Issue 6: "CUDA runtime error" with GPU

**Solution:**
```bash
# Use CPU instead
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu

# Or reinstall PyTorch for your CUDA version
# Check NVIDIA CUDA version first: nvidia-smi
# Then install matching PyTorch from https://pytorch.org
```

### Issue 7: "ModuleNotFoundError: No module named 'src'"

**Solution:**
```bash
# Make sure you're in the correct directory
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline

# Verify __init__.py exists
dir src\__init__.py

# Run from correct directory
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

### Issue 8: "Transformers model download fails"

**Solution:**
```bash
# Set Hugging Face cache directory
# Windows
set HF_HOME=C:\Users\YOUR_USERNAME\.cache\huggingface
# macOS/Linux
export HF_HOME=~/.cache/huggingface

# Then retry
python -m src.main --input data/input/file.pdf --output data/output/result.csv
```

---

## 📊 System Information Check

To help with troubleshooting, run this command and save the output:

```bash
python -c "
import sys
import platform
import subprocess

print('=== System Information ===')
print(f'OS: {platform.system()} {platform.release()}')
print(f'Python: {sys.version}')
print(f'Architecture: {platform.machine()}')

try:
    import torch
    print(f'PyTorch: {torch.__version__}')
    print(f'CUDA Available: {torch.cuda.is_available()}')
    if torch.cuda.is_available():
        print(f'CUDA Version: {torch.version.cuda}')
        print(f'GPU: {torch.cuda.get_device_name(0)}')
except:
    print('PyTorch: Not installed')

try:
    import paddleocr
    print(f'PaddleOCR: Installed')
except:
    print('PaddleOCR: Not installed')

try:
    import transformers
    print(f'Transformers: {transformers.__version__}')
except:
    print('Transformers: Not installed')
"
```

---

## 🆘 Getting Help

If you encounter issues:

1. **Check Logs**: Look in `data/output/run.logs` for error details
2. **Re-run Installation**: 
   ```bash
   pip install -r requirements.txt --force-reinstall
   ```
3. **Check System Requirements**: Ensure you have enough disk space and RAM
4. **Try Without LayoutLMv3**: 
   ```bash
   python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm
   ```

---

## ✅ Installation Checklist

- [ ] Python 3.7+ installed
- [ ] Virtual environment created (recommended)
- [ ] All dependencies installed successfully
- [ ] All diagnostic checks pass
- [ ] data/input and data/output folders created
- [ ] Test extraction runs successfully
- [ ] Output CSV file generated

---

**Next Steps:**
- See [QUICKSTART.md](QUICKSTART.md) for usage examples
- See [README.md](README.md) for detailed documentation
- Prepare your PDF files in `data/input/` folder
- Run extraction command: `python -m src.main --input data/input/sample.pdf --output data/output/result.csv`

---

**Need Help?** Check the README.md troubleshooting section for more solutions.
