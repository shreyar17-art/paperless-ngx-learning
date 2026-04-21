# Module 6: Automating Everything

### Teaching Arc
- **Metaphor:** A helpful butler who checks your mail and organizes your inbox.
- **Hook:** Fetching documents straight from your email or scanner.
- **Key insight:** Paperless extends beyond manual uploads to automated "Inboxes" and "Workflows."
- **Why care?**: Helps you scale your setup and bridge the gap between "scanned" and "organized."

### Code Snippets
File: src/documents/consumer.py (lines 75-87)
```python
    def run(self) -> str | None:
        """
        Get overrides from matching workflows
        """
        overrides, msg = run_workflows(
            trigger_type=WorkflowTrigger.WorkflowTriggerType.CONSUMPTION,
            document=self.input_doc,
            logging_group=None,
            overrides=DocumentMetadataOverrides(),
        )
        if overrides:
            self.metadata.update(overrides)
        return msg
```

### Interactive Elements
- [x] **Code↔English translation** — `run_workflows` (Check my list of chores), `overrides` (Change the plan based on the chore).
- [x] **Data flow animation** — actors: [Email, Workflow Trigger, Consumer]. Steps: [Email arrives -> Trigger detects target -> Metadata overridden -> Document filed automatically].
- [x] **Quiz** — 4 questions, style: debugging. "My email document is showing up with the wrong tag. Where should I check first?"

### Connections
- **Previous module:** The Smart Librarian.
- **Finish Line:** Congratulations on finishing the course!
