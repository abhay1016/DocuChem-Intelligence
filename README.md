# OCR Pipeline with LayoutLMv3 Semantic Understanding

A comprehensive Optical Character Recognition (OCR) pipeline for extracting structured data from PDF documents with **LayoutLMv3** for semantic document understanding and meaning extraction.

## 🎯 Features

### Core OCR Capabilities
- **PDF Processing**: Convert PDF pages to images with configurable DPI
- **Image Preprocessing**: Grayscale conversion, blur, thresholding, and automatic rotation correction
- **Text Extraction**: Extract all text with OCR confidence scores
- **Table Detection**: Automatic detection and parsing of table structures
- **Dynamic Column Identification**: Automatically identifies column types

### LayoutLMv3 Semantic Enhancement
- **Document Understanding**: Understand document structure, layout, and semantic meaning
- **Document Classification**: Automatically classify document types (invoice, form, table data, etc.)
- **Document QA**: Answer specific questions about document content
- **Section Identification**: Identify logical sections and regions in documents
- **Semantic Metadata**: Add semantic understanding to extracted data
- **Region Detection**: Separate header, body, and footer regions automatically

## 📁 Project Structure

```
ocr_pipeline/
├── requirements.txt              # Python dependencies
├── Dockerfile                    # Docker configuration
├── README.md                     # This file
├── src/
│   ├── main.py                   # CLI entry point with LayoutLMv3 integration
│   ├── pdf_loader.py             # PDF loading and conversion
│   ├── preprocess.py             # Image preprocessing and rotation correction
│   ├── ocr_engine.py             # PaddleOCR initialization and execution
│   ├── layoutlm_processor.py      # LayoutLMv3 document understanding (NEW)
│   ├── table_html_parser.py       # HTML table parsing and dynamic structure extraction
│   ├── normalizer.py             # Data normalization and filtering
│   ├── exporter.py               # CSV export functionality
│   └── logger.py                 # Logging setup and configuration
└── data/
    ├── input/                    # Input PDF files
    └── output/                   # Output CSV files and logs
```

## ⚙️ Installation & Setup

### Step 1: Clone/Navigate to Project Directory
```bash
cd c:\Users\abhay\Downloads\ocr_pipeline\ocr_pipeline
```

### Step 2: Create Python Virtual Environment (Recommended)
```bash
# On Windows
python -m venv venv

# Activate virtual environment
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
# Upgrade pip first
python -m pip install --upgrade pip

# Install all required packages
pip install -r requirements.txt
```

**Note on Dependencies:**
- `paddleocr`: OCR engine for text extraction
- `paddlepaddle`: Deep learning framework for PaddleOCR
- `transformers`: Hugging Face transformers for LayoutLMv3
- `torch`: PyTorch deep learning framework
- `pdf2image`: PDF to image conversion
- `opencv-python`: Image processing
- `pillow`: Image manipulation
- `beautifulsoup4`: HTML/XML parsing
- `pandas`: Data manipulation
- `numpy`: Numerical computing
- `lxml`: XML/HTML processing

### Step 4: Verify Installation
```bash
# Check if all packages are installed correctly
python -c "import paddleocr, transformers, torch; print('✓ All packages installed successfully')"
```

## 🚀 Usage Guide

### Basic Usage - Extract All Data with LayoutLMv3
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv
```

### Extract Tables Only with LayoutLMv3 Enhancement
```bash
python -m src.main --input data/input/sample.pdf --output data/output/tables.csv --mode tables
```

### Extract Text Only with LayoutLMv3 Enhancement
```bash
python -m src.main --input data/input/sample.pdf --output data/output/text.csv --mode text
```

### Skip LayoutLMv3 for Faster Processing (Standard OCR Only)
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --skip-layoutlm
```

### Specify Device for LayoutLMv3 (GPU or CPU)
```bash
# Use CUDA (GPU) - Faster processing
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --device cuda

# Use CPU - Compatible with all systems
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --device cpu
```

## 📊 Command Line Options

### Required Arguments
- `--input`: Path to input PDF file
- `--output`: Path to output CSV file

### Optional Arguments
- `--mode`: Extraction mode
  - `all` (default): Extract both tables and text
  - `tables`: Extract tables only
  - `text`: Extract text only

- `--use-layoutlm`: Enable LayoutLMv3 (default: True)
  - Automatically enables semantic understanding
  - Adds document type classification
  - Identifies document sections

