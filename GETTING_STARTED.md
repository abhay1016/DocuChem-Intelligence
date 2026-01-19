# 📋 Complete OCR Pipeline with LayoutLMv3 - Getting Started Guide

## 🎯 Overview

Your OCR pipeline has been successfully enhanced with **LayoutLMv3** for semantic document understanding. This guide provides everything you need to get started in just a few simple steps.

---

## ✅ What Has Been Updated

### New Features Added
1. **LayoutLMv3 Integration** (`src/layoutlm_processor.py`)
   - Document understanding and semantic analysis
   - Document type classification (invoice, form, receipt, etc.)
   - Section identification (header, body, footer)
   - Document QA capabilities
   - Semantic metadata enrichment

2. **Updated Core Module** (`src/main.py`)
   - LayoutLMv3 processor initialization
   - Automatic semantic enhancement of extracted data
   - Command-line options for GPU/CPU selection
   - Document understanding integration

3. **Updated Dependencies** (`requirements.txt`)
   - transformers >=4.30.0
   - torch >=2.0.0
   - torchvision >=0.15.0

4. **Comprehensive Documentation**
   - README.md - Complete documentation
   - QUICKSTART.md - 5-minute quick start
   - INSTALLATION.md - Detailed setup guide
   - EXAMPLES.md - Real-world usage examples
   - THIS FILE - Getting started guide

---

## 🚀 Quick Start (3 Steps)

### Step 1: Install Dependencies
```bash
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline
pip install -r requirements.txt
```

**Estimated Time**: 5-10 minutes (depending on internet speed)

### Step 2: Prepare Your PDF
Place your PDF file in the `data/input/` folder:
- Example: `data/input/sample.pdf`

### Step 3: Run the Pipeline
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

**Done!** Check `data/output/result.csv` for results.

---

## 📚 Documentation Structure

### For Quick Start
👉 Read: [QUICKSTART.md](QUICKSTART.md)
- 5-minute setup
- Command reference
- Common usage patterns

### For Installation & Setup
👉 Read: [INSTALLATION.md](INSTALLATION.md)
- Detailed step-by-step installation
- Troubleshooting guide
- System requirements

### For Real-World Examples
👉 Read: [EXAMPLES.md](EXAMPLES.md)
- 10 practical use cases
- Batch processing scripts
- Performance optimization

### For Complete Reference
👉 Read: [README.md](README.md)
- Full feature documentation
- All command-line options
- LayoutLMv3 details
- Architecture explanation

---

## 🎓 Learning Path

### Beginner (Just Getting Started)
1. ✅ This file (overview)
2. ✅ [INSTALLATION.md](INSTALLATION.md) - Follow "Quick Installation"
3. ✅ [QUICKSTART.md](QUICKSTART.md) - Run your first extraction
4. ✅ Try Example 1 from [EXAMPLES.md](EXAMPLES.md)

**Time**: ~30 minutes

### Intermediate (Want More Control)
1. ✅ Read [QUICKSTART.md](QUICKSTART.md) completely
2. ✅ Read [EXAMPLES.md](EXAMPLES.md) - Learn different modes
3. ✅ Try Examples 2-5 from [EXAMPLES.md](EXAMPLES.md)
4. ✅ Read relevant sections of [README.md](README.md)

**Time**: ~1-2 hours

### Advanced (Custom Workflows)
1. ✅ Read [README.md](README.md) - Full documentation
2. ✅ Study [EXAMPLES.md](EXAMPLES.md) - Advanced examples
3. ✅ Explore `src/layoutlm_processor.py` - Implementation details
4. ✅ Modify code for custom requirements

**Time**: 2+ hours

---

## 💻 System Requirements

### Minimum
- Windows 10/11, macOS, or Linux
- Python 3.7+
- 4GB RAM
- 5GB disk space

### Recommended
- Python 3.9+
- 8GB+ RAM
- NVIDIA GPU with CUDA support (optional)
- 10GB disk space

### Check Your System
```bash
# Check Python version
python --version

# Check disk space (Windows)
dir C:\ | find "free"

# Check RAM (Windows - in GB)
wmic OS get TotalVisibleMemorySize /value

# Check for NVIDIA GPU
nvidia-smi
```

---

## 📖 Command Quick Reference

### Most Common Commands

#### 1. Full Extraction with Semantic Understanding (Default)
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv
```

#### 2. Fast Extraction (No Semantic Analysis)
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm
```

#### 3. GPU Processing (Faster)
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda
```

#### 4. Table Extraction Only
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode tables
```

#### 5. Text Extraction Only
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode text
```

---

## 🔧 Troubleshooting Quick Answers

### Q: Installation fails with "pip not found"
**A:** Use `python -m pip` instead of `pip`
```bash
python -m pip install -r requirements.txt
```

### Q: "No module named paddleocr"
**A:** Reinstall dependencies
```bash
pip install -r requirements.txt --force-reinstall
```

### Q: GPU memory error
**A:** Use CPU instead
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu
```

