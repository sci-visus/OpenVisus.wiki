# Install conda on Windows

Download [Anaconda](https://repo.anaconda.com/archive/Anaconda3-2020.07-Windows-x86_64.exe) and install it.

Run `Anaconda Prompt`.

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

Note for Windows User:

* for setting variables do `set NAME=VALUE` (instead of `NAME=VALUE`)
* for variable expansion use `%NAME%` (instead of `$NAME`)
  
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

3. Create a conda environment:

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

6. Configure OpenVisus (i.e. install additional packages):

```
# IMPORTANT trick to avoid problems with other pip packages installed in ~/.local (see https://github.com/conda/conda/issues/7173)
export PYTHONNOUSERSITE=True 

conda install --name $ENV_NAME  -y conda
```

7. Test database part:

```
python -m OpenVisus configure #just ignore segmentation fault error on some Linux distributions
python -c "from OpenVisus import *"
```

8. Test viewer part:

```
python -m OpenVisus viewer
```

9. (OPTIONAL) Remove all:

```
conda deactivate
conda remove --name $ENV_NAME --all
```
