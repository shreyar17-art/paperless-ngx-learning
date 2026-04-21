# Module 1: The Grand Tour

### Teaching Arc
- **Metaphor:** A magic conveyor belt. You drop a physical box at one end (physical document) and it gets scanned, labeled, and filed into a digital folder at the other end.
- **Opening hook:** You drop a PDF into the "consume" folder. Why does it show up in your browser seconds later?
- **Key insight:** Paperless is a sequence of hand-offs between specialized "workers."
- **"Why should I care?":** Helps you understand where to look when a document doesn't show up.

### Code Snippets
File: src/documents/consumer.py (lines 488-511)
```python
            # This doesn't parse the document yet, but gives us a parser.
            with parser_class() as document_parser:
                document_parser.configure(
                    ParserContext(mailrule_id=self.input_doc.mailrule_id),
                )

                self.log.debug(
                    f"Parser: {document_parser.name} v{document_parser.version}",
                )

                # Parse the document. This may take some time.
                try:
                    self._send_progress(
                        20,
                        100,
                        ProgressStatusOptions.WORKING,
                        ConsumerStatusShortMessage.PARSING_DOCUMENT,
                    )
```

### Interactive Elements
- [x] **Code↔English translation** — Line 488 (Getting the right tool), 493 (Identifying the worker), 506 (Reporting progress).
- [x] **Data flow animation** — actors: [Consume Folder, Consumer Worker, Database, Storage]. Steps: [File landed in Folder, Consumer picks it up, Database entry created, File moved to Storage].
- [x] **Quiz** — 3 questions, style: architecture. 1. Where does the file start? 2. Who is the "main character" that moves the file? 3. What's the last step?

### Connections
- **Next module:** The Command Center — looking at how the web UI communicates with this worker.
- **Tone/style notes:** Use "teal" as the primary brand color.
