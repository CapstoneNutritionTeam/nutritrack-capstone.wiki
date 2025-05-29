Here is the content converted to a clean Markdown (`.md`) file format for you:

````markdown
# Windows Native Development Setup (No Git Bash)

---

### 1. Install Git for Windows (without using Git Bash)

- Download Git installer here:  
  [https://git-scm.com/downloads/win#:~:text=Git%20for%20Windows/x64%20Setup.]
- Run the installer.
- **Important:**  
  During installation, when prompted for the PATH environment, **choose “Git from the command line and also from 3rd-party software”**.  
  This lets you run `git` from **Windows CMD or PowerShell** without Git Bash.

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

* Download Python from: [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)
* Run the installer.
* Make sure to check **“Add Python to PATH”** during installation.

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


