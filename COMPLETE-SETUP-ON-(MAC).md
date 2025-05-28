
# Capstone Project Setup Guide for Mac

This guide documents the setup process for the capstone project environment on macOS using native terminal, Docker, and Visual Studio Code.

---

## 1. Verify macOS Terminal and Install Homebrew

**Goal:** Use the built-in terminal and install Homebrew to manage packages.

```bash
# Open Terminal app (found in Applications > Utilities)

# Check if Homebrew is installed:
brew --version

# If not installed, install Homebrew:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## 2. Setup SSH to GitHub

**Goal:** Configure SSH keys for GitHub access from macOS terminal.

```bash
# Check for existing SSH keys:
ls -al ~/.ssh

# Generate SSH key if you don't have one:
ssh-keygen -t ed25519 -C "your_email@example.com"
# Or RSA if needed:
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Start ssh-agent:
eval "$(ssh-agent -s)"

# Add SSH private key to ssh-agent:
ssh-add ~/.ssh/id_ed25519

# Copy the public key to clipboard (macOS specific):
pbcopy < ~/.ssh/id_ed25519.pub

# Add the key to GitHub (Settings > SSH and GPG keys)

# Test the connection:
ssh -T git@github.com
```

---

## 3. Install Docker for Mac

**Goal:** Use Docker for containerized development.

* Download and install Docker Desktop for Mac from [[docker.com](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop)
* Follow the installation instructions and launch Docker Desktop.
* Docker Desktop uses macOS HyperKit for lightweight VM.

**Why is this beneficial?**

> Docker Desktop provides a native Docker experience on Mac and manages Linux containers inside a lightweight VM seamlessly integrated with macOS.

---

## 4. Verify Docker is Running

```bash
# Check Docker version:
docker version

# Check Docker info:
docker info

# Run a test container:
docker run hello-world
```

---

## 5. Install Visual Studio Code and the "Remote Development" extension

* Download VS Code: [https://code.visualstudio.com/](https://code.visualstudio.com/)
* Open VS Code and go to Extensions (`Cmd+Shift+X`)
* Search for **"Remote Development"** by Microsoft and install it.

**Why for this project?**

> Allows connecting to remote environments, including containers, and keeps your dev environment consistent.

---

## 6. Setup two development environment options: venv or Dev Container

### Option 1: Python Virtual Environment (`venv`)

```bash
# Navigate to your project directory
cd /path/to/project

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Option 2: Dev Container (recommended)

* Use the `.devcontainer` folder with VS Code **Remote - Containers** extension.
* Open the folder inside the dev container for consistent environment.

---

## 7. Connect VS Code to the Terminal or Dev Container

* Use **Remote - Containers** to open your project inside the container.
* Or work directly in the macOS terminal.

---

## 8. Restarting Services on macOS

Sometimes you need to restart key services like Docker or SSH during setup or troubleshooting.

### Restart Docker Desktop

Docker Desktop is an app, so restart it like any other macOS application.

**Using the GUI:**

1. Click the Docker whale icon in the menu bar.
2. Choose **Quit Docker Desktop**.
3. Relaunch Docker Desktop from Applications or Spotlight.

**Using Terminal:**

```bash
# Quit Docker Desktop
osascript -e 'quit app "Docker"'

# Or force kill it
pkill Docker

# Start Docker Desktop again
open -a Docker
```

---

### Restart SSH Service

```bash
# Restart SSH daemon (requires admin password)
sudo launchctl kickstart -k system/com.openssh.sshd
```

---

### Restart Homebrew Services

For other services installed via Homebrew (like PostgreSQL, Redis):

```bash
brew services restart <service_name>
# Example:
brew services restart postgresql
```

---

## 9. Troubleshooting Tips

* Restart Docker Desktop or VS Code if you experience issues.
* Use official docs and forums for specific errors.

---

## 10. Summary of Key Commands

```bash
# SSH setup
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub

# Docker checks
docker version
docker info
docker run hello-world

# Python venv setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Restart Docker (terminal)
osascript -e 'quit app "Docker"'
pkill Docker
open -a Docker

# Restart SSH
sudo launchctl kickstart -k system/com.openssh.sshd

# Restart Homebrew service
brew services restart <service_name>
```

---

If you want me to help generate a Windows vs. Mac comparison section or more troubleshooting tips, just ask!Absolutely! Here's the updated `.md` guide for Mac users with the **Restart Services** section included:

