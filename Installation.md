#### Note regarding Anaconda
The dependencies that undergird readgssi are provided by [Anaconda](https://www.anaconda.com/download). Anaconda is an easy-to-use, cross-platform provider for a couple of languages common to scientific software: R and Python. There are other ways to install readgssi, but using Anaconda is the easiest and most widely accessible. Anaconda provides cross-platform support for libraries that require special interfaces with C, like `numpy` and `scipy`, which are not always portable across platforms. Anaconda smooths numpy/scipy compatibility issues out pretty well. If you are uncomfortable using Anaconda for some reason, installing readgssi and its dependencies is theoretically possible using only packages available on the Python Package Interface (PyPI). However, I have not tested it and thus don't know the nuances. If you do end up installing via PyPI please contact me so that we can set up a guide for others.

# install using Anaconda

Once you have [anaconda](https://www.anaconda.com/download) running, installing requirements is pretty easy.

Open a Terminal interface (UNIX) or the Anaconda Prompt (Windows) and make sure Anaconda works:

```bash
conda --version
```
You should get output like `conda 4.6.13`.

Now that you know Anaconda works, execute the following commands:
```bash
conda config --add channels conda-forge
conda create -n readgssi python==3.7 pandas h5py pytz obspy
conda activate readgssi
pip install readgssi
```

Finally, test readgssi:
```bash
readgssi -V
```
or
```bash
readgssi --version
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

# next steps
Now that you've installed, it's time to [[read some files|Reading files]].