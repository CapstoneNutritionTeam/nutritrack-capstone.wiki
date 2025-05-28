
Certainly! Here’s your complete `.md` guide with the **NOTE** section added at the end, explaining the unreliability of Docker Desktop and how to use Docker CLI from PowerShell instead.

---

# Capstone Project Setup Guide

This guide documents my entire setup process for the capstone project environment on Windows using WSL, Ubuntu, Docker, and Visual Studio Code.

---

## 1. Install WSL (Windows Subsystem for Linux) and Ubuntu

**Goal:** Enable a Linux environment inside Windows for better terminal and development tool support.

```powershell
# Open PowerShell as Administrator and run:
wsl --install

# This installs WSL 2 and the default Linux distro (usually Ubuntu).
# If you already have WSL installed, upgrade to WSL 2:
wsl --set-default-version 2

# To install Ubuntu manually if needed:
wsl --install -d Ubuntu

# After install, open Ubuntu app from start menu and complete initial setup (username, password).
```

---

## 2. Setup SSH to GitHub inside Ubuntu WSL

**Goal:** Configure SSH keys for GitHub access from inside the Linux environment.

```bash
# Generate SSH key (if you don't have one):
ssh-keygen -t ed25519 -C "your_email@example.com"
# Or use RSA if ed25519 is not supported:
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Start ssh-agent and add your key:
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Display the public key:
cat ~/.ssh/id_ed25519.pub
# Copy this output and add it to your GitHub SSH keys under Settings > SSH and GPG keys.

# Test connection:
ssh -T git@github.com
```

---

## 3. Install Docker Desktop on Windows and enable WSL integration

**Goal:** Use Docker inside WSL for containerized development.

* Download and install Docker Desktop from [[Docker.com](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop)
* Open Docker Desktop settings:

  * Under **General**, check **"Use the WSL 2 based engine"**
  * Under **Resources > WSL Integration**, enable integration for your Ubuntu distro.

**Why is this beneficial?**

> Enabling WSL integration allows Docker commands to run natively inside your Ubuntu environment, improving performance and seamless workflow. You can manage containers and images directly from WSL without needing a Windows terminal or switching environments.

---

## 4. Verify Docker and Ubuntu services are running

```powershell
# Check if WSL and Docker Desktop are running:
wsl -l -v

# Inside Ubuntu WSL:
docker version
docker info

# If Docker or WSL not running, start services manually:
# Open 'services.msc' (Windows Services)
# Look for "LxssManager" (WSL service) and "Docker Desktop Service" and start/restart if needed.
```

---

## 5. Install Visual Studio Code and the "Remote Development" extension

**Goal:** Use VS Code to work directly inside the Ubuntu environment or in a dev container.

* Download VS Code: [https://code.visualstudio.com/](https://code.visualstudio.com/)
* Open VS Code and go to Extensions (`Ctrl+Shift+X`)
* Search for **"Remote Development"** by Microsoft and install it.

**Why for this project?**

> This extension allows you to connect VS Code directly into WSL or a Docker dev container, so your editor runs in the same environment as your project dependencies. It eliminates issues with differing environments and makes debugging, terminal use, and dependency management much smoother.

---

## 6. Setup two development environment options: `venv` or Dev Container

### Option 1: Python Virtual Environment (`venv`)

Inside your Ubuntu terminal:

```bash
# Navigate to your project folder:
cd /path/to/project

# Create virtual environment:
python3 -m venv venv

# Activate the virtual environment:
source venv/bin/activate

# Install dependencies (example):
pip install -r requirements.txt
```

### Option 2: Dev Container (recommended)

* The project includes a `.devcontainer` folder with configuration.
* Use the VS Code **Remote - Containers** extension to open the folder inside the container.
* This will automatically install and configure all dependencies inside the container environment.

---

## 7. Connect VS Code to WSL

**Commands and tips:**

* Open VS Code.
* Press `Ctrl+Shift+P` to open Command Palette.
* Type and select: **"Remote-WSL: New Window"** or **"Remote-WSL: Reopen Folder in WSL"**

> This might take some time on the first connection as it installs VS Code server in WSL.

**If it takes too long:**

* Close VS Code.
* Open `services.msc`.
* Restart the **LxssManager** service.
* Restart your Windows machine.
* Try again.

---

## 8. Troubleshooting tips

* If you encounter other issues with WSL or Docker, you may need to research solutions based on specific error messages.
* The community and official docs for WSL, Docker, and VS Code are good resources.

---

## 9. Using the dev container feature

* Since `.devcontainer` is part of the project’s feature branch, you can always use it for an instant ready-to-go environment.
* If for some reason you don’t want to use dev containers, you can manually install packages in your Ubuntu `venv` environment as described.

---

## Summary of Key Commands

```bash
# WSL installation check
wsl --list --verbose

# Start ssh-agent and add keys
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Docker check inside WSL
docker version
docker info

# VS Code remote to WSL
# Use Command Palette -> "Remote-WSL: New Window"

# Python venv setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

## NOTE: Docker Desktop Reliability and Using Docker CLI from PowerShell

**Docker Desktop on Windows is known to be somewhat unreliable and resource-heavy for several reasons:**

* It runs multiple background services that can conflict with Windows updates or other system processes.
* Sometimes its WSL 2 backend or GUI interface hangs, causing Docker commands to fail or be slow.
* Updates to Docker Desktop can introduce regressions or bugs that break integrations.
* The Docker Desktop GUI is an additional layer that adds overhead and complexity.

**Because of these issues, many developers prefer using Docker directly from the command line**, especially via PowerShell or WSL terminals, for more control and stability.

### How to use Docker CLI from PowerShell (without relying on the Docker Desktop GUI):

1. **Open PowerShell as Administrator.**

2. Run Docker commands directly, for example:

```powershell
# Check Docker version and info:
docker version
docker info

# List running containers:
docker ps

# Run a container (example: nginx):
docker run -d -p 8080:80 nginx

# Stop a container:
docker stop <container_id>

# Remove a container:
docker rm <container_id>

# List images:
docker images

# Remove an image:
docker rmi <image_id>
```

3. If Docker is not responding, you can restart the Docker Desktop service via PowerShell:

```powershell
Restart-Service -Name "com.docker.service"
```

or restart from services.msc.

