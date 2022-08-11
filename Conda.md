

## Routine

```
conda info
conda clean --all
conda search -f <myPackage>
```

## 

```
- conda create --name <myEnv> --clone base
- conda create --name <myEnv> python==3.9
- conda install -y -c conda-forge pydantic
- conda env export --from-history > environment.yml
- conda env create --name envname --file=environments.yml
```

### Duplicate

would recommend that you try the method as shown on this [official documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#building-identical-conda-environments). In summary, you can get all the list of modules installed in the virtual environment, save it as a .txt file, and create a new environment from that .txt file. For example,

conda list --explicit > spec-file.txt
Then, create a new environment using that specification.

conda create --name myenv --file spec-file.txt
While this is not exactly "cloning" the base environment, you should be able to reproduce a virtual environment identical to the base through this process.

[Share](https://stackoverflow.com/a/60067635)


# Env


#### Jupyter


```
conda install -c conda-forge jupyterlab
conda install -c conda-forge nb_conda_kernels
conda install -c conda-forge jupyter_contrib_nbextensions
jupyter notebook
```

#### Pydantic

```
- conda install -y -c conda-forge pydantic 
- pip install datamodel-code-generator
```


#### lstudio2

```

```