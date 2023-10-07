Since V1.0.0-beta2 GalaxySlicer supports Python. This allows an easy use of Python without having a Python installation installed on the computer. This article explains how to specify a Python post processor to use it smoothly in GalaxySlicer.

## Usage

GalaxySlicer offers different forms of specifying a Python postprocessor.

> Filepath

If you just specify the path of your Python script, then GalaxySlicer itself will determine everything needed to run a Python script

Example: `/path/to/python_file.py` or `\path\to\python_file.py`.

> Python command with filepath

If you specify a Python command with the path of the script, GalaxySlicer will use your Python installation from your computer when yours is installed.

Example: `python3 /path/to/python_file.py`

> Python.exe with Filepath

If you specify the path of the Python exe with a path to a Python script, then your computer's Python installation will be used.

Example: `/path/to/python.exe "/path/to/python_file.py"`