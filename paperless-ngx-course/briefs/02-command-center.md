# Module 2: The Command Center

### Teaching Arc
- **Metaphor:** A walkie-talkie conversation. The Frontend asks for things, and the Backend replies with data.
- **Opening hook:** How does the webpage know about all your documents?
- **Key insight:** The Frontend (Angular) and Backend (Django) are separate apps that talk via an API.
- **Why care?**: Helps you debug UI glitches vs. server errors and steer AI to the right codebase.

### Code Snippets
File: src/documents/views.py (lines 620-639)
```python
    retrieve=extend_schema(
        description="Retrieve a single document",
        responses={
            200: DocumentSerializer(all_fields=True),
            400: None,
        },
        parameters=[
            OpenApiParameter(
                name="full_perms",
                type=OpenApiTypes.BOOL,
                location=OpenApiParameter.QUERY,
            ),
        ],
    ),
```

### Interactive Elements
- [x] **Code↔English translation** — Explaining "Retrieve" (Ask for one document), "200: DocumentSerializer" (Here is the data in a standard format).
- [x] **Group chat animation** — actors: [Browser, Django Server]. Message flow: [Browser: "Hey, give me Document #42", Server: "Checking permissions...", Server: "Access granted! Here is the JSON data", Browser: "Thanks! Rendering the PDF now."].
- [x] **Quiz** — 3 questions, style: scenario. "The page says 'Connection Error'. Is this likely a Frontend or Backend issue?"

### Connections
- **Previous module:** The Grand Tour.
- **Next module:** The Factory Line.
