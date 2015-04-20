# Installation instructions for Linux (Ubuntu 14.04)

## 1) Install PyQt4 and its dependencies:

    sudo apt-get install python-qt4

## 2) Install additional python packages

Using pip makes things easier:

    sudo easy_install pip

Now we install the packages by:

    sudo pip install h5py
    sudo pip install numpy
    sudo pip install matplotlib
    sudo pip install pyqtgraph
    sudo pip install PyOpenGL

## 3) Download and install Owl

    cd directory/where/you/want/to/install/owl/
    git clone https://github.com/FilipeMaia/owl.git
    cd owl
    sudo python setup.py


## 4) Test your installation

You should now be able to start Owl by

    owl path/to/cxi/file.cxi