- `--skip-layoutlm`: Disable LayoutLMv3 processing
  - Faster execution
  - Standard OCR-only extraction
  - No semantic metadata added

- `--device`: Specify computation device
  - `cuda`: Use GPU (recommended for faster processing)
  - `cpu`: Use CPU (default, works on all systems)
  - None (default): Auto-detect available device

## 🔄 Extraction Workflow

```
Input PDF
    ↓
Load PDF & Convert to Images
    ↓
Image Preprocessing (rotation correction, enhance contrast)
    ↓
PaddleOCR Text Extraction
    ↓
├─→ Table Detection & Parsing
│   └─→ Extract structured table data
│       └─→ LayoutLMv3: Understand semantic meaning
│
├─→ Text Block Extraction
│   └─→ Identify structured data patterns
│       └─→ LayoutLMv3: Document classification & understanding
│
└─→ Data Normalization & Filtering
    ├─→ Clean extracted data
    ├─→ Handle edge cases
    └─→ LayoutLMv3: Add semantic metadata
         ↓
    CSV Export
         ↓
    Output CSV File
```

## 📝 Output Format

### CSV Output Structure
The output CSV includes:
- **Standard Fields**: text, confidence, line, word, page
- **Structured Fields** (if detected): element_symbol, element_name, value, unit
- **Semantic Fields** (if LayoutLMv3 enabled):
  - `semantic_metadata.document_type`: Type of document (invoice, form, table_data, etc.)
  - `semantic_metadata.document_sections`: Identified sections in document
  - `semantic_metadata.key_information`: Key information extracted
  - `semantic_metadata.enhanced`: True if LayoutLMv3 was applied

### Example Output
```csv
text,confidence,page,semantic_metadata.document_type,semantic_metadata.enhanced
"Element Symbol",0.95,1,"table_data",True
"Hydrogen",0.92,1,"table_data",True
"Value",0.89,1,"table_data",True
```

## 💡 LayoutLMv3 Enhancement Details

### What LayoutLMv3 Does
1. **Document Understanding**: Analyzes visual layout and text content together
2. **Document Classification**: Automatically detects document type
3. **Region Detection**: Identifies header, body, and footer regions
4. **Section Identification**: Recognizes logical sections in documents
5. **Semantic Analysis**: Understands meaning and context of extracted text

### When to Use LayoutLMv3

**Use LayoutLMv3 When:**
- You need to understand document semantics and meaning
- Documents have complex layouts
- You need to classify document types automatically
- Semantic context matters for your application
- You have GPU available (recommended)

**Skip LayoutLMv3 When:**
- You need maximum speed
- You only need raw text extraction
- Memory is limited
- Your documents are simple text-only PDFs

### Performance Impact
- **With LayoutLMv3**: Slower but more accurate semantic understanding
- **Without LayoutLMv3**: Faster extraction, basic OCR only
- **First Run**: Model downloads (~350MB) and initializes (may take 1-2 minutes)
- **Subsequent Runs**: Model cached locally, no download overhead

## 🎓 Example Workflows

### Workflow 1: Fast Text Extraction
```bash
# Extract all text quickly without semantic analysis
python -m src.main --input data/input/form.pdf --output data/output/form_text.csv --skip-layoutlm
```

### Workflow 2: Complete Analysis with GPU
```bash
# Full extraction with semantic understanding using GPU
python -m src.main --input data/input/invoice.pdf --output data/output/invoice_analysis.csv --device cuda
```

### Workflow 3: Table Extraction with Semantic Understanding
```bash
# Extract tables with semantic document understanding
python -m src.main --input data/input/data.pdf --output data/output/tables_semantic.csv --mode tables --device cpu
```

### Workflow 4: Batch Processing
```bash
# Process multiple files with LayoutLMv3
for file in data/input/*.pdf; do
    python -m src.main --input "$file" --output "data/output/$(basename $file .pdf).csv"
done
```

## 🐛 Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'transformers'"
**Solution:**
```bash
pip install transformers>=4.30.0
```

