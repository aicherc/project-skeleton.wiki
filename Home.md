Welcome to the python-skeleton wiki!

Table of Contents:

* *Python Development*
    * [Setting Up a Conda Virtual Environment](Setting-Up-a-Conda-Virtual-Environment) 
    * [Developing a Python module with `setup.py`](Python-Module-Development#setting-up-a-python-module-for-development)
    * [Testing the Python module with `unittest`](Python-Module-Development#testing-a-python-module)
    * [Profiling the Python module](Python-Module-Development#profiling-a-python-module)
    * [Documenting Python Files with `sphinx`](Documenting-Python-Module)
* *C++ Development*
    * [C++ integration with Cythonize](Interfacing-with-Cpp#using-cython-to-connect-cpp-to-python)
    * [Building C++ Files with `cmake`](Interfacing-with-Cpp#building-cpp)
    * [Testing C++ Files with `CXX_TEST`](Interfacing-with-Cpp#cpp-unit-test)
    * [Debugging C++ Files with `gdb`](Interfacing-with-Cpp#debugging-cpp-with-gdb)
    * [Connecting `Numpy` to `Eigen`](Interfacing-with-Cpp#connecting-c-with-numpy-using-eigen)
* *Notebook and Script Experiments*
    * [Jupyter Notebook Workflow](Jupyter-Notebook-Workflow)
* *LaTeX*


--

### Project Structure
The folder structure of the project is as follows:

* `src/` - Python and Cython Modules
* `docs/` - Module documentation
    * `docs/source` - documentation source files
    * `docs/build` - final documentation html files 
* `data/` - Datasets
    * `data/raw` - raw original data
    * `data/processed` - preprocessed model-ready data
* `tex/` - LaTeX papers, presentations, and notes
    * Write ups have a figure, data, and script directory.
* `notebooks/` - Experiments directory with Jupyter notebooks
    * `notebooks/develop` - Work-in-progress notebooks of the form `<Date>-<2-4 Word Description>`
    * `notebooks/publish` - Final polished notebooks
    * Individual notebooks have separate directories (with utility scripts, figures, pickled model, and output)
* `experiments/`


### Useful References
* http://jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/
