# Quick_setup

A small, practical checklist for starting a new Python coding project fast—without fighting your interpreter, virtual environment, or imports.

## What this repo is for

Most “it doesn’t run” problems at the start of a project come from:

1. Using the wrong Python interpreter
2. Installing packages outside your project environment
3. VS Code (or your terminal) pointing at a different interpreter than you think

This README is a quick setup playbook to get you to:

- a known Python version
- an isolated virtual environment
- dependencies installed into that environment
- your editor using the same interpreter

---

## 1) Verify Python is installed (and which one)

### Windows (PowerShell)

```powershell
py -0p
py -3 --version
```

- `py -0p` lists all Python installs the Windows Python Launcher can see.
- Prefer using `py -3.x` to target a specific version.

### macOS / Linux (bash/zsh)

```bash
python3 --version
which python3
```

If `python3` is not found:

- macOS: consider installing via Homebrew (`brew install python`)
- Ubuntu/Debian: `sudo apt-get install python3 python3-venv`

---

## 2) Create a virtual environment (venv)

Create a venv inside your project folder.

### Windows

```powershell
py -3 -m venv .venv
```

### macOS / Linux

```bash
python3 -m venv .venv
```

**Recommended name:** `.venv` (common convention, works well with VS Code).

---

## 3) Activate the virtual environment

### Windows (PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

If you get an execution policy error, you can allow scripts for your user:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Windows (cmd.exe)

```bat
.venv\Scripts\activate.bat
```

### macOS / Linux

```bash
source .venv/bin/activate
```

### Confirm activation worked

```bash
python --version
python -c "import sys; print(sys.executable)"
```

The printed path should point inside `.venv`.

---

## 4) Install packages correctly (inside the venv)

### If you get: `No module named pip`

This means the interpreter you’re using doesn’t currently have `pip` available.

Try these in order **inside your activated venv**:

1) **Bootstrap pip (recommended):**

```bash
python -m ensurepip --upgrade
```

2) **Then upgrade pip:**

```bash
python -m pip install --upgrade pip
```

If `ensurepip` is missing:

- **Ubuntu/Debian:**
  ```bash
  sudo apt-get update
  sudo apt-get install python3-pip python3-venv
  ```
- **Windows:** re-run the Python installer and make sure “pip” is selected (and optionally “Add Python to PATH”).

### Always upgrade pip first

```bash
python -m pip install --upgrade pip
```

### Install dependencies

If you have a `requirements.txt`:

```bash
pip install -r requirements.txt
```

If you don’t yet, install what you need and freeze it:

```bash
pip install requests
pip freeze > requirements.txt
```

---

## 5) Make sure VS Code uses the right interpreter

1. Open the project folder in VS Code
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P`)
3. Run: **Python: Select Interpreter**
4. Choose the interpreter that points to:
   - `.venv\Scripts\python.exe` (Windows)
   - `.venv/bin/python` (macOS/Linux)

**Tip:** If you create `.venv` at the project root, VS Code usually auto-detects it.

---

## 6) Common problems (and quick fixes)

### “ModuleNotFoundError: …”

Most likely:

- you didn’t activate the venv, **or**
- you installed the package with a different interpreter

Fix:

```bash
# activate your venv, then:
python -m pip install <package>
python -c "import <package>; print(<package>.__version__)"
```

### “pip installed but import still fails”

Check that `pip` belongs to the same Python you run:

```bash
which python
which pip
python -m pip --version
```

On Windows:

```powershell
where python
where pip
python -m pip --version
```

### You have multiple Python versions

Be explicit:

- Windows: `py -3.12 -m venv .venv`
- macOS/Linux: `python3.12 -m venv .venv`

---

## 7) Suggested project structure (minimal)

```
my_project/
  .venv/
  src/
    main.py
  requirements.txt
  README.md
```

---

## 8) (Optional) Add a .gitignore

At minimum, ignore your virtual environment and caches:

```
.venv/
__pycache__/
*.pyc
.ipynb_checkpoints/
```

---

## Quick start (copy/paste)

### Windows (PowerShell)

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```
