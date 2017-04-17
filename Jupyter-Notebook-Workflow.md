## Setting Up Jupyter Notebook
### Installation

* Install with conda
* Install Jupyter Notebook Extensions


### Adding Conda Environments as Kernels
See [IPython Kernel Install Documentation](http://ipython.readthedocs.io/en/stable/install/kernel_install.html).
Essentially, the conda environment needs `ipykernel` installed and to call
```
source activate <myenv>
python -m ipykernel install --user --name <myenv> --display-name "Python [<myenv>]"
```
where `<myenv>` should be replaced with the Conda environment name.


### Configuring for Version Control

* Pre/Post Save hooks
    * Pre-save hook for generating `.py` and `.html` versions of the notebook
    * Pre-Save hook for scrubbing the `.ipynb` file

## Notebook Recipe

* jupyter-vim bindings

To format the output of the notebook


### Other Notes

Develop Notebook in `notebook/develop` folder with file names of the form `[Date]-[2-4 word description]`.

Final Notebooks in `notebook/publish` folder for final analysis

