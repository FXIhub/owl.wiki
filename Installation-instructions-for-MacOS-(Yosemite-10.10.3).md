# A) Install dependencies

## 1) Install XCode

    xcode-select --install

## 2) Remove foreign python version(s) on your system

Make sure your active python version is the one that the system provides (not a brewed python version for example!):

    ls -l `which python`

This should give something like:

-rwxr-xr-x  2 root  wheel    57K Sep 10  2014 /usr/bin/python

If you find out that you are using a python version from another location (e.g. /usr/local/bin/python) uninstall it and make sure you remove all traces.

## 3) Installation of dependencies:

### 3.1) Qt4

We install Qt4 from source.

Download and install  qt-opensource-mac-4.8.6-1.dmg from the following link: [http://download.qt.io/official_releases/qt/4.8/4.8.6/](http://download.qt.io/official_releases/qt/4.8/4.8.6/)

### 3.2) sip

We install sip from source.

Go to the webpage [http://www.riverbankcomputing.com/software/sip/download](http://www.riverbankcomputing.com/software/sip/download) and download _sip-4.16.7.tar.gz_.

Untar, compile and install it:

    tar xvzf sip-4.16.7.tar.gz
    cd sip-4.16.7
    python configure.py
    make
    sudo make install

### 3.3) PyQt4

We install PyQt4 from source.

Go to the webpage [http://www.riverbankcomputing.com/software/pyqt/download](http://www.riverbankcomputing.com/software/pyqt/download) and download _PyQt-mac-gpl-4.11.3.tar.gz_.

Untar, compile and install it:

    tar xvzf PyQt-mac-gpl-4.11.3.tar.gz
    cd PyQt-mac-gpl-4.11.3
    python configure.py
    make
    sudo make install

### 3.4) Other python packages

We will install the other packages with the program _pip_:

    sudo easy_install pip
    sudo pip install numpy
    sudo pip install matplotlib
    sudo pip install h5py
    sudo pip install pyqtgraph
    sudo pip install PyOpenGL


# B) Install Owl

    cd directory/where/you/want/to/install/owl/
    git clone https://github.com/FilipeMaia/owl.git
    cd owl
    sudo python setup.py


# C) Test installation

You should now be able to start Owl by

    owl path/to/cxi/file.cxi