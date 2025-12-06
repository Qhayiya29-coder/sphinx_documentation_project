# Maths Package Documentation Project

This project demonstrates comprehensive Python documentation using Sphinx, following best practices for both internal and external documentation.

## Project Description

The Maths package is a simple Python library containing basic mathematical operations:
- **Addition**: Add two numbers
- **Subtraction**: Subtract two numbers
- **Multiplication**: Multiply two numbers
- **Division**: Divide two numbers

This project serves as a practical example of setting up and maintaining professional documentation using Sphinx with the Read the Docs theme.

## Project Structure

```
sphinx_maths/
├── maths/              # Python package containing mathematical functions
│   ├── __init__.py
│   ├── add.py          # Addition function
│   ├── subtract.py     # Subtraction function
│   ├── multiply.py     # Multiplication function
│   └── divide.py       # Division function
├── docs/               # Sphinx documentation source files
│   ├── conf.py         # Sphinx configuration
│   ├── index.rst       # Main documentation index
│   ├── modules.rst      # Auto-generated modules documentation
│   ├── maths.rst       # Auto-generated package documentation
│   ├── _build/         # Generated HTML documentation (build output)
│   └── Makefile        # Build commands (Unix/Linux)
│   └── make.bat        # Build commands (Windows)
├── venv/               # Virtual environment (not tracked in git)
├── requirements.txt    # Python dependencies
└── README.md           # This file
```

## Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

## Virtual Environment Setup

### Creating the Virtual Environment

Navigate to the `sphinx_maths` directory and create a virtual environment:

```bash
cd sphinx_maths
python -m venv venv
```

### Activating the Virtual Environment

**On Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**On Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**On Linux/macOS:**
```bash
source venv/bin/activate
```

When activated, you should see `(venv)` at the beginning of your command prompt.

### Deactivating the Virtual Environment

Simply run:
```bash
deactivate
```

## Installing Dependencies

Once the virtual environment is activated, install all required packages from `requirements.txt`:

```bash
pip install -r requirements.txt
```

Or install the core dependencies manually:
```bash
pip install -U sphinx
pip install sphinx-rtd-theme
```

## Generating Documentation

### Initial Setup (Already Completed)

The Sphinx documentation has been initialized with the following configuration:
- Project name: "Maths"
- Release version: "00.00.01"
- Theme: Read the Docs (sphinx_rtd_theme)
- Extensions: autodoc, viewcode, napoleon

### Regenerating Documentation

To regenerate the documentation after making changes:

1. **Navigate to the docs directory:**
   ```bash
   cd docs
   ```

2. **Clean previous build (optional but recommended):**
   ```bash
   # On Windows
   make.bat clean
   
   # On Linux/macOS
   make clean
   ```

3. **Generate HTML documentation:**
   ```bash
   # On Windows
   make.bat html
   
   # On Linux/macOS
   make html
   ```

4. **The generated HTML files will be in `docs/_build/html/`**

### Updating Module Documentation

If you add new modules or modify existing ones, regenerate the API documentation:

```bash
# From the sphinx_maths directory (parent of docs)
sphinx-apidoc -o docs maths/
```

Then rebuild the HTML documentation as described above.

## Viewing the Documentation

After generating the documentation, open the main index page in your web browser:

**On Windows:**
```powershell
start docs\_build\html\index.html
```

**On Linux:**
```bash
xdg-open docs/_build/html/index.html
```

**On macOS:**
```bash
open docs/_build/html/index.html
```

Or simply navigate to `docs/_build/html/index.html` in your file browser and open it.

## Documentation Standards

This project follows Sphinx reStructuredText (RST) format for docstrings:

- **Summary line**: Brief description of the function
- **:param [type] [name]**: Parameter description with type
- **:returns**: Return value description
- **:rtype**: Return type specification
- **:raises**: Exception documentation (where applicable)

Example docstring format:
```python
def function_name(param1, param2):
    """Brief description of what the function does

        :param int param1: Description of parameter 1
        :param int param2: Description of parameter 2

        :returns: Description of return value

        :rtype: int
    """
    # Function implementation
```

## Code Quality

All code follows:
- **PEP 8** style guidelines
- Descriptive variable names
- Comprehensive docstrings
- Proper error handling documentation

## Troubleshooting

### Issue: Virtual environment activation fails on Windows PowerShell

**Solution:** If you get an execution policy error, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Issue: sphinx-apidoc command not found

**Solution:** Ensure the virtual environment is activated and Sphinx is installed:
```bash
pip install -U sphinx
```

### Issue: Documentation not updating after changes

**Solution:** 
1. Clean the build: `make.bat clean` (Windows) or `make clean` (Linux/macOS)
2. Regenerate with `sphinx-apidoc -o docs maths/`
3. Rebuild HTML: `make.bat html` or `make html`

## Additional Resources

- [Sphinx Documentation](https://www.sphinx-doc.org/)
- [Read the Docs Theme](https://sphinx-rtd-theme.readthedocs.io/)
- [reStructuredText Primer](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html)
- [PEP 8 Style Guide](https://pep8.org/)

## License

This project is for educational and demonstration purposes.

---

**Remember:** Code as if whoever maintains your program is a violent psychopath who knows where you live. Write clear, comprehensive documentation!

