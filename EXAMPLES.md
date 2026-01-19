# Usage Examples & Practical Scenarios

## 📚 Real-World Usage Examples

This guide provides practical examples for different use cases with the OCR Pipeline and LayoutLMv3.

---

## Example 1: Extract Data from an Invoice PDF

### Scenario
You have an invoice PDF and want to extract all structured data with semantic understanding.

### Command
```bash
python -m src.main \
    --input data/input/invoice.pdf \
    --output data/output/invoice_extracted.csv \
    --mode all \
    --device cuda
```

### What Happens
1. PDF is loaded and converted to images
2. PaddleOCR extracts text from invoice
3. LayoutLMv3 classifies document as "invoice"
4. LayoutLMv3 identifies sections (header, body, footer)
5. Data is extracted and exported to CSV with semantic metadata

### Expected Output
```csv
text,confidence,page,semantic_metadata.document_type,semantic_metadata.enhanced
Invoice Number,0.95,1,invoice,True
ABC123456,0.92,1,invoice,True
Invoice Date,0.94,1,invoice,True
2024-01-15,0.91,1,invoice,True
Amount,0.96,1,invoice,True
$1,500.00,0.93,1,invoice,True
```

---

## Example 2: Extract Tables from Multiple PDF Files

### Scenario
You have 10 PDF files with data tables and want to extract all tables quickly.

### Command - Single File
```bash
python -m src.main \
    --input data/input/data_table.pdf \
    --output data/output/data_table_extracted.csv \
    --mode tables
```

### Command - Batch Processing (All Files)

