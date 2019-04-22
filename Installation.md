#### Note regarding Anaconda
The dependencies that undergird readgssi are provided by [Anaconda](https://www.anaconda.com/download). Anaconda is an easy-to-use, cross-platform provider for a couple of languages common to scientific software: R and Python. There are other ways to install readgssi, but using Anaconda is the easiest and most widely accessible. Anaconda provides cross-platform support for libraries that require special interfaces with C, like `numpy` and `scipy`, which are not always portable across platforms. Anaconda smooths numpy/scipy compatibility issues out pretty well. If you are uncomfortable using Anaconda for some reason, installing readgssi and its dependencies is theoretically possible using only packages available on the Python Package Interface (PyPI). However, I have not tested it and thus don't know the nuances. If you do end up installing via PyPI please contact me so that we can set up a guide for others.

# install using Anaconda

Once you have [anaconda](https://www.anaconda.com/download) running, installing requirements is pretty easy.

Open a Terminal interface (UNIX) or the Anaconda Prompt (Windows) and make sure Anaconda works:

```bash
conda --version
```
You should get output like `conda 4.6.13`.

## create conda virtual environment and install readgssi in it
Now that you know Anaconda works, execute the following commands:
```bash
conda config --add channels conda-forge
conda create -n readgssi python==3.7 pandas h5py pytz obspy
conda activate readgssi
pip install readgssi
```

#### explanation:
This code is doing a couple important things so if you're unfamiliar with python and/or terminal commands, let's go over what they are. `conda config --add channels conda-forge` tells conda to look in the conda user code repository called "Conda Forge". `obspy` as well as a lot of other user-created code lives in the Forge. Next, `conda create -n readgssi` creates a virtual environment.

We tell conda what software to put in that virtual environment using the rest of the line (`python==3.7 pandas h5py pytz obspy`). We want python 3.7 specifically (hence `python==3.7`), and then the latest release of `pandas`, `h5py`, `pytz`, and `obspy`. This will install several other dependencies, notably `numpy` which is the library we really care about because it allows us to do math on arrays.

Then, we activate our virtual environment using `conda activate readgssi` which allows us to operate in a "virtual environment" which is basically a python space where you can install dependencies without messing with the functionality of python on the rest of your machine. Now that we're in the virtual environment, we can install things using `pip`, the python package manager. `pip install readgssi` will install the `readgssi` version available on the Python Package Index (PyPI) into your `readgssi` environment, but nowhere else. This is useful but can be confusing: if you try to run `readgssi` from outside the virtual environment you just made, you will not be able to find it! The reason it's useful is that it doesn't modify the version of python or packages that your computer may use for system tasks (no one likes obscure errors, so we try to avoid them...and one of the best ways of doing that is by using virtual environments).


## finally, test readgssi

In your terminal window, type the following:

```bash
readgssi -V
```
or
```bash
readgssi --version
```

You should see something like `readgssi 0.0.11b` which will differ based on the latest release. If so you're ready to [[read some files|Reading files]].

# install from source

You should be able to use `pip` to install from source, if you're looking to install the very latest `readgssi` code. If you have [`git`](https://git-scm.com/) installed, the command below should do the trick. Note that this may fail if you do not have the correct dependencies installed.

```
pip install git+https://github.com/iannesbitt/readgssi
```

## requirements as of version 0.0.11b (April 21, 2019)
Strongly recommended to install via [anaconda](https://www.anaconda.com/download):
- [`obspy`](https://obspy.org/)
- [`matplotlib`](https://matplotlib.org/)
- [`numpy`](http://www.numpy.org/)
- [`pandas`](https://pandas.pydata.org/)
- [`h5py`](https://www.h5py.org/)

Install via `pip`:
- [`pynmea2`](https://pypi.org/project/pynmea2/)
- [`geopy`](https://pypi.org/project/geopy/)
- [`pytz`](https://pypi.org/project/pytz/)