Here is the content converted to a clean Markdown (`.md`) file format for you:

````markdown
# Windows Native Development Setup (No Git Bash)

---

### 1. Install Git for Windows (without using Git Bash)

- Download Git installer here:  
  [https://git-scm.com/downloads/win#:~:text=Git%20for%20Windows/x64%20Setup.]
- Run the installer.
---
# Git for Windows Installation Guide

This guide walks you through the main steps and recommended choices when installing Git for Windows.

---

## Select Components

When you get to the **Select Components** step in the Git for Windows installer, here’s what you should do:

### Recommended Components to Select:
- **Git Bash Here** (adds context menu option to open Git Bash, optional but handy) — *check*
- **Git GUI Here** (optional, GUI tool) — *check*
- **Associate .git configuration files with the default text editor** (optional) — *check if you want*
- **Associate .sh files to be run with Bash** (optional) — *check if you want .sh files to open with Git Bash*
- **Check daily for Git for Windows updates** (optional) — *check if you want automatic update reminders*

> **Important:**  
> Do not uncheck anything critical.  
> Ensure the option “Git from the command line and also from 3rd-party software” will be selectable in the next step.  
> This step is mostly optional features — the defaults are generally fine.

---

## Start Menu Folder

At the **Start Menu Folder** step during installation:

- The default folder name (e.g., `Git` or `Git for Windows`) is fine — just leave it as is.
- If you prefer no Start Menu shortcuts, check “Don’t create a Start Menu folder.”
- For most users, clicking **Next** with the default folder is best.

---

## Choosing the Default Editor Used by Git

Options typically include:

- **Vim (default):** Terminal-based, powerful but complex.
- **Notepad:** Simple Windows text editor.
- **Notepad++:** Lightweight popular editor (if installed).
- **Visual Studio Code:** Modern, feature-rich editor (if installed).
- **Nano:** Simpler terminal editor, easier for beginners.

**Recommendations:**

- If you use VS Code, select it.
- For beginners, Nano is a friendly choice.
- If unsure, Vim (default) or Notepad are safe options.

Use arrow keys to select, then press Enter.

---

## Adjusting User Name (Git Configuration)

During or after installation, set your Git user name and email to appear in commits:

**During installation:**  
Type your full name when prompted.

**After installation (in Git Bash or terminal):**
```bash
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"

---

### 2. Verify Git works in Command Prompt

- Open a new **Command Prompt (CMD)** window.
- Run:

  ```bash
  git --version
````

* You should see the installed Git version.

---

### 3. Enable OpenSSH Client on Windows

* Check if SSH client is available:

  ```bash
  ssh -V
  ```

* If it shows a version, you’re good.

* If not installed:

  * Go to **Settings → Apps → Optional Features → Add a feature**.
  * Search for **OpenSSH Client** and install it.

---

### 4. Set up SSH keys for Git

* Generate SSH keys in CMD:

  ```bash
  ssh-keygen -t ed25519 -C "your_email@example.com"
  ```

* Follow prompts to save keys (default location is fine).

* Add the **public key** (found at `C:\Users\YourUser\.ssh\id_ed25519.pub`) to your Git hosting service (GitHub, GitLab, etc.).

---

### 5. Install Python on Windows

* Download Python from: [https://www.python.org/downloads/windows/#:~:text=3.13.3%20cannot%20be%20used%20on%20Windows%207%20or%20earlier.-,Download%20Windows%20installer%20(64%2Dbit),-Download%20Windows%20installer%20(32%2Dbit)]
* Run the installer.
* Make sure to check **“Add python.exe to PATH”** during installation.

---

### 6. Verify Python and pip in CMD

* Open a new Command Prompt.

* Run:

  ```bash
  python --version
  pip --version
  ```

* You should see the installed versions.

---

### 7. Create and activate a Python virtual environment (venv)
git clone -b editor/AJprogramming123 --single-branch git@github.com:CapstoneNutritionTeam/nutritrack-capstone.git

* Navigate to your project directory:

  ```bash
  cd path\to\your\project
  ```

* Create a virtual environment:

  ```bash
  python -m venv venv
  ```

* Activate it:

  ```bash
  venv\Scripts\activate
  ```

* Your prompt will change to show `(venv)` indicating the virtual environment is active.

---

### 8. Install Python packages with pip

* While the venv is active:

  ```bash
  pip install flask
  ```

---

### 9. Use Git commands in CMD

* You can now run all Git commands like:

  ```bash
  git clone <repo_url>
  git add .
  git commit -m "message"
  git push
  ```

---

# Summary

* No Git Bash or Ubuntu app needed.
* Use Windows Command Prompt with Git installed and configured to be on PATH.
* Use built-in Windows OpenSSH client for SSH access.
* Python and pip work natively in CMD.
* Virtual environments activated via `venv\Scripts\activate`.


