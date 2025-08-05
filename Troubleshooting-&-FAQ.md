<!-- ====================================================================== -->
<!--                      PAGE: Troubleshooting-&-FAQ.md                      -->
<!-- ====================================================================== -->

# Troubleshooting & FAQ

Find solutions to common problems here.

---

**Q: The theme list in the command palette (`Ctrl+P`) is empty or only shows "light" and "dark".**

**A:** This happens when the `textual-themes` library is not installed. Make sure you have installed all dependencies from `requirements.txt` by running this command in your project folder:
```bash
pip install -r requirements.txt
```

**Q: I get an error about my API Key when I try to use the AI.**

**A:** This can have a few causes:
1.  The key stored in the `.gemini_api_key` file might be incorrect or have extra spaces. Try deleting the file and re-entering the key with `Ctrl+E`.
2.  The API key may not be enabled for the "Generative Language API" in your Google Cloud project.
3.  Your free tier credits may have expired.

**Q: The app crashed. How can I get help?**

**A:** The application writes a log of events and errors to `pynotes_ai.log` in the project directory. The contents of this file are extremely helpful for debugging. If you are still stuck, please [open an issue](https://github.com/YOUR_USERNAME/PyNotesAI/issues) on GitHub and include the relevant parts of the log file.

**Q: `Ctrl+D` deletes a character instead of the note.**

**A:** This was a bug in an earlier version of the application. Please ensure you are running the latest version of the code from the repository.
