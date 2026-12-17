# Project Zomboid files for pziOS

> **This repository is a template, not an installer.** It provides a GitHub Actions workflow to download Project Zomboid files for pziOS; it does not create or install a macOS app.

## Before you start

**Use a private copy:** Don’t run the workflow in this public repository, since its artifact **WILL** be accessible to people who can view the repo. **Use this template** to create a new **private** repository.

If you do not know how to copy the template on mobile, go to share and copy the link, then go to safari paste then 
/generate

## Download the game files

1. **Add your Steam password:** In your new repo, go to **Settings (settings is in github browser not the app) → Secrets and variables → Actions → New repository secret**. Name it `STEAM_PASSWORD`. Use an account that owns Project Zomboid; never put your password in a workflow input or commitit. 

2. **Run the workflow:** Go to **Actions → Download Steam Files → Run workflow**. Enter your Steam username and current Steam Guard code.
(Note: People with access to the repo can see workflow inputs, including that code. thats another reason we dont do it here)

3. **Geting the files:** When the run finishes, download the `pzios-game-files` artifact from its summary, extract it, and use the `pz_files` folder with pziOS. Keep the artifact private. 

Note: need to be on the website. 

**Don’t redistribute the game files.**