### Issue: "ModuleNotFoundError: No module named 'torch'"
**Solution:**
```bash
# For CPU
pip install torch torchvision

# For GPU (CUDA 11.8)
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Issue: "CUDA out of memory" error
**Solution:**
```bash
# Use CPU instead
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu
```

### Issue: "Model download is very slow"
**Solution:**
- First run downloads the model (~350MB)
- Uses default Hugging Face cache
- Subsequent runs use cached model
- To change cache location: `export HF_HOME=/path/to/cache`

### Issue: "PaddleOCR initialization fails"
**Solution:**
```bash
# Reinstall paddleocr
pip uninstall paddleocr paddlepaddle -y
pip install paddleocr paddlepaddle
```

## 📊 Sample Execution

### Input: `data/input/sample.pdf`
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --mode all --device cuda
```

### Expected Output

**Console Log:**
```
============================================================
OCR Pipeline with LayoutLMv3 Semantic Understanding started
============================================================
Input: data/input/sample.pdf
Output: data/output/result.csv
Mode: all
Use LayoutLMv3: True
Initializing LayoutLMv3 processor for semantic document understanding...
✓ LayoutLMv3 processor initialized successfully

--- Processing Page 1 ---
✓ Found table with 10 rows
Enhancing records with LayoutLMv3 semantic understanding on page 1
✓ Found 5 structured data points
Semantic enhancement completed for page 1
Document type detected: table_data

============================================================
✓ Total records extracted: 15
============================================================
✓ Results exported to: data/output/result.csv
============================================================
Pipeline completed successfully
============================================================
```

**Output File: `data/output/result.csv`**
Contains extracted data with semantic metadata from LayoutLMv3.

## 🔧 Configuration

### Modifying OCR Settings
Edit `src/ocr_engine.py`:
```python
def init_ocr():
    return PaddleOCR(
        use_angle_cls=True,        # Detect text angle
        lang="en",                 # Language
        use_table=True,            # Detect tables
        show_log=False             # Hide logs
    )
```

### Modifying LayoutLMv3 Model
Edit `src/layoutlm_processor.py`:
```python
def __init__(self, model_name: str = "microsoft/layoutlmv3-base", device: str = None):
    # Change model_name to:
    # "microsoft/layoutlmv3-large" for better accuracy (larger model)
    # "microsoft/layoutlmv3-base" for balanced speed/accuracy (default)
```

## 📚 Additional Resources

- **LayoutLMv3 Paper**: [arxiv.org/abs/2104.08387](https://arxiv.org/abs/2104.08387)
- **PaddleOCR GitHub**: [github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- **Hugging Face Transformers**: [huggingface.co/transformers](https://huggingface.co/transformers)
- **PyTorch Documentation**: [pytorch.org](https://pytorch.org)

## 📄 License

This project is provided as-is for educational and research purposes.

## 🤝 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review log files in `data/output/run.logs`
3. Ensure all dependencies are correctly installed
4. Verify PDF file format is compatible

---

**Last Updated:** January 2026
**Version:** 2.0 (with LayoutLMv3 Support)
bash
python -m src.main --input data/input/sample.pdf --output data/output/text.csv --mode text
```

### Extract All Data (Default)
```bash
python -m src.main --input data/input/sample.pdf --output data/output/result.csv --mode all
```

## Pipeline Steps

1. **Load PDF**: Convert PDF pages to high-resolution images (300 DPI default)
2. **Preprocess**: Apply image enhancements and automatic rotation correction
3. **OCR**: Run PaddleOCR with table detection enabled
4. **Parse Tables**: Extract table HTML and dynamically identify column structures
5. **Identify Columns**: Automatically detect column types:
   - `element_symbol`: Chemical element symbols (Fe, Al, Ti, etc.)
   - `element_name`: Element names or descriptors
   - `value`: Numeric values (normalized)
   - `unit`: Units of measurement (%, wt.%, MPa, etc.)
   - `property`: Property names or test descriptions
6. **Normalize**: Convert values to appropriate types and filter valid records
7. **Export**: Save structured data to CSV

## Output Format

### Table-based Output
The output CSV contains the following columns (when available):
- `page`: Source page number
- `element_symbol`: Chemical element symbol (e.g., Fe, Al)
- `element_name`: Element name or descriptor (optional)
- `value`: Numeric value (normalized)
- `unit`: Unit of measurement (e.g., wt.%, MPa)
- `property`: Test property or measurement type (optional)

Example:
```csv
page,element_symbol,value,unit
1,Fe,0.05,wt.%
1,Ti,0.15,wt.%
2,Al,0.08,wt.%
```

### Text-based Output
When extracting text:
- `page`: Source page number
- `line`: Line index
- `word`: Word index within line
- `text`: Recognized text
- `confidence`: OCR confidence score (0.0-1.0)

