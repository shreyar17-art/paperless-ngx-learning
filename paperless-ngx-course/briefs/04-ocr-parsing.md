# Module 4: Reading the Unreadable

### Teaching Arc
- **Metaphor:** A translator with a magnifying glass. Turning pictures into words.
- **Opening hook:** How does Paperless "copy" text out of a scanned image?
- **Key insight:** OCR (Tesseract) turns pixels into text, and "Parsers" handle different file types.
- **Why care?**: Helps you troubleshoot bad text extraction or unsupported file types.

### Code Snippets
File: src/documents/consumer.py (lines 158-177)
```python
    # auto: produce archives for scanned/image documents; skip for born-digital PDFs.
    if mime_type.startswith("image/"):
        _log.debug("Archive: yes — image document, ARCHIVE_FILE_GENERATION=auto")
        return True
    if mime_type == "application/pdf":
        if is_tagged_pdf(document_path):
            return False
        text = extract_pdf_text(document_path)
        if text is None or len(text) <= PDF_TEXT_MIN_LENGTH:
            _log.debug(
                "Archive: yes — scanned PDF (text_length=%d ≤ %d),"
                " ARCHIVE_FILE_GENERATION=auto",
                len(text) if text else 0,
                PDF_TEXT_MIN_LENGTH,
            )
            return True
```

### Interactive Elements
- [x] **Code↔English translation** — `mime_type.startswith("image/")` (Is this a picture?), `extract_pdf_text` (Can I read this PDF directly?), `len(text) <= PDF_TEXT_MIN_LENGTH` (Is there too little text to be useful?).
- [x] **Drag-and-drop** — Match the file type (PNG, Digital PDF, Scanned PDF) to the action (OCR required, No OCR needed, Text extraction only).
- [x] **Quiz** — 3 questions, style: application. "Why does Paperless create a new version of my scanned PDF?"

### Connections
- **Previous module:** The Factory Line.
- **Next module:** The Smart Librarian (What do we do with all this text?).
