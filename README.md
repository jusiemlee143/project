A Python-based laboratory system using computer vision, MediaPipe, Pygame, and OpenGL.

## Requirements

Before running the project, make sure the computer has:

* Windows 10/11
* Python 3.11 (64-bit)
* Git
* A working webcam/camera

---

## Installation

### 1. Clone the Repository

Open **PowerShell** or **Command Prompt** and run:

```powershell
git clone YOUR_REPOSITORY_URL
```

Replace `YOUR_REPOSITORY_URL` with the URL of this repository.

For example:

```powershell
git clone https://github.com/username/Lab-System.git
```

### 2. Open the Project Folder

```powershell
cd Lab-System
```

If `project.py` is inside the `project` folder:

```powershell
cd project
```

You should be in the folder containing `project.py` and `requirements.txt`.

---

## 3. Check Python Version

This project requires **Python 3.11**.

Run:

```powershell
py -3.11 --version
```

Expected output:

```text
Python 3.11.x
```

If Python 3.11 is not installed, download and install it from:

https://www.python.org/downloads/

---

## 4. Create a Virtual Environment

Create a new virtual environment using Python 3.11:

```powershell
py -3.11 -m venv .venv
```

The `.venv` folder is created locally on your computer and is **not included in the repository**.

---

## 5. Activate the Virtual Environment

Run:

```powershell
.\.venv\Scripts\Activate.ps1
```

After activation, your terminal should look similar to:

```text
(.venv) PS D:\...\Lab-System>
```

---

## 6. Verify Python Version

Make sure the virtual environment is using Python 3.11:

```powershell
python --version
```

Expected:

```text
Python 3.11.x
```

---

## 7. Install Project Dependencies

Install all required Python packages using the included `requirements.txt`:

```powershell
python -m pip install -r requirements.txt
```

This will install the required dependencies automatically.

---

## 8. Run the Project

After all dependencies have been installed, run:

```powershell
python project.py
```

The application should now start.

---

# Running the Project Again

After closing the terminal, you do **not** need to recreate the virtual environment.

Open PowerShell and navigate to the project:

```powershell
cd Lab-System
```

If necessary:

```powershell
cd project
```

Activate the existing virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Then run:

```powershell
python project.py
```

---

# Complete Setup Commands

If Python 3.11 is already installed, the complete setup can be done with:

```powershell
git clone YOUR_REPOSITORY_URL
cd Lab-System
cd project
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python project.py
```

> **Note:** Remove `cd project` if `project.py` is located directly in the `Lab-System` folder.

---

# Troubleshooting

## Python 3.11 is not found

If this command:

```powershell
py -3.11 --version
```

returns an error, install Python 3.11 (64-bit) and try again.

You can check all installed Python versions with:

```powershell
py --list
```

---

## PowerShell Does Not Allow Virtual Environment Activation

If you receive an error related to script execution when running:

```powershell
.\.venv\Scripts\Activate.ps1
```

run PowerShell as your normal user and execute:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate the environment again:

```powershell
.\.venv\Scripts\Activate.ps1
```

---

## Missing Python Module

If you see:

```text
ModuleNotFoundError: No module named 'something'
```

make sure the virtual environment is activated:

```powershell
.\.venv\Scripts\Activate.ps1
```

Then reinstall the dependencies:

```powershell
python -m pip install -r requirements.txt
```

---

## Camera Is Not Working

Make sure:

1. The webcam is connected.
2. No other application is currently using the camera.
3. Windows Camera permissions are enabled.
4. The correct camera is selected if the computer has multiple cameras.

---

# Project Dependencies

The project uses Python packages listed in `requirements.txt`.

Important dependencies include:

* OpenCV
* MediaPipe
* Pygame
* PyOpenGL
* PyOpenGL Accelerate

The dependencies should be installed using:

```powershell
python -m pip install -r requirements.txt
```

Do **not** manually install different versions unless instructed by the project developer.

---

# Virtual Environment

The `.venv` folder is intentionally **not included in the Git repository**.

Each user should create their own virtual environment:

```powershell
py -3.11 -m venv .venv
```

This keeps the repository clean and prevents machine-specific Python files from being uploaded.

---

# Quick Start

```powershell
git clone YOUR_REPOSITORY_URL
cd project
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python project.py
```

**The application is now ready to run.**
