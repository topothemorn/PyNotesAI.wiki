<!-- ====================================================================== -->
<!--                      PAGE: Installation-in-Depth.md                    -->
<!-- ====================================================================== -->

# Installation in Depth

This guide provides more detailed installation instructions for PyNotes AI. For a quick start, see the main [[Home|README]].

---

### Understanding Virtual Environments

A Python virtual environment (`venv`) is a self-contained directory that holds a specific Python interpreter and its own set of installed packages.

**Why use one?**
* **Avoids Conflicts**: It prevents package version conflicts between different projects. PyNotes AI's dependencies won't interfere with other Python projects on your system.
* **Cleanliness**: It keeps your global Python installation clean and tidy.
* **Portability**: It makes it easy to recreate the exact environment on another machine.

**Creating and Activating a `venv`:**

```bash
# Navigate to your project folder
cd PyNotesAI

# Create the virtual environment (named 'venv')
python3 -m venv venv

# Activate it
# On macOS and Linux:
source venv/bin/activate

# On Windows (PowerShell or CMD):
venv\Scripts\activate
```

You'll know it's active because your terminal prompt will change to show `(venv)`.

### Project Dependencies

The `pip install -r requirements.txt` command installs the following essential libraries:

* **`textual`**: The core framework used to build the entire terminal user interface.
* **`google-generativeai`**: The official Python library for interacting with the Google Gemini API.
* **`textual-themes`**: A third-party library that provides the rich list of themes available in the command palette (`Ctrl+P`).
