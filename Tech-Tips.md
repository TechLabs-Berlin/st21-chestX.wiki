# ChestX Tech Tips

Here you can find a collection of all tips and tricks we talked about in our meetings or found during development of the project. <br>Feel free to add your own digested tech tips below.

## From Jupyter to Python
How to export a Jupyter notebook into a Python script:
1. Tidy up the notebook so it only contains the code that is required. This means removing cells which print out lots of data or produce plots (unless plots are an output of the notebook). 
2. Export the notebook as Python file. From `File` -> `Export Notebook As…` in the Jupyter Lab menu select `Export Notebook to Executable Script`. This will give you a Python script to download.
![Image1: Export to Python script in Jupyter Lab](https://github.com/TechLabs-Berlin/st21-chestX/raw/main/data-science/jupyter_export.png "Export Notebook As... in Jupyter Lab"){:width="300px"}

3. Save the script to the same directory as the notebook and either open a terminal / command prompt and navigate to this directory or select `File` -> `New` -> `Terminal` in Jupter Lab to open a terminal within your browser you can run the script using `python your_script.py` 
3. Now look at the code. Open the script in your IDE or Texteditor to check for completeness.
4. Please, consider writing related functionality into a Python function, so the code is reusable, and once you are at it add a short documentation in doc-strings to the class or function you just created in your Python script.
5. Make your code directly executable for other users. Meaning, please put every code that is not already in a function into a `main()` function and add the `__name__ = "__main__"` construct --> [read more about it here](https://docs.python.org/3/library/__main__.html) to make the script executable.
