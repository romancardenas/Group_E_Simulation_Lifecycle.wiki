We rely on third-party software to run our tool. On this page, we enumerate these dependencies and provide information for obtaining them.

# Windows Users

## Cygwin

Our software is meant to run on UNIX-like systems. If you want to run our software on Windows, we strongly recommend you to use the Cygwin DLL. Further instructions about how to install Cygwin can be found [here](https://cygwin.com/install.html).

## GNU C Compiler, Git, Make, and CMake

After installing Cygwin, open a Windows terminal (type `cmd` on your Windows search) and type the following commands:

```
cd c:\\cygwin64
setup-x86_64.exe -q -P chere -P wget -P gcc-g++ -P make -P diffutils -P libmpfr-devel -P libgmp-devel -P libmpc-devel -P git -P cmake
```

## `apt-cyg` Package Manager

In Cygwin, `apt-cyg` is a command similar to the `sudo apt-get` command in Linux. It is used to install packages, update them, list them, etc.

1. Run Cygwin on your desktop, in administrator mode (right-click on the desktop icon and select the option “Run as administrator”; we can also use `c:\cygwin64` and run the script `cygwin.bat` in Administrator mode). The skeleton files will be created.
2. Type the following commands:
```
wget rawgit.com/transcode-open/apt-cyg/master/apt-cyg
install apt-cyg /bin
chere -i -t mintty -s bash
``` 

## Boost library

As our software will run the Cadmium simulator, we need to install its dependencies. The Boost library is a set of utilities of `C++` programs. Cadmium is implemented using this library.
Type the following command:

```
apt-cyg install libboost-devel
```

# MacOS Users

## Command Line Tools

In a terminal, type the following command:
```
xcode-select –install
```
A software update popup window will appear asking for permission to install the command line developer tools. Click “Install” to download them and agree to the Terms of Service (after reading them, of course).
 
## Homebrew

We strongly recommend installing the [Homebrew package manager](https://brew.sh). To do so, type the following command:

```
/usr/bin/ruby –e “$(curl –fsSL https://raw.githubusercontent.com/Homebrew/install /master/install)”
```

## Boost Library

As our software will run the Cadmium simulator, we need to install its dependencies. The Boost library is a set of utilities of `C++` programs. Cadmium is implemented using this library.
Type the following command:

```
brew install boost
```

# Linux Users

We assume that you are using the Ubuntu distro of Linux. If you use another distro (e.g., Debian or CentOS), you may have to adapt the commands to the proper package manager (e.g., in CentOS you will use `yum` instead of `apt`).

## GNU C Compiler, Git, Make, and CMake

To install these tools, open a terminal and type the following commands:

```
sudo apt update
sudo apt install build-essential make cmake git
```

## Boost Library

As our software will run the Cadmium simulator, we need to install its dependencies. The Boost library is a set of utilities of `C++` programs. Cadmium is implemented using this library.
Type the following command:

```
sudo apt install libboost-all-dev
```


