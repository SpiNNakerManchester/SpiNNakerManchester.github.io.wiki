# PyNN on SpiNNaker Installation Guide
This guide will detail how to install the tools required to run simulations on SpiNNaker using the PyNN scripting language.  This has been tested using Fedora Linux 20 64-bit, Ubuntu Linux 14.04 LTS 64-bit and Windows 8.1 64-bit, but it should in principle work on 32-bit and 64-bit versions of Fedora and Ubuntu Linux and Windows 7 and 8.

## Contents
* [Ubuntu Linux Requirements](#Ubuntu)
* [Fedora Linux Requirements](#Fedora)
* [32-bit Windows Requirements](#Windows32)
* [64-bit Windows Requirements](#Windows64)
* [Standard Central Installation](#Central)
* [Virtualenv Installation](#Virtualenv)
* [Running some examples](#Examples)

## <a name="Ubuntu"></a> Ubuntu Linux Requirements
1. Install Python  
```sudo apt-get install python27```
1. Install numpy  
```sudo apt-get install python-numpy```
1. Install pip  
```sudo apt-get install python-pip```
1. *Optional:* Install gtk (only necessary for live visualisation)  
```sudo apt-get install python-gtk2```
1. *Optional:* Install matplotlib (often used in PyNN scripts for plotting graphs)  
```sudo apt-get install python-matplotlib```

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Fedora"></a> Fedora Linux Requirements
1. Install Python  
```sudo yum install python```
1. Install numpy  
```sudo yum install numpy```
1. Install pip  
```sudo yum install python-pip```
1. *Optional:* Install gtk (only necessary for live visualisation)  
```sudo yum install pygtk2```
1. *Optional:* Install matplotlib (often used in PyNN scripts for plotting graphs)  
```sudo apt-get install python-matplotlib```

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Windows32"></a> 32-bit Windows Requirements
1. Download and install [Python](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/python-2.7.6.msi)
1. Download and install [numpy](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/numpy-MKL-1.8.1.win32-py2.7.exe)
1. Download and install [setuptools](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/setuptools-5.8.win32-py2.7.exe) and [pip] (https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/pip-1.5.6.win32-py2.7.exe)
1. *Optional:* Download and install gtk and pygtk (only necessary for live visualisation)
    1. Extract [gtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/gtk.-bundle_2.22.1-20101227_win32.zip) to the location of your choice (C:\ is recommended)
    1. Download and install [py2cairo](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/), [pygobject](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/) and [pygtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/)
1. *Optional:* Download and install matplotlib (often used in PyNN scripts for plotting graphs)
    1. Download and install [dateutil](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/), [pyparsing](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/), [six](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/) and [matplotlib](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/)

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Windows32"></a> 32-bit Windows Requirements
1. Download and install [Python](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/python-2.7.6.msi)
1. Download and install [numpy](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/numpy-MKL-1.8.1.win32-py2.7.exe)
1. Download and install [setuptools](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/setuptools-5.8.win32-py2.7.exe) and [pip] (https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/pip-1.5.6.win32-py2.7.exe)
1. *Optional:* Download and install gtk (only necessary for live visualisation)
    1. Extract 
[gtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/gtk.-bundle_2.22.1-20101227_win32.zip)
to the location of your choice (C:\ is recommended)
    1. Download and install 
[py2cairo](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/py2cairo-1.10.0.win32-py2.7.exe), 
[pygobject](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/pygobject-2.28.6.win32-py2.7.exe) and 
[pygtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/pygtk-2.22.0.win32-py2.7.exe)
1. *Optional:* Download and install matplotlib (often used in PyNN scripts for plotting graphs)
    1. Download and install
[dateutil](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/python-dateutil-2.2.win32-py2.7.exe), 
[pyparsing](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/pyparsing-2.0.2.win32-py2.7.exe), 
[six](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/six-1.6.1.win32-py2.7.exe) and 
[matplotlib](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win32/matplotlib-1.3.1.win32-py2.7.exe)

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Windows64"></a> 64-bit Windows Requirements
1. Download and install [Python](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/python-2.7.6.amd64.msi)
1. Download and install [numpy](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/numpy-MKL-1.8.1.win-amd64-py2.7.exe)
1. Download and install [setuptools](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/setuptools-5.8.win-amd64-py2.7.exe) and [pip] (https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/pip-1.5.6.win-amd64-py2.7.exe)
1. *Optional:* Download and install gtk (only necessary for live visualisation)
    1. Extract 
[gtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/gtk+-bundle_2.22.1-20101229_win64.zip)
to the location of your choice (C:\ is recommended)
    1. Download and install 
[py2cairo](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/py2cairo-1.10.0.win-amd64-py2.7.exe), 
[pygobject](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/pygobject-2.28.6.win-amd64-py2.7.exe) and 
[pygtk](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/pygtk-2.22.0.win-amd64-py2.7.exe)
1. *Optional:* Download and install matplotlib (often used in PyNN scripts for plotting graphs)
    1. Download and install
[dateutil](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/python-dateutil-2.2.win-amd64-py2.7.exe), 
[pyparsing](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/pyparsing-2.0.2.win-amd64-py2.7.exe), 
[six](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/six-1.6.1.win-amd64-py2.7.exe) and 
[matplotlib](https://github.com/SpiNNakerManchester/github.SpiNNakerManchester.io/releases/download/v1.0-win64/matplotlib-1.3.1.win-amd64-py2.7.exe)

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.