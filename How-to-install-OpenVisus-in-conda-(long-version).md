# Install conda on Linux

```
cd ~
mkdir tmp && cd tmp
# use 
curl -O https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh
bash Anaconda3-2019.03-Linux-x86_64.sh
conda config --set auto_activate_base false
conda activate
```

# Install conda on MacOSX

```
cd ~
mkdir tmp && cd tmp
curl -O https://repo.anaconda.com/archive/Anaconda3-2020.07-MacOSX-x86_64.sh
bash Anaconda3-2020.07-MacOSX-x86_64.sh 
conda config --set auto_activate_base false
conda activate
```

# Step-by-step installation

In order to have an 'isolated' installation, we suggest creating a new conda environment.




 1. Use the terminal or an `Anaconda Prompt` for the following steps:

```
# replace with any name you like
ENV_NAME=myenv
```

2. Choose the python version you are going to use:

```
# replace with any python version you like
PYTHON_VERSION=3.6
```

3. Create the conda environment:

```
conda create -n $ENV_NAME python=$PYTHON_VERSION
```

4. Activate the new conda environment:

```
conda activate $ENV_NAME
```

5. Install Openvisus package:

```
conda install --name $ENV_NAME  -y --channel visus openvisus
```

6. Configure openvisus (i.e. install additional packages):

```
# IMPORTANT trick to avoid problems with other pip packages installed in ~/.local (see https://github.com/conda/conda/issues/7173)
export PYTHONNOUSERSITE=True 

conda install --name $ENV_NAME  -y conda
```

7. Test database part:

```
python -m OpenVisus configure || true
python -c "from OpenVisus import *"
```

8. Test database part:

```
python -m OpenVisus viewer
```

9. (OPTIONAL) Remove all:

```
conda deactivate
conda remove --name $ENV_NAME --all
```
