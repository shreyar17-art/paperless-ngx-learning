# Module 3: The Factory Line

### Teaching Arc
- **Metaphor:** A factory assembly line. Each station adds something (text, tags, dates).
- **Opening hook:** Inside `consumer.py` - the brain of the operation.
- **Key insight:** The "Consumer" is the core process that moves a document through specific "checkpoints."
- **Why care?**: This is where most logic lives; understanding it lets you add custom processing rules.

### Code Snippets
File: src/documents/consumer.py (lines 520-538)
```python
                    document_parser.parse(
                        self.working_copy,
                        mime_type,
                        produce_archive=produce_archive,
                    )

                    self.log.debug(f"Generating thumbnail for {self.filename}...")
                    self._send_progress(
                        70,
                        100,
                        ProgressStatusOptions.WORKING,
                        ConsumerStatusShortMessage.GENERATING_THUMBNAIL,
                    )
                    thumbnail = document_parser.get_thumbnail(
                        self.working_copy,
                        mime_type,
                    )

                    text = document_parser.get_text()
                    date = document_parser.get_date()
```

### Interactive Elements
- [x] **Code↔English translation** — `parse` (Read the file), `get_thumbnail` (Take a picture), `get_text` (Listen for words), `get_date` (Look for numbers).
- [x] **Data flow animation** — actors: [Document, Parser, Thumbnailer, Database]. Steps: [Document enters Parser -> Text extracted -> Thumbnailer created -> All data saved to DB].
- [x] **Quiz** — 4 questions, style: debugging. "If a document has no preview image, which line of code likely failed?"

### Connections
- **Previous module:** The Command Center.
- **Next module:** Reading the Unreadable (Focusing on the OCR station).
