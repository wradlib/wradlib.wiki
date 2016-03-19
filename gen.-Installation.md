## Installation

In order to run *wradlib*, you need to have a Python interpreter installed on your local computer, as well as a number of Python packages [[Dependencies | gen. Dependencies]]). We recommend to install [Anaconda](https://www.continuum.io/why-anaconda/) as it installs Python, a number of required packages, and other useful tools (e.g. spyder).

Using Anaconda the installation process is harmonised across platforms. Download and install the latest Anaconda distribution from <https://www.continuum.io/downloads> for your specific OS.

The latest distribution tested by us are **Anaconda2-2.5.0** and **Anaconda3-2.5.0** (for python2.7 and python3 respectively).

If your Anaconda Python installation is working, the following command (in a console) should work::

    $ python --version
    Python 3.5.1 :: Continuum Analytics, Inc.

Now you can use the ``conda`` package and environment manager [conda documentation](http://conda.pydata.org/docs/index.html) to setup your *wradlib* installation.

1. Clone the root environment or create one from scratch

        $ conda create --name wradlib --clone root
        or
        $ conda create --name wradlib python=2.7

2. Add the conda-forge channel, where wradlib and its dependencies are located. Read more about the community effort [conda-forge](https://conda-forge.github.io)

        $ conda config --add channels conda-forge

3. Activate the wradlib environment

    Linux

        $ source activate wradlib

    Windows

        > activate wradlib

4. Install wradlib and its dependencies

        (wradlib) $ conda install wradlib

5. Make sure the GDAL_DATA environment variable (needed for georeferencing) is set within your environment. If not, you can set it like this:

    Linux/OSX

        (wradlib) $ export GDAL_DATA=/path/to/anaconda/envs/wradlib/share/gdal

    Windows CMD.exe

        [wradlib] > setx GDAL_DATA C:\path\to\anaconda\envs\wradlib\Library\share\gdal

Now you have a ``conda`` environment with a working *wradlib* installation.

Test the integrity of your wradlib installation by opening a console window and typing calling the python interpreter:

    $ python
    Python 3.5.1 |Continuum Analytics, Inc.| (default, Dec  7 2015, 11:16:01)
    [GCC 4.4.7 20120313 (Red Hat 4.4.7-1)] on linux
    Type "help", "copyright", "credits" or "license" for more information.

The Python prompt should appear. Then type:

    >>> import wradlib
    >>> wradlib.__version__
    '0.8.0'

If everything is OK, this will show the running wradlib version. If the *wradlib* package is not found by the interpreter, you will get:

    >>> import wradlib
    ImportError: No module named wradlib
