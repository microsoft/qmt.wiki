This guide assumes that you're running Ubuntu, although most of it should apply to other Unix base systems. On Windows you can use WSL.

First download and install [Anaconda/Miniconda](https://www.anaconda.com/distribution/). Then install some packages needed for the conda environment.

    apt-get install gcc libgl1-mesa-glx

You can then create the environment with

    conda env create -f ./deployment/environment_full_linux.yml

This creates an environment named py36. You can now activate that environment with

    conda activate py36

Before we can start using the environment, we need to make freecad available to python. You can find the path to freecad by running

    find [path to conda]/pkgs/ -maxdepth 1 -type d -name "freecad*"

Append /lib to the output from that command and echo it to our environment's site-packages:

    echo "[output from previous command]/lib" > [path to conda]/envs/py36/lib/python3.6/site-packages/freecad.pth

The final step is to make QMT itself available to conda. Run

    conda develop -n py36 [path to QMT]

And you should have a working QMT environment! The last thing to do is to set up pre-commit hooks so that your code is automatically formatted with [black](https://github.com/ambv/black) upon commit

    pre-commit install