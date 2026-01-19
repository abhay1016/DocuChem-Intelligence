# Quick Start Guide - OCR Pipeline with LayoutLMv3

## 🎯 5-Minute Quick Start

### Step 1: Install Dependencies
```bash
# Navigate to project directory
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline

# Install requirements
pip install -r requirements.txt
```

### Step 2: Prepare Your PDF
Place your PDF file in the `data/input/` folder.

Example: `data/input/sample.pdf`

### Step 3: Run the Pipeline

**Option A: Full Extraction with LayoutLMv3 (Recommended)**
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

**Option B: Fast Extraction (Without LayoutLMv3)**
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --skip-layoutlm
```

**Option C: GPU Processing (Faster)**
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --device cuda
```

### Step 4: Check Results
- Output file: `data/output/result.csv`
- Logs file: `data/output/run.logs`

---

## 📋 Command Reference

### Basic Command Structure
```bash
python -m src.main --input INPUT_PDF --output OUTPUT_CSV [OPTIONS]
```

### Options
| Option | Values | Description |
|--------|--------|-------------|
| `--mode` | `all`, `tables`, `text` | What to extract (default: all) |
| `--device` | `cuda`, `cpu` | Processing device (auto-detects) |
| `--skip-layoutlm` | (flag) | Disable semantic understanding for speed |

### Examples
```bash
# Extract tables with semantic understanding
python -m src.main --input data/input/invoice.pdf --output data/output/tables.csv --mode tables

# Extract text only, skip LayoutLMv3
python -m src.main --input data/input/form.pdf --output data/output/text.csv --mode text --skip-layoutlm

# Use GPU for faster processing
python -m src.main --input data/input/data.pdf --output data/output/result.csv --device cuda

# Process multiple files
for file in data/input/*.pdf; do
    python -m src.main --input "$file" --output "data/output/$(basename $file .pdf).csv"
done
```

---

## ⚙️ System Requirements

### Minimum Requirements
- Python 3.7+
- 4GB RAM
- 2GB Disk space for models

### Recommended Requirements
- Python 3.9+
- 8GB+ RAM
- GPU with CUDA support (optional but recommended)
- 5GB Disk space for models and cache

---

## 🚨 First Time Setup Checklist

- [ ] Python 3.7+ installed
- [ ] Virtual environment created (optional but recommended)
- [ ] All dependencies installed (`pip install -r requirements.txt`)
- [ ] PDF file placed in `data/input/` folder
- [ ] Output folder `data/output/` exists
- [ ] Run a test extraction to verify setup

### Test Installation
```bash
python -c "import paddleocr, transformers, torch; print('✓ Installation successful')"
```

---

## 🔍 Understanding the Output

### CSV Columns
- **text**: Extracted text content
- **confidence**: OCR confidence score (0-1)
- **line/word**: Position in document
- **page**: Page number
- **semantic_metadata**: Document understanding info (from LayoutLMv3)

### Semantic Metadata Fields
```json
{
  "document_type": "table_data|invoice|form|receipt|document",
  "document_sections": ["header", "body", "footer"],
  "key_information": {
    "total_words": 100,
    "has_numbers": true,
    "has_special_chars": true
  },
  "enhanced": true
}
```

---

## ⚡ Performance Tips

### Faster Extraction
```bash
# Skip LayoutLMv3 for faster processing
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm
```

### Better Quality
```bash
# Use LayoutLMv3 with GPU
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda
```

### Batch Processing
```bash
# Process multiple files efficiently
python -m src.main --input data/input/file1.pdf --output data/output/file1.csv
python -m src.main --input data/input/file2.pdf --output data/output/file2.csv
```

---

## 🐛 Quick Troubleshooting

### Issue: Module not found error
```bash
# Reinstall all dependencies
pip install -r requirements.txt --force-reinstall
```

### Issue: GPU memory error
```bash
# Use CPU instead
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu
```

### Issue: Slow first run
- First run downloads LayoutLMv3 model (~350MB)
- Subsequent runs are much faster
- Model is cached locally

### Issue: Permission denied
```bash
# On Windows, make sure folder has write permissions
# On Linux/Mac:
chmod +x -R data/output/
```

---

## 🎓 Example Scenarios

### Scenario 1: Extract Data from Invoice PDF
```bash
python -m src.main --input data/input/invoice.pdf --output data/output/invoice_data.csv
# Output includes: document_type="invoice", semantic analysis, extracted fields
```

### Scenario 2: Batch Extract Multiple Tables
```bash
for file in data/input/*.pdf; do
    python -m src.main --input "$file" --output "data/output/$(basename $file .pdf).csv" --mode tables
done
```

### Scenario 3: Fast Processing Without Semantic Analysis
```bash
python -m src.main --input data/input/large_doc.pdf --output data/output/fast_result.csv --skip-layoutlm
```

### Scenario 4: GPU-Accelerated Processing
```bash
python -m src.main --input data/input/document.pdf --output data/output/gpu_result.csv --device cuda
```

---

## 📞 Support

- **Documentation**: See README.md for detailed documentation
- **Logs**: Check `data/output/run.logs` for detailed execution logs
- **Common Issues**: See troubleshooting section in README.md

---

**Ready to extract? Start with:**
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```
