<!-- ====================================================================== -->
<!--                      PAGE: Configuration.md                            -->
<!-- ====================================================================== -->

# Configuration

PyNotes AI uses a few local files to store its configuration. These are kept separate from the main code.

---

### Gemini API Key

The application requires a Google Gemini API key to power its AI features.

**File Location**: `.gemini_api_key` in the root of the project directory.

**How to Get a Key:**
1.  Go to [Google AI Studio](https://aistudio.google.com/).
2.  Sign in with your Google account.
3.  Click on **"Get API key"** in the top left corner.
4.  Create a new API key in a new or existing Google Cloud project.
5.  Copy the generated key.
6.  When you run PyNotes AI for the first time, it will prompt you to paste this key.

> [!IMPORTANT]
> This file is listed in `.gitignore` to prevent you from accidentally sharing your secret key on GitHub.

### Theming

The default theme is set directly within the `main.py` file. You can change this to any theme provided by the `textual-themes` library (e.g., "gruvbox", "dracula", "nord").

```python
# In main.py, inside the PyNotesAIApp class
class PyNotesAIApp(App):
    # Set the default theme here from the textual-themes list
    DEFAULT_THEME = "catppuccin-mocha"
```

You can always switch themes during runtime by opening the command palette with `Ctrl+P` and selecting "Themes".

### Log File

For debugging purposes, the application writes a log file containing information and any errors that occur.

**File Location**: `pynotes_ai.log` in the root of the project directory. If you encounter a crash, the contents of this file are very helpful for diagnosing the problem.

