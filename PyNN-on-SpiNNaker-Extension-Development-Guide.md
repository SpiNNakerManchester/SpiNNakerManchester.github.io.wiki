# PyNN on SpiNNaker Extension Development Guide
This guide is intended to help you set up your development environment so that you can write new extensions to the implementation of SpiNNaker on PyNN.  This might include new neural models, or new connectors.  Note that this guide is not intended to help you make changes to the implementation itself, although it is conceivable that once your extension is stable, it might find its way in to the core code base.

## C Code Development
If you are writing new neural models, it is likely that you will need to compile C code to run on SpiNNaker.  Primarily, you will need to install a C compiler that is compatible with SpiNNaker.  At present, we recommend using gcc for this.  Instructions for installing this on your system are below, depending on which platform you are using:

 * [C Development Environment for 64-bit Ubuntu Linux](#Ubuntu64GCC)
 * [C Development Environment for 64-bit Fedora Linux](#Fedora64GCC)
 * [C Development Environment for 32-bit Ubuntu or Fedora Linux](#Linux32GCC)
 * [C Development Environment for Mac OS X](#MacOSXGCC)
 * [C Development Environment for Windows](#WindowsGCC)

### <a name="Ubuntu64GCC"></a> C Development Environment for 64-bit Ubuntu
1. Install 32-bit libc  
```sudo apt-get install libc6-i386```
1. Follow the instructions for [32-bit Linux](#Linux32GCC)

### <a name="Fedora64GCC"></a> C Development Environment for 64-bit Fedora
1. Install 32-bit libc  
```yum install glibc.i686```
1. Follow the instructions for [32-bit Linux](#Linux32GCC)

### <a name="Linux32GCC"></a> C Development Environment for 32-bit Ubuntu or Fedora Linux
1. Download [CodeSourcery GCC ARM EABI Compiler](https://spinnaker.cs.manchester.ac.uk/tiki-download_wiki_attachment.php?attId=34&page=SpiNNaker%20Workshop%20August%202013&download=y)
1. Extract the downloaded archive to the location of your choice
1. Add the "bin" directory within the installed location to the PATH enviroment variable in .profile in your home directory e.g. append the following:  
```export PATH=$PATH:<install-location>/bin```  
where ```<install-location>``` is the place where you extracted the file.

### <a name="MacOSXGCC"></a> C Development Environment for Mac OS X
1. Install the arm-none-eabi toolchain  
```sudo port install arm-none-eabi-gcc```

### <a name="WindowsGCC"></a> C Development Environment for Windows
1. Download the prepackaged [MinGW Environment](https://github.com/SpiNNakerManchester/SpiNNakerManchester.github.io/releases/download/v1.0-win-dev/MinGW.zip)
1. Extract the downloaded archive to the location of your choice
1. Create a shortcut to MinGW/msys/1.0/msys.bat and add it to your start menu

You can now use the msys.bat to start up an environment from in which you can compile C code for SpiNNaker.

## SpiNNaker sark and spin1_api Libraries
1. Download the current version of SpiNNaker Tools from [as a zip](https://github.com/SpiNNakerManchester/spinnaker_tools/archive/v1.31.zip) or [as a tar.gz](https://github.com/SpiNNakerManchester/spinnaker_tools/archive/v1.31.tar.gz)
1. Extract the archive to the location of your choice.

### <a name="setup_sark"></a> Setting up sark and spin1_api
You will need to do the following each time you want to compile source code that uses sark and/or spin1_api.
1. Open your terminal or development environment and navigate to the top level folder in the extracted archive (```spinnaker_tools-<version>``` where ```<version>``` is the version downloaded)
1. Run  
```source setup```

### Compile sark and spin1_api
You will only need to do this again if you get a new version of spinnaker_tools.