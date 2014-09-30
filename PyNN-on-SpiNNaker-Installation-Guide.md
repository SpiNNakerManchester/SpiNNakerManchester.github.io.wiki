# PyNN on SpiNNaker Installation Guide
This guide will detail how to install the tools required to run simulations on SpiNNaker using the PyNN scripting language.  This has been tested using Fedora Linux 20 64-bit, Ubuntu Linux 14.04 LTS 64-bit and Windows 8.1 64-bit, but it should in principle work on 32-bit and 64-bit versions of Fedora and Ubuntu Linux and Windows 7 and 8.

## Contents
* [Ubuntu Linux Requirements](#Ubuntu)
* [Fedora Linux Requirements](#Fedora)
* [Windows Requirements](#Windows)
* [Standard Central Installation](#Central)
* [Virtualenv Installation](#Virtualenv)
* [Running some examples](#Examples)

## <a name="Ubuntu"></a> Ubuntu Linux Requirements
1. Install Python  
```sudo apt-get install python27```
1. Install numpy  
```sudo apt-get install python-numpy```
1. Install setuptools  
```sudo apt-get install python-setuptools```
1. *Optional:* Install gtk (only necessary for Live Visualisation)  
```sudo apt-get install python-gtk2```
1. *Optional:* Install matplotlib (often used in PyNN scripts for plotting graphs)  
```sudo apt-get install python-matplotlib```

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Fedora"></a> Fedora Linux Requirements
1. Install Python  
```sudo yum install python```
1. Install numpy  
```sudo yum install numpy```
1. Install setuptools  
```sudo yum install python-setuptools```
1. *Optional:* Install gtk (only necessary for Live Visualisation)  
```sudo yum install pygtk2```
1. *Optional:* Install matplotlib (often used in PyNN scripts for plotting graphs)  
```sudo apt-get install python-matplotlib```

Continue to the [Standard Central Installation](#Central) or [Virtualenv Installation](#Virtualenv) to install the remaining requirements.

## <a name="Windows"></a> Windows Requirements
1. 