### Q: First run is very slow
**A:** This is normal! Model is downloading and initializing. Subsequent runs are much faster.

### Q: Where are the results?
**A:** Check `data/output/result.csv` and `data/output/run.logs`

---

## 🎯 Use Case Selector

### I need to extract text from PDFs
👉 Command: `python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode text`
👉 Time: 5-10 seconds
👉 Read: [QUICKSTART.md](QUICKSTART.md) Example 1

### I need to extract tables from PDFs
👉 Command: `python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode tables`
👉 Time: 5-10 seconds
👉 Read: [EXAMPLES.md](EXAMPLES.md) Example 2

### I need semantic understanding (what text means)
👉 Command: `python -m src.main --input data/input/file.pdf --output data/output/result.csv`
👉 Time: 30-60 seconds
👉 Read: [README.md](README.md) LayoutLMv3 Section

### I need to process many PDFs quickly
👉 Command: `python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm`
👉 Time: 5-10 seconds each
👉 Read: [EXAMPLES.md](EXAMPLES.md) Examples 2, 6

### I need fast processing with GPU
👉 Command: `python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda`
👉 Time: 20-30 seconds
👉 Read: [EXAMPLES.md](EXAMPLES.md) Example 4

### I need a custom workflow
👉 Read: [EXAMPLES.md](EXAMPLES.md) Examples 6-10
👉 Modify: `src/main.py` and `src/layoutlm_processor.py`

---

## 🔄 Complete Workflow

```
1. INSTALL
   └─→ pip install -r requirements.txt (10 minutes)

2. PREPARE
   └─→ Place PDF in data/input/ folder

3. EXTRACT
   └─→ python -m src.main --input ... --output ...

4. ANALYZE
   └─→ View data/output/result.csv
   └─→ Check data/output/run.logs for details

5. INTEGRATE
   └─→ Use extracted data in your application
```

---

## 📊 Output Examples

### What You Get Back

#### CSV Format
```csv
text,confidence,page,semantic_metadata.document_type
"Invoice",0.95,1,"invoice"
"Date",0.93,1,"invoice"
"2024-01-15",0.92,1,"invoice"
"Amount",0.94,1,"invoice"
"$1,500",0.91,1,"invoice"
```

#### JSON-like Semantic Metadata
```json
{
  "document_type": "invoice",
  "document_sections": ["header", "body", "footer"],
  "key_information": {
    "total_words": 150,
    "has_numbers": true,
    "has_special_chars": true
  },
  "enhanced": true
}
```

---

## ⚡ Performance Expectations

### Processing Times (per page)

| Task | Speed | Use When |
|------|-------|----------|
| Text Only + Skip LayoutLMv3 | ⚡⚡⚡ 5-10s | Quick extraction |
| Text + LayoutLMv3 on CPU | ⚡⚡ 40-60s | Standard use |
| Text + LayoutLMv3 on GPU | ⚡ 20-30s | Batch processing |

### First Run vs Subsequent Runs
- **First Run**: 1-2 minutes (model download + init)
- **Subsequent Runs**: 20-60 seconds (model cached)

---

## 🚀 Next Steps

### Ready to Start?
1. Follow [INSTALLATION.md](INSTALLATION.md) - Install dependencies
2. Follow [QUICKSTART.md](QUICKSTART.md) - Run your first extraction
3. Check results in `data/output/`

### Want Examples?
1. Read [EXAMPLES.md](EXAMPLES.md)
2. Try the examples that match your use case
3. Modify commands for your PDFs

### Need Details?
1. Read [README.md](README.md) for complete documentation
2. Check [INSTALLATION.md](INSTALLATION.md) troubleshooting
3. Review [EXAMPLES.md](EXAMPLES.md) for advanced usage

---

## 📋 Files in This Project

### Main Code
- `src/main.py` - Entry point with LayoutLMv3 integration
- `src/layoutlm_processor.py` - LayoutLMv3 semantic understanding (NEW)
- `src/ocr_engine.py` - PaddleOCR wrapper
- `src/pdf_loader.py` - PDF loading
- `src/preprocess.py` - Image preprocessing
- `src/table_html_parser.py` - Table extraction
- `src/exporter.py` - CSV export
- `src/logger.py` - Logging setup

### Documentation
- `README.md` - Complete reference documentation
- `QUICKSTART.md` - 5-minute quick start
- `INSTALLATION.md` - Detailed installation guide
- `EXAMPLES.md` - Real-world usage examples
- `GETTING_STARTED.md` - This file

### Configuration
- `requirements.txt` - Python dependencies (updated)
- `Dockerfile` - Docker configuration

