# Prerequisites

Before we begin, if you haven’t already done so, you may wish to check that you have all the prerequisites below installed on the platform(s) on which you’ll be developing blockchain applications and/or operating Hyperledger Fabric.

在开始之前，你需要检查是否安装了所有下面列出的依赖项在你的平台上，以便于可以进行区块链的开发和操作Hyperledger Fabric。

# Install cURL

Download the latest version of the cURL tool if it is not already installed or if you get errors running the curl commands from the documentation.

下载最新版本的curl工具，如果你还没有安装或者运行curl命令时出错。

Note

If you’re on Windows please see the specific note on Windows extras below.

# Docker and Docker Compose

You will need the following installed on the platform on which you will be operating, or developing on (or for), Hyperledger Fabric:

你需要安装以下列出的项在你的平台上：

MacOSX, *nix, or Windows 10: Docker Docker version 17.06.2-ce or greater is required.
Older versions of Windows: Docker Toolbox - again, Docker version Docker 17.06.2-ce or greater is required.
You can check the version of Docker you have installed with the following command from a terminal prompt:

MacOSX, *nix, or Windows 10: Docker17.06.2-ce或更高版本。

Windows10以下版本: Docker Toolbox - again, Docker version Docker 17.06.2-ce or greater is required.

你可以通过以下命令来检查你的docker版本：

docker --version
Note

Installing Docker for Mac or Windows, or Docker Toolbox will also install Docker Compose. If you already had Docker installed, you should check that you have Docker Compose version 1.14.0 or greater installed. If not, we recommend that you install a more recent version of Docker.

在Mac或者Windows上安装Docker，或者Docker Toolbox，Docker Compose同时会被安装。如果你已经安装了Docker，你需要检查Docker compose版本不低于1.14.0。如果不是，建议安装一个更高版本的Docker。

You can check the version of Docker Compose you have installed with the following command from a terminal prompt:

你可以使用下面的命令检查你所安装的Docker Compose的版本：

docker-compose --version

# Go Programming Language

Hyperledger Fabric uses the Go Programming Language for many of its components.

Hyperledger Fabric在它的很多组件中使用了Go语言。

Go version 1.11.x is required.

Go需要安装1.11.x版本。

Given that we will be writing chaincode programs in Go, there are two environment variables you will need to set properly; you can make these settings permanent by placing them in the appropriate startup file, such as your personal ~/.bashrc file if you are using the bash shell under Linux.

如果我们需要使用Go来写链码程序，有两个环境变量需要合理地设置；你可以把这些设置永久地放在一个合适的启动文件里，例如~/.bashrc文件，如果你使用的是Linux下的bash shell。

First, you must set the environment variable GOPATH to point at the Go workspace containing the downloaded Fabric code base, with something like:

首先，你必须设置GOPATH环境变量，指向包含已经下载的Fabric代码的工作空间，例如：

export GOPATH=$HOME/go
Note

You must set the GOPATH variable

Even though, in Linux, Go’s GOPATH variable can be a colon-separated list of directories, and will use a default value of $HOME/go if it is unset, the current Fabric build framework still requires you to set and export that variable, and it must contain only the single directory name for your Go workspace. (This restriction might be removed in a future release.)

Second, you should (again, in the appropriate startup file) extend your command search path to include the Go bin directory, such as the following example for bash under Linux:

export PATH=$PATH:$GOPATH/bin
While this directory may not exist in a new Go workspace installation, it is populated later by the Fabric build system with a small number of Go executables used by other parts of the build system. So even if you currently have no such directory yet, extend your shell search path as above.

# Node.js Runtime and NPM

If you will be developing applications for Hyperledger Fabric leveraging the Hyperledger Fabric SDK for Node.js, you will need to have version 8.9.x of Node.js installed.

Note

Node.js version 9.x is not supported at this time.

Node.js - version 8.9.x or greater
Note

Installing Node.js will also install NPM, however it is recommended that you confirm the version of NPM installed. You can upgrade the npm tool with the following command:

npm install npm@5.6.0 -g

# Python

Note

The following applies to Ubuntu 16.04 users only.

By default Ubuntu 16.04 comes with Python 3.5.1 installed as the python3 binary. The Fabric Node.js SDK requires an iteration of Python 2.7 in order for npm install operations to complete successfully. Retrieve the 2.7 version with the following command:

sudo apt-get install python

Check your version(s):

python --version

# Windows extras

If you are developing on Windows 7, you will want to work within the Docker Quickstart Terminal which uses Git Bash and provides a better alternative to the built-in Windows shell.

如果您在Windows 7上进行开发，则需要在使用Git Bash的Docker Quickstart终端中工作，并提供内置Windows shell的更好替代方案。

However experience has shown this to be a poor development environment with limited functionality. It is suitable to run Docker based scenarios, such as Getting Started, but you may have difficulties with operations involving the make and docker commands.

然而经验告诉我们这是一个功能有限的糟糕开发环境。它适合运行基于Docker的方案，例如Getting Started，但是您可能在涉及make和docker 命令的操作时遇到困难。

On Windows 10 you should use the native Docker distribution and you may use the Windows PowerShell. However, for the binaries command to succeed you will still need to have the uname command available. You can get it as part of Git but beware that only the 64bit version is supported.

在Windows10下你应该使用本地Docker构建，并且你需要使用Windows PowerShell。但是，要使二进制命令成功，您仍需要使用该uname命令。你可以把它作为Git的一部分，但要注意只支持64位版本。

Before running any git clone commands, run the following commands:

在运行任何git clone命令之前，运行下面的命令：

git config --global core.autocrlf false

git config --global core.longpaths true

You can check the setting of these parameters with the following commands:

你可以通过下面的命令检查这些参数的设置：

git config --get core.autocrlf

git config --get core.longpaths

These need to be false and true respectively.

这些命令的结果都是true或者false。

The curl command that comes with Git and Docker Toolbox is old and does not handle properly the redirect used in Getting Started. Make sure you install and use a newer version from the cURL downloads page

For Node.js you also need the necessary Visual Studio C++ Build Tools which are freely available and can be installed with the following command:

npm install --global windows-build-tools

See the NPM windows-build-tools page for more details.

Once this is done, you should also install the NPM GRPC module with the following command:

npm install --global grpc

Your environment should now be ready to go through the Getting Started samples and tutorials.

Note

If you have questions not addressed by this documentation, or run into issues with any of the tutorials, please visit the Still Have Questions? page for some tips on where to find additional help.