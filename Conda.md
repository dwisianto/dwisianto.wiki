
- [routine](#routine)
- [configuration)(#configuration)
- [miniforge](#miniforge)
- Envs
  - [ie](#ie)
  - [pydanctic](#pydantic)
  - [airflow](#airflow)
  - [lstudio](#lstudio)
- version
  - Miniforge : brew install miniforge
  - Download from https://repo.anaconda.com/archive/




## Routine

```
conda info
conda clean --all
conda search -f <myPackage>
conda config --set auto_active_base false
```


## Routine2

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

# Configuration

- Disable Base Env
- conda config --set auto_activate_base false
- conda config email
- conda config username


# Miniforge

- https://github.com/conda-forge/miniforge
- https://formulae.brew.sh/cask/miniforge
- conda init zsh
- Anaconda: conda, miniconda, Miniforge
  - brew install --cask miniforge


# Env

#### ie39

```
conda create --name ie39 --clone base
conda install pytest pytest-order
```

#### Jupyter

```
conda install -c conda-forge jupyter, 
jupyter_contrib_nbextensions
jupyter notebook
```

#### JupyterLab

```
conda install -c conda-forge jupyterlab
```

First, install nb_conda_kernels in your base environment. Once this is installed any notebook running from the base environment will automatically show the kernel from any other environment which has ipykernel installed.
```
(base)$ conda install nb_conda_kernels
```

Activate the environment you want to use in your notebook and install iypkernel. My environment is called new-env. If you already have an environment substitute your environment nane for new-env
```
(base)$ conda activate new-env
(new-env)$ conda install ipykernel
```

#### Jupyter Method 2: “The Usual Way”

It is not that much harder to individually register each environment you want to show in your kernels list. If you have many environments this might be preferable because it allows you to register and un-register your environment kernels which could help keep that list tidy.

In your new environment install ipykernel
```
(new-env)$ conda install ipykernel
```

2. Register the kernel spec with Jupyter using the following command. The--name= argument will set the name you see in Jupyter Notebooks for this environment’s kernel (so you can call it whatever you want but using the environment’s name might be wise).

```
(new-env)$ipython kernel install --user --name=new-env
```

3. Now new-env will be displayed in your list of kernels (no need to restart Jupyter Notebook — just reload the page in your browser).

4. When you want to un-register that kernel spec (remove the environment’s kernel from the list of available kernels) use the following command:

```
$jupyter kernelspec uninstall new-env
```

#### Pydantic

```
- conda install -y -c conda-forge pydantic 
- pip install datamodel-code-generator
```


#### lstudio

```

```