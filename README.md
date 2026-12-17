# Project Zomboid macOS installer

This public repository is a **template only**. Do not run its workflow here: downloaded game files are uploaded as an Actions artifact, which may be publicly accessible from this public repository.

To use it safely:

1. Create your own **private** repository from this template.
2. In your private copy, add an Actions repository secret named `STEAM_PASSWORD` containing your own Steam password.
3. Use a Steam account that owns Project Zomboid.
4. Run the **Download Steam Files** workflow in your private copy.

Workflow inputs, including your Steam username and Steam Guard code, may be visible to people who have access to your private copy. Only run it in a repository whose access you trust.
