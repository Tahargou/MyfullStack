```mermaid
sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save

    Note right of browser: JavaScript prevents the default form submission

    browser->>server: POST /exampleapp/new_note_spa
    activate server
    Note right of server: Server receives the note as JSON
    server-->>browser: 201 Created
    deactivate server

    Note right of browser: Browser stays on the same page
    Note right of browser: JavaScript adds the new note to the page
```