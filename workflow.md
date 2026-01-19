# OCR  Workflow


```mermaid
graph TD
    A["Start: PDF Processing<br/>args: input_path, output_path, mode"] -->|Load PDF File| B["pdf_loader.py<br/>load_pdf()"]
    B -->|Convert PDF to Images<br/>DPI: 300| C["PIL Images<br/>one per page"]
    
    C -->|For Each Page| D["Initialize OCR Engine<br/>ocr_engine.py<br/>init_ocr()"]
    D -->|PaddleOCR Config<br/>use_table=True<br/>use_angle_cls=True| E["PaddleOCR<br/>Engine Ready"]
    
    E -->|Process Page Image| F["preprocess.py<br/>preprocess()"]
    F -->|1. Convert RGB to BGR| F1["BGR Image"]
    F1 -->|2. Convert to Grayscale| F2["Grayscale Image"]
    F2 -->|3. Apply Gaussian Blur| F3["Blurred Image"]
    F3 -->|4. Threshold OTSU| F4["Binary Thresholded Image"]
    F4 -->|5. Auto-Rotation Detection| F5["Rotated & Corrected Image"]
    
    F5 -->|Preprocessed Image| G["run_ocr()"]
    G -->|Execute PaddleOCR<br/>with table detection| H["OCR Result<br/>Text + Tables"]
    
    H -->|Mode: tables, all| I["extract_table_blocks()"]
    I -->|For Each Table Found| J["table_html_parser.py<br/>parse_table_html()"]
    J -->|Parse HTML with BeautifulSoup| K["Table Rows<br/>with Position & Text"]
    
    K -->|Parse Structure| L["Analyze Column Patterns"]
    L -->|For Each Column| M["Identify Column Type"]
    M -->|Detect Content Type| N{Column Type}
    
    N -->|Chemical Symbol| N1["element_symbol"]
    N -->|Numeric Data| N2["value"]
    N -->|Unit/Measurement| N3["unit"]
    N -->|Element Name| N4["element_name"]
    N -->|Property/Test Name| N5["property_name"]
    N -->|Other Data| N6["descriptor"]
    
    N1 --> O["Structure Table Data"]
    N2 --> O
    N3 --> O
    N4 --> O
    N5 --> O
    N6 --> O
    
    O -->|Structured Table Rows<br/>with page number| P["Table Records List"]
    
    H -->|Mode: text, all| Q["Extract Text Blocks"]
    Q -->|Parse OCR Result<br/>Extract line & word position| R["Text Blocks<br/>with confidence scores"]
    
    R -->|Analyze Patterns| S["Analyze Text Patterns"]
    S -->|Look for Element Symbols<br/>+ Values + Units| T{Find Patterns}
    
    T -->|Symbol + Value Found| U["Create Structured Record<br/>element_symbol, value, unit"]
    T -->|No Patterns| V["High Confidence Text<br/>confidence > 0.7"]
    
    U -->|Add page number| P
    V -->|Raw Text Records<br/>line, word, text, confidence| P
    
    P -->|Normalize Records| W["Normalize Values<br/>Replace comma with dot<br/>Convert to float"]
    
    W -->|Filter Valid| X{Check Record Validity}
    X -->|Has symbol OR value OR name| Y["Valid Records"]
    X -->|Empty/Invalid| Z["Filter Out"]
    
    Y -->|Export to CSV| AA["Convert to DataFrame<br/>Reorder Columns"]
    AA -->|Preferred Column Order:<br/>page, element_symbol,<br/>element_name, value,<br/>unit, property, etc.| AB["Output CSV File"]
    
    AB -->|Log Results| AC["Log Completion<br/>Record Count<br/>Output Path"]
    AC -->|End| AD["✓ Pipeline Complete"]
    
    style A fill:#e1f5ff
    style B fill:#fff3e0
    style F fill:#f3e5f5
    style G fill:#e8f5e9
    style I fill:#fce4ec
    style J fill:#fce4ec
    style L fill:#fff9c4
    style M fill:#fff9c4
    style O fill:#c8e6c9
    style P fill:#c8e6c9
    style Q fill:#e0f2f1
    style R fill:#e0f2f1
    style S fill:#e0f2f1
    style W fill:#f1f8e9
    style X fill:#f1f8e9
    style Y fill:#c8e6c9
    style AA fill:#ffe0b2
    style AB fill:#c5e1a5
    style AD fill:#a5d6a7
```
