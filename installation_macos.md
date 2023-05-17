# Python Installation for MacOS

In this tutorial, we describe the installation of **conda**, a Python package and virtual environment manager
and **Visual studio code(VScode)** for IDE.

## Contents

* [Homebrew Installation](#homebrew-installation)
* [Conda Installation](#conda-installation)
* [VSCode Installation](#vscode-installation)
* [Spyder Installation(Optional)](#spyder-installationoptional)

## Homebrew Installation

It is recommended to install a [homebrew](https://brew.sh/) for programming tasks.
A **homebrew** is a package/software manager for MacOS, similar to **apt** for Linux or **winget** for Windows.

To check this, open the terminal, and type

```bash
brew --version
```

If it results in error, install **brew** by typing

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

and follow the instructions the prompt asks.

## Conda Installation

**Conda** is a defacto python package/environment manager for data science projects.
It is usual to install **Conda** on a home directory, not on a system directory, because in principle, a virtual environment is a personalized space for a specific purpose to work with.
So, basic guideline is to create a specific virtual environment for a project and install required packages onto it, and switch to that environment.

### Installation of Conda

To Install **conda**, go to [https://github.com/conda-forge/miniforge](https://github.com/conda-forge/miniforge)
and download miniforge3 according to your hardware profiles:

* [arm version(M1/M2)](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh)
* [x86 version(Before 2020)](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-x86_64.sh)

Then open the terminal and switch to `Downloads` directory by

```bash
cd ~/Downloads
```

and install an arm version by

```bash
bash Miniforge3-MacOSX-arm64.sh
```

or a x86 version by

```bash
bash Miniforge3-MacOSX-x86_64.sh
```

In an installation process, basically answer yes or ENTER for questions.

Then reopen the terminal and type

```bash
conda activate
```

If `(base)` appears on a head of shell prompt, which means the user is in a `base` environment, then the installation is successful.

To finish using **conda**, type

```bash
conda deactivate
```


### Creation of Environment and Installation of packages

To demonstrate, we create an environment `work0` and install the following packages

* python=3.10 Python version 3.10 because many packages won't support the latest!
* [numpy](https://numpy.org/) Multi-dimensional array
* [scipy](https://scipy.org/) Scientific computing
* [pandas](https://pandas.pydata.org/) Data Analysis
* [matplotlib](https://matplotlib.org/) Visualization
* [seaborn](https://seaborn.pydata.org/) Statistical Visualization
* ipykernel With VSCode
* jupyter With VSCode
* rope

To create the environment `work0` and install the above packages, type

```bash
conda create -n work0 python=3.10 numpy scipy pandas matplotlib ipykernel jupyter rope seaborn
```

After installation, type

```bash
conda env list
```

which shows something like:

```bash
# conda environments:
#
base                  *  /Users/someone/miniforge3
work0                    /Users/someone/miniforge3/envs/work0
```

The environment with asterisk in this case `base` is a current active environment.
To switch to `work0` environment, type

```bash
conda activate work0
```

After activating `work0` environment, you can additionally install other packages to this environment.

The user can add other packages later.
For more information, check out
[Cheatsheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf).

## VSCode Installation

To install VSCode, type

```bash
brew install --cask visual-studio-code
```

or manually download it from [VSCode home](https://code.visualstudio.com/Download) and install it.

Then, open **VSCode** from a finder and install extensions
`Jupyter`, `Pylance`, and `Python`.

![Extension](img/vscode1.png)

Now you can launch vscode and then type `Cmd + Shift + P` , choose `Create: New Jupyter Notebook` and
select the kernel `work0`.

## Spyder Installation(Optional)

**spyder** is a Matlab-like IDE, and sometimes useful.
**spyder** is usually installed as a python package, so 
to install it on  `work0` environment, from a `work0` activated terminal,
type:

```bash
conda install spyder
```

To invoke **spyder** after installation, type:

```bash
spyder &
```

![Spyder](img/spyder0.png)