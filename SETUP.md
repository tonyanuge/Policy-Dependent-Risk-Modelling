# Project setup

## Python environment

Open PowerShell in the `Policy-Dependent-Risk-Modelling` folder. Check that Python and Git are installed:

```powershell
py -0p
git --version
```

Create and activate a Python 3.11 virtual environment to keep project libraries separate from other projects.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Check the Python version and confirm that Python is running from the `.venv` folder.

```powershell
python --version
python -c "import sys; print(sys.executable)"
python -m pip install --upgrade pip
```

Python 3.11 is the planned version. Libraries will be installed as needed.

## Git setup

Create an empty private repository on GitHub named `Policy-Dependent-Risk-Modelling`.

Run the following commands if Git has not already been set up locally:

```powershell
git init -b main
git remote add origin https://github.com/REPO NAME.git
git remote -v
git ls-remote origin
```

Before adding files, check that `.gitignore` excludes the virtual environment, raw and processed datasets, generated datasets, database files and credentials. Keep the dataset references and project documentation in Git.

```powershell
git status --ignored --short
git add .
git status
git diff --cached --name-only
```

Review the staged files before committing. If the remote repository already contains commits, check its history before pushing.

```powershell
git commit -m "Initial project structure"
git push -u origin main
git status
```

## Working on the project

Activate the environment each time a new PowerShell session is opened in the project folder.

```powershell
.\.venv\Scripts\Activate.ps1
```

Use `deactivate` when finished.
