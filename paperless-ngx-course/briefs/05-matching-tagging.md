# Module 5: The Smart Librarian

### Teaching Arc
- **Metaphor:** A librarian with a set of filters. Matching incoming books to existing categories.
- **Hook:** How did Paperless know this receipt was from "Amazon"?
- **Key insight:** Classification is based on rules (Matching) or patterns (Machine Learning).
- **Why care?**: Knowing how matching works lets you set up more precise automation rules.

### Code Snippets
File: src/documents/matching.py (concept)
```python
# (Self-note: I'll use the idea from the views where it calls matching)
from documents.matching import match_tags
# tags = match_tags(document)
```

### Interactive Elements
- [x] **Code↔English translation** — `match_tags` (Find tags that fit), `classifier` (The AI brain that learns from your filing).
- [x] **Group chat animation** — actors: [Librarian, Neural Network]. Flow: [Librarian: "I found the word 'Invoice'. What do you think?", AI: "I've seen this before. It's usually 'Bills'.", Librarian: "Adding the 'Bills' tag now!"].
- [x] **Quiz** — 3 questions, style: decision. "Should I use 'Any' matching or 'All' matching for this specific tag?"

### Connections
- **Previous module:** Reading the Unreadable.
- **Next module:** Automating Everything.
