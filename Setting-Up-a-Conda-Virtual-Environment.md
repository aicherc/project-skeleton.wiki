### Creation
Create a virtual environment for the project using `conda`
```
$conda create --name <env-name> python
```
Then call `conda install <package name>` to install modules.

To install many modules at once, construct the environment using the `environment.yml` file
```
$ conda create --name <env-name> --file <env-file>
```

### Activation
To activate/deactivate the virtual environment:
```
$ source activate <env-name>
$ source deactivate
```

### Adding Modules
Python modules/packages can be installed using `conda` or `pip` after activating the environment.
If using `conda`, then it is recommended to install packages from the `conda-forge` channel (more up-to-date)
``` 
$ conda config --add channels conda-forge
```

To check which virtual environments exist on the machine:
```
$ conda env list
```

To save or export an existing environment call
```
$ conda env export > <output_file>
```

See [conda docs](http://conda.pydata.org/docs/using/envs.html) for more details.