#### Windows PowerShell
```powershell
Get-ChildItem data/input/*.pdf | ForEach-Object {
    python -m src.main `
        --input $_.FullName `
        --output "data/output/$($_.BaseName)_tables.csv" `
        --mode tables
}
```

#### Windows Command Prompt
```bash
for %%F in (data\input\*.pdf) do (
    python -m src.main --input "%%F" --output "data\output\%%~nF_tables.csv" --mode tables
)
```

#### macOS/Linux Bash
```bash
for file in data/input/*.pdf; do
    filename=$(basename "$file" .pdf)
    python -m src.main --input "$file" --output "data/output/${filename}_tables.csv" --mode tables
done
```

### Processing Speed Comparison
- **With LayoutLMv3**: ~30-60 seconds per page
- **Without LayoutLMv3** (`--skip-layoutlm`): ~5-10 seconds per page

---

## Example 3: Fast Text Extraction (No Semantic Analysis)

### Scenario
You need to extract text quickly from a large PDF document. Semantic understanding is not required.

### Command
```bash
python -m src.main \
    --input data/input/large_document.pdf \
    --output data/output/text_only.csv \
    --mode text \
    --skip-layoutlm
```

### Performance
- Faster execution (no model loading)
- Uses less memory
- No semantic metadata in output
- Good for quick text extraction

### Output
```csv
text,confidence,line,word,page
The,0.95,0,0,1
quick,0.93,0,1,1
brown,0.91,0,2,1
fox,0.94,0,3,1
```

---

## Example 4: GPU vs CPU Processing

### Command - Using GPU (Faster)
```bash
python -m src.main \
    --input data/input/document.pdf \
    --output data/output/gpu_result.csv \
    --device cuda
```

**Performance**: ~20-30 seconds per page

### Command - Using CPU (Compatible)
```bash
python -m src.main \
    --input data/input/document.pdf \
    --output data/output/cpu_result.csv \
    --device cpu
```

**Performance**: ~40-60 seconds per page

### When to Use GPU
- ✅ Processing multiple documents
- ✅ Need faster results
- ✅ Have NVIDIA GPU available
- ✅ Processing large PDFs

### When to Use CPU
- ✅ GPU not available
- ✅ Processing single small PDF
- ✅ Limited memory
- ✅ Want to avoid CUDA setup

---

## Example 5: Extract Specific Data Types

### Extract Tables Only (No Text)
```bash
python -m src.main \
    --input data/input/financial_report.pdf \
    --output data/output/tables_only.csv \
    --mode tables
```

### Extract Text Only (No Tables)
```bash
python -m src.main \
    --input data/input/article.pdf \
    --output data/output/text_only.csv \
    --mode text
```

### Extract Both (Default)
```bash
python -m src.main \
    --input data/input/mixed_content.pdf \
    --output data/output/all_data.csv \
    --mode all
```

---

## Example 6: Production Batch Processing

### Scenario
You need to process all PDFs in a folder and generate a summary report.

### PowerShell Script
```powershell
# save as process_pdfs.ps1

$inputFolder = "data/input"
$outputFolder = "data/output"
$logFile = "data/output/batch_processing.log"

$startTime = Get-Date
Write-Host "Starting batch processing at $startTime"

$pdfFiles = Get-ChildItem "$inputFolder/*.pdf"
$totalFiles = $pdfFiles.Count
$processedFiles = 0
$failedFiles = 0

foreach ($file in $pdfFiles) {
    $filename = $file.BaseName
    $outputFile = "$outputFolder/${filename}_extracted.csv"
    
    Write-Host "Processing: $($file.Name) [$($processedFiles + 1)/$totalFiles]"
    
    try {
        python -m src.main `
            --input $file.FullName `
            --output $outputFile `
            --mode all `
            --device cuda
        
        $processedFiles++
        Add-Content $logFile "[SUCCESS] $filename"
    } catch {
        $failedFiles++
        Add-Content $logFile "[ERROR] $filename - $_"
        Write-Host "Failed to process: $filename" -ForegroundColor Red
    }
}

$endTime = Get-Date
$duration = $endTime - $startTime

Write-Host ""
Write-Host "==================================="
Write-Host "Batch Processing Complete"
Write-Host "Total Files: $totalFiles"
Write-Host "Processed: $processedFiles"
Write-Host "Failed: $failedFiles"
Write-Host "Duration: $($duration.TotalMinutes) minutes"
Write-Host "===================================" -ForegroundColor Green

Add-Content $logFile ""
Add-Content $logFile "=== BATCH PROCESSING SUMMARY ==="
Add-Content $logFile "Total: $totalFiles | Success: $processedFiles | Failed: $failedFiles"
Add-Content $logFile "Duration: $($duration.TotalMinutes) minutes"
```

### Run the Script
```powershell
.\process_pdfs.ps1
```

---

## Example 7: Processing with Error Handling

### Bash Script (macOS/Linux)
```bash
#!/bin/bash

# save as process_with_error_handling.sh

INPUT_DIR="data/input"
OUTPUT_DIR="data/output"
LOG_FILE="$OUTPUT_DIR/processing.log"
FAILED_FILES="$OUTPUT_DIR/failed_files.txt"

# Initialize log files
> "$LOG_FILE"
> "$FAILED_FILES"

total=0
success=0
failed=0

echo "Starting batch processing..." | tee -a "$LOG_FILE"

for pdf_file in "$INPUT_DIR"/*.pdf; do
    if [ ! -f "$pdf_file" ]; then
        continue
    fi
    
    filename=$(basename "$pdf_file")
    output_file="$OUTPUT_DIR/${filename%.pdf}_extracted.csv"
    
    echo "Processing: $filename" | tee -a "$LOG_FILE"
    
    ((total++))
    
    if python -m src.main --input "$pdf_file" --output "$output_file" --mode all; then
        echo "[SUCCESS] $filename" >> "$LOG_FILE"
        ((success++))
    else
        echo "[FAILED] $filename" | tee -a "$LOG_FILE"
        echo "$filename" >> "$FAILED_FILES"
        ((failed++))
    fi
done

echo "" | tee -a "$LOG_FILE"
echo "==================================" | tee -a "$LOG_FILE"
echo "Processing Complete" | tee -a "$LOG_FILE"
echo "Total: $total | Success: $success | Failed: $failed" | tee -a "$LOG_FILE"
echo "==================================" | tee -a "$LOG_FILE"

if [ $failed -gt 0 ]; then
    echo ""
    echo "Failed files listed in: $FAILED_FILES"
    cat "$FAILED_FILES"
fi
```

### Run the Script
```bash
chmod +x process_with_error_handling.sh
./process_with_error_handling.sh
```

---

## Example 8: Performance Optimization

### Scenario
You need to process many PDFs and want to optimize performance.

#### Strategy 1: Use CPU for Initial Fast Pass
```bash
# Fast extraction without LayoutLMv3
python -m src.main \
    --input data/input/large_batch.pdf \
    --output data/output/fast_result.csv \
    --skip-layoutlm
```

#### Strategy 2: Selective LayoutLMv3 Processing
```bash
# Only use LayoutLMv3 for critical documents
python -m src.main \
    --input data/input/important_document.pdf \
    --output data/output/semantic_result.csv \
    --device cuda
```

#### Strategy 3: Optimize Model Loading
```bash
# Load model once for multiple files
python << 'EOF'
from src.layoutlm_processor import LayoutLMv3Processor
from src.main import main
import sys

# Initialize model once
processor = LayoutLMv3Processor(device='cuda')

# Process multiple files with same model
pdf_files = ['file1.pdf', 'file2.pdf', 'file3.pdf']
for pdf in pdf_files:
    sys.argv = ['main.py', '--input', pdf, '--output', f'{pdf}.csv']
    main()
EOF
```

---

## Example 9: Process Specific Document Types

### Invoice Processing
```bash
python -m src.main \
    --input data/input/invoices/invoice_2024.pdf \
    --output data/output/invoice_data.csv \
    --mode all \
    --device cuda
```

### Form Processing
```bash
python -m src.main \
    --input data/input/forms/application_form.pdf \
    --output data/output/form_data.csv \
    --mode text
```

### Receipt Processing
```bash
python -m src.main \
    --input data/input/receipts/receipt_001.pdf \
    --output data/output/receipt_data.csv \
    --mode all
```

### Report Processing
```bash
python -m src.main \
    --input data/input/reports/annual_report.pdf \
    --output data/output/report_data.csv \
    --mode all \
    --skip-layoutlm  # Faster for large documents
```

---

## Example 10: Monitoring and Logging

### Enable Detailed Logging
All logs are automatically saved to `data/output/run.logs`

### Check Logs
```bash
# View latest log
tail -f data/output/run.logs

# Search for errors in logs
grep ERROR data/output/run.logs

# Count successful extractions
grep "✓ Total records" data/output/run.logs
```

### Create Processing Report
```powershell
# Get summary of all extractions
Get-ChildItem data/output/*.csv | ForEach-Object {
    $rows = (Get-Content $_.FullName | Measure-Object -Line).Lines - 1
    Write-Host "$($_.Name): $rows rows extracted"
}
```

---

## ⚡ Performance Comparison

### Extraction Speed Comparison

| Configuration | Speed | Memory | Best For |
|---|---|---|---|
| CPU + Skip LayoutLMv3 | ⚡⚡⚡ (5-10s) | 1-2GB | Quick extractions |
| CPU + LayoutLMv3 | ⚡⚡ (40-60s) | 3-4GB | Standard processing |
| GPU + LayoutLMv3 | ⚡ (20-30s) | 4-6GB | Batch processing |

---

## 🐛 Troubleshooting Examples

### Issue: "Out of Memory" Error
```bash
# Solution: Use CPU instead of GPU
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cpu

# Or skip LayoutLMv3
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm
```

### Issue: "No PDF found" Error
```bash
# Make sure PDF is in correct location
dir data/input/

# Use full path if needed
python -m src.main --input "c:\full\path\to\document.pdf" --output data/output/result.csv
```

### Issue: "Permission Denied" Error
```bash
# On Windows, run as Administrator
# Or check folder permissions:
icacls data/output /grant Everyone:F

# On macOS/Linux:
chmod -R 755 data/output/
```

---

## 📊 Output Analysis

### Analyze Extraction Quality
```python
import pandas as pd

# Load extracted data
df = pd.read_csv('data/output/result.csv')

# Statistics
print(f"Total records: {len(df)}")
print(f"Average confidence: {df['confidence'].mean():.2f}")
print(f"High confidence (>0.9): {len(df[df['confidence'] > 0.9])}")
print(f"Document types detected: {df['semantic_metadata.document_type'].unique()}")
```

---

## 🎓 Next Steps

1. Choose your use case from the examples above
2. Prepare your PDF files
3. Run the appropriate command
4. Check the output CSV file
5. Analyze results

---

**Quick Reference Commands:**

```bash
# Fast extraction (no LayoutLMv3)
python -m src.main --input data/input/file.pdf --output data/output/result.csv --skip-layoutlm

# Full extraction with GPU
python -m src.main --input data/input/file.pdf --output data/output/result.csv --device cuda

# Table extraction only
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode tables

# Text extraction only
python -m src.main --input data/input/file.pdf --output data/output/result.csv --mode text
```

For more information, see [README.md](README.md) and [QUICKSTART.md](QUICKSTART.md).