### Data
- `data/input/` - Place your PDFs here
- `data/output/` - Output files go here

---

## 💡 Pro Tips

### Tip 1: Create a Virtual Environment
```bash
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
```

### Tip 2: Check Installation
```bash
python -c "import paddleocr, transformers, torch; print('✓ Ready')"
```

### Tip 3: Use GPU if Available
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda
```

### Tip 4: Process Multiple Files
```bash
for file in data/input/*.pdf; do
    python -m src.main --input "$file" --output "data/output/$(basename $file .pdf).csv"
done
```

### Tip 5: Skip LayoutLMv3 for Speed
```bash
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm
```

---

## 🎓 Learning Resources

### Official Documentation
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- LayoutLMv3: https://arxiv.org/abs/2104.08387
- Transformers: https://huggingface.co/transformers
- PyTorch: https://pytorch.org

### Related Topics
- Document AI
- Optical Character Recognition (OCR)
- Natural Language Processing (NLP)
- Computer Vision
- Deep Learning

---

## ✨ What's New in This Version

### Version 2.0 - LayoutLMv3 Integration
✅ Added LayoutLMv3 for document understanding
✅ Document type classification
✅ Semantic metadata enrichment
✅ GPU/CPU selection
✅ Updated documentation
✅ Comprehensive examples
✅ Installation guide
✅ Troubleshooting guide

### Backward Compatible
✅ All existing features preserved
✅ Can skip LayoutLMv3 for original behavior
✅ Same input/output format (with optional semantic fields)

---

## 🤝 Support & Help

### Documentation
- [README.md](README.md) - Full documentation
- [INSTALLATION.md](INSTALLATION.md) - Setup help
- [EXAMPLES.md](EXAMPLES.md) - Usage examples

### Logs
- Check `data/output/run.logs` for detailed execution logs
- Errors are logged with timestamps and descriptions

### Common Issues
- Refer to troubleshooting sections in respective documents
- Check system requirements
- Verify installation with diagnostic command

---

## 📞 Getting Help

### If Installation Fails
1. Read [INSTALLATION.md](INSTALLATION.md) troubleshooting
2. Run diagnostic check
3. Ensure Python 3.7+ is installed
4. Check internet connection

### If Extraction Fails
1. Check `data/output/run.logs`
2. Verify PDF file format
3. Try with `--skip-layoutlm` flag
4. Check available disk space

### If Performance is Slow
1. Use `--device cuda` if GPU available
2. Use `--skip-layoutlm` for faster extraction
3. Close other applications to free RAM

---

## 🎯 Success Checklist

- [ ] Python 3.7+ installed
- [ ] Dependencies installed: `pip install -r requirements.txt`
- [ ] Diagnostic check passes: `python -c "import paddleocr, transformers, torch; print('✓ OK')"`
- [ ] `data/input/` folder exists with a test PDF
- [ ] `data/output/` folder exists
- [ ] First extraction runs successfully
- [ ] Output CSV file generated in `data/output/`
- [ ] Results look correct

---

## 🎓 Next Steps

### For Beginners
1. ✅ Install dependencies
2. ✅ Run first extraction with default settings
3. ✅ Check output CSV file
4. ✅ Read [QUICKSTART.md](QUICKSTART.md)

### For Intermediate Users
1. ✅ Try different extraction modes (tables, text, all)
2. ✅ Experiment with --skip-layoutlm flag
3. ✅ Try GPU processing if available
4. ✅ Read [EXAMPLES.md](EXAMPLES.md)

### For Advanced Users
1. ✅ Modify `src/main.py` for custom workflows
2. ✅ Implement batch processing
3. ✅ Integrate with your application
4. ✅ Study `src/layoutlm_processor.py` implementation

---

## 📌 Quick Links

- **Installation**: [INSTALLATION.md](INSTALLATION.md)
- **Quick Start**: [QUICKSTART.md](QUICKSTART.md)
- **Examples**: [EXAMPLES.md](EXAMPLES.md)
- **Full Docs**: [README.md](README.md)
- **This Guide**: [GETTING_STARTED.md](GETTING_STARTED.md)

---

## 🎉 Ready to Go!

You now have:
- ✅ OCR text extraction with PaddleOCR
- ✅ Table detection and parsing
- ✅ LayoutLMv3 semantic understanding
- ✅ GPU/CPU support
- ✅ Multiple extraction modes
- ✅ Comprehensive documentation

**Start extracting data from PDFs now:**

```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

---

**Questions?** See the troubleshooting sections in [INSTALLATION.md](INSTALLATION.md) and [README.md](README.md).

**Ready to dive deeper?** Check out [EXAMPLES.md](EXAMPLES.md) for real-world scenarios.

---

**Last Updated**: January 2026
**Version**: 2.0 with LayoutLMv3