---

# Capstone Project Setup Guide for Mac

This guide documents the setup process for the capstone project environment on macOS using native terminal, Docker, and Visual Studio Code.

---

## 1. Verify macOS Terminal and Install Homebrew

**Goal:** Use the built-in terminal and install Homebrew to manage packages.

```bash
# Open Terminal app (found in Applications > Utilities)

# Check if Homebrew is installed:
brew --version

# If not installed, install Homebrew:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## 2. Setup SSH to GitHub

**Goal:** Configure SSH keys for GitHub access from macOS terminal.

```bash
# Check for existing SSH keys:
ls -al ~/.ssh

# Generate SSH key if you don't have one:
ssh-keygen -t ed25519 -C "your_email@example.com"
# Or RSA if needed:
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Start ssh-agent:
eval "$(ssh-agent -s)"

# Add SSH private key to ssh-agent:
ssh-add ~/.ssh/id_ed25519

# Copy the public key to clipboard (macOS specific):
pbcopy < ~/.ssh/id_ed25519.pub

# Add the key to GitHub (Settings > SSH and GPG keys)

# Test the connection:
ssh -T git@github.com
```

---

## 3. Install Docker for Mac

**Goal:** Use Docker for containerized development.

* Download and install Docker Desktop for Mac from [[docker.com](https://www.docker.com/products/docker-desktop)](https://www.docker.com/products/docker-desktop)
* Follow the installation instructions and launch Docker Desktop.
* Docker Desktop uses macOS HyperKit for lightweight VM.

**Why is this beneficial?**

> Docker Desktop provides a native Docker experience on Mac and manages Linux containers inside a lightweight VM seamlessly integrated with macOS.

---

## 4. Verify Docker is Running

```bash
# Check Docker version:
docker version

# Check Docker info:
docker info

# Run a test container:
docker run hello-world
```

---

## 5. Install Visual Studio Code and the "Remote Development" extension

* Download VS Code: [https://code.visualstudio.com/](https://code.visualstudio.com/)
* Open VS Code and go to Extensions (`Cmd+Shift+X`)
* Search for **"Remote Development"** by Microsoft and install it.

**Why for this project?**

> Allows connecting to remote environments, including containers, and keeps your dev environment consistent.

---

## 6. Setup two development environment options: venv or Dev Container

### Option 1: Python Virtual Environment (`venv`)

```bash
# Navigate to your project directory
cd /path/to/project

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Option 2: Dev Container (recommended)

* Use the `.devcontainer` folder with VS Code **Remote - Containers** extension.
* Open the folder inside the dev container for consistent environment.

---

## 7. Connect VS Code to the Terminal or Dev Container

* Use **Remote - Containers** to open your project inside the container.
* Or work directly in the macOS terminal.

---

## 8. Restarting Services on macOS

Sometimes you need to restart key services like Docker or SSH during setup or troubleshooting.

### Restart Docker Desktop

Docker Desktop is an app, so restart it like any other macOS application.

**Using the GUI:**

1. Click the Docker whale icon in the menu bar.
2. Choose **Quit Docker Desktop**.
3. Relaunch Docker Desktop from Applications or Spotlight.

**Using Terminal:**

```bash
# Quit Docker Desktop
osascript -e 'quit app "Docker"'

# Or force kill it
pkill Docker

# Start Docker Desktop again
open -a Docker
```

---

### Restart SSH Service

```bash
# Restart SSH daemon (requires admin password)
sudo launchctl kickstart -k system/com.openssh.sshd
```

---

### Restart Homebrew Services

For other services installed via Homebrew (like PostgreSQL, Redis):

```bash
brew services restart <service_name>
# Example:
brew services restart postgresql
```

---

## 9. Troubleshooting Tips

* Restart Docker Desktop or VS Code if you experience issues.
* Use official docs and forums for specific errors.

---

## 10. Summary of Key Commands

```bash
# SSH setup
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
pbcopy < ~/.ssh/id_ed25519.pub

# Docker checks
docker version
docker info
docker run hello-world

# Python venv setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Restart Docker (terminal)
osascript -e 'quit app "Docker"'
pkill Docker
open -a Docker

# Restart SSH
sudo launchctl kickstart -k system/com.openssh.sshd

# Restart Homebrew service
brew services restart <service_name>
```

---

If you want me to help generate a Windows vs. Mac comparison section or more troubleshooting tips, just ask!