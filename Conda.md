

## Routine

```
conda info
conda clean --all
```

## 

```
- conda create --name ie22g python==3.9
- conda install -y -c conda-forge pydantic
- conda env export --from-history > environment.yml
- conda env create --name envname --file=environments.yml
```

# Env

#### lstudio2

```
- conda install -y -c conda-forge pydantic 
- pip install datamodel-code-generator
```