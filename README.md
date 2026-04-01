# Tokenix - Lexical, Syntax, and Semantic Analysis Tool

Tokenix is an educational web app that analyzes a simplified subset of C code and visualizes the three core compiler frontend stages:

1. Lexical Analysis
2. Syntax Analysis
3. Semantic Analysis

## Project Structure

- app.py - Flask backend
- lexer.py - Lexical analyzer
- parser.py - Recursive descent parser + parse tree generation
- semantic.py - Semantic checks
- templates/index.html - Single-page frontend (HTML, CSS, JS inline)
- requirements.txt - Python dependencies

## Supported C Subset

Tokenix intentionally supports only this beginner-friendly subset:

- Variable declarations: int x; float y;
- Assignments: x = 5; y = x + 2.0;
- Arithmetic: +, -, \*, /
- Comparison operators: ==, !=, <, >, <=, >=
- if (...) { ... }
- if (...) { ... } else { ... }
- Integer and float literals
- Identifiers

## Backend API

### POST /analyze

Request JSON:

```json
{
  "code": "int x;\nx = 5;"
}
```

Response JSON shape:

```json
{
  "lexical": [{ "token": "int", "type": "KEYWORD", "line": 1 }],
  "syntax": {
    "tree": {
      "name": "Program",
      "children": []
    }
  },
  "semantic": [
    { "check": "Undeclared Variable", "status": "PASS", "detail": "..." }
  ],
  "error": null
}
```

## Setup and Startup (Windows)

Open PowerShell in the project folder, then run:

```powershell
# 1) Create venv (skip if .venv already exists)
python -m venv .venv

# 2) Install dependencies into the venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

# 3) Start the Flask app
.\.venv\Scripts\python.exe app.py
```

Then open this URL in your browser:

http://127.0.0.1:5000

## If python app.py fails

If you run python app.py and get import errors for Flask or flask_cors, you are likely using a different Python interpreter than the virtual environment.

Use this command instead:

```powershell
.\.venv\Scripts\python.exe app.py
```

## Quick Usage

1. Paste or edit code in the left editor.
2. Click Analyze.
3. Navigate steps with the top tabs or Prev/Next buttons:
   - Step 1: Tokens table
   - Step 2: Parse tree visualization
   - Step 3: Semantic checks summary
