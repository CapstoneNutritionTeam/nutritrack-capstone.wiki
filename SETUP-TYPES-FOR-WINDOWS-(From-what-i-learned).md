# Your 3 Main Workflow Options for Development Setup

For our capstone project, here are the main ways teammates can set up their development environment on Windows. Each has tradeoffs in simplicity, compatibility, and power.

---

## 1) Windows CMD + Git + Python venv (No Linux subsystem)

- Use Windows Command Prompt or PowerShell  
- Git installed on Windows (not Git Bash)  
- OpenSSH client enabled on Windows  
- Python + `venv` installed natively on Windows  
- Manage virtual environments, Git commits, pushes, etc. all from Windows CMD or PowerShell

### Pros
- Simple setup for Windows-only users  
- No extra layers or subsystems to manage  
- Good if your team mostly uses Windows tools

### Cons
- Some Linux commands or scripts won’t work  
- Inconsistent with typical Linux production environments  
- Navigating complex Linux-based tools can be tricky or unavailable

---

## 2) Dev Container extension in VS Code

- Open project folder inside VS Code **Dev Container**  
- Container runs lightweight isolated Linux environment (Docker-based)  
- Inside container: Linux shell, Git, Python, dependencies preinstalled  
- All commands, venv activation, Git commits/pushes happen inside container  
- No Linux subsystem needed locally, just Docker Desktop

### Pros
- Fully isolated, consistent Linux environment for development  
- Easy onboarding: just clone repo + open in VS Code  
- Matches production environment closely  
- No WSL2 or extra Linux setup required on host

### Cons
- Requires Docker Desktop (which can have its own quirks)  
- Need to maintain Dockerfile and `.devcontainer.json` configs  
- Performance depends on Docker on Windows setup  
- Might be overkill for very simple projects or Windows-only teams

---

## 3) WSL2 + Ubuntu + native Docker in WSL2

- Install WSL2 on Windows + Ubuntu distro  
- Docker Desktop configured to use WSL2 backend  
- Work inside Ubuntu shell (via Windows Terminal or VS Code Remote - WSL)  
- Use Ubuntu native Linux tools, Python, Git, venv inside WSL2  
- Can also open VS Code with Remote - WSL extension for seamless editing

### Pros
- True Linux kernel environment, full Linux compatibility  
- Docker runs natively inside Linux subsystem (fast and reliable)  
- Best match for Linux-based production environment  
- Full Linux shell, scripting, and native tooling available

### Cons
- More complex initial setup and configuration  
- Requires learning Linux shell and managing two environments  
- Some file system quirks and occasional Docker/WSL glitches  
- Might be overkill for small projects or Windows-only teams


