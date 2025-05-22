# 🧩 Capstone Project: DevOps, CI/CD, and Project Setup Summary

## 📦 DevOps Approach

- Use **GitHub** as the idea repository and version control system.
- Backend will be developed using **Flask (Python)**.
- Project will integrate with an **external API** for nutrition data or related services.
- Each project branch includes a **`.devcontainer/`** setup that defines a reproducible container-based development environment using **Visual Studio Code Dev Containers**.
- This setup leverages **Docker** under the hood, so each teammate must have **Docker installed locally** for the Dev Container to work.
- This ensures a consistent development environment across all contributors, reducing setup time and dependency conflicts.
- If a teammate is unable to run containers, they can fall back on using Python's **`venv`** (virtual environment) to isolate dependencies locally.

## ⚙️ CI/CD Pipeline Plan

- Use **GitHub Actions** to automate continuous integration and testing workflows.
- Integrate **Pytest** to automatically run unit tests on every push and pull request.
- This ensures code reliability and prevents bugs from being merged into the main branch.
- CI can be expanded to include:
  - Code formatting checks using tools like **black** or **flake8**.
  - Security analysis using tools like **bandit**.
  - Test coverage reporting using **pytest-cov** or **coverage.py**.

## 📋 Documentation & Project Management

- Use **Trello** to manage project tasks using Agile Scrum principles:
  - Organize work into columns (**To Do**, **In Progress**, **Done**).
  - Create and track **user stories** with estimated story points.
  - Assign tasks to specific team members per sprint.
- Use **GitHub Wiki** to document:
  - Major feature additions and updates.
  - Technical architecture and API usage.
  - Team decisions, sprint notes, and progress tracking.
