<!-- ====================================================================== -->
<!--                      PAGE: Roadmap.md                                  -->
<!-- ====================================================================== -->

# Roadmap

This document outlines the future direction and planned features for PyNotes AI.

---

### Short-Term Goals (Up Next)
* **Confirmation Dialog for Note Deletion**: To prevent accidental data loss, a modal dialog will be added to confirm the `Ctrl+D` action.
* **Note Search/Filtering**: An input field will be added above the notes list to allow for real-time filtering of notes by title.
* **Markdown Preview Mode**: A keybinding (`Ctrl+R`) will be added to toggle between the raw markdown editor and a rendered, read-only preview of the note.

### Mid-Term Goals (Future Enhancements)
* **Contextual AI Actions**: Keybindings to send the current note's content to the AI with a specific prompt (e.g., "Summarize this note," "Check for grammar errors," "Generate a title").
* **AI Chat History**: The AI panel will be updated to maintain a scrollable history of the current conversation.
* **Consolidated Configuration File**: A single `config.toml` file will be created to manage the API key, default theme, and other user preferences.

### Long-Term Goals (Vision)
* **Support for Multiple AI Models**: Abstract the AI backend to allow users to plug in different models (e.g., local models, other API providers).
* **Plugin System**: Develop a simple plugin architecture to allow for community-contributed features and integrations.
* **External Theme File Support**: Allow users to create and drop in their own `.tcss` theme files into a `themes/` directory.
