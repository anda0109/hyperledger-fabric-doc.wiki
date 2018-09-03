> Note

> If you’re not yet familiar with the fundamental architecture of a Fabric network, you may want to visit the Introduction and Building Your First Network documentation prior to continuing.

In this section we’ll be looking at a handful of sample programs to see how Fabric apps work. These apps (and the smart contract they use) – collectively known as fabcar – provide a broad demonstration of Fabric functionality. Notably, we will show the process for interacting with a Certificate Authority and generating enrollment certificates, after which we will leverage these identities to query and update a ledger.

## Install the clients & launch the network
> Note
> 下面的说明需要你在fabric-samples库的本地克隆的fabcar子目录下进行。在后面的教程中保持在这个子目录的根目录下工作。The following instructions require you to be in the fabcar subdirectory within your local clone of the fabric-samples repo. Remain at the root of this subdirectory for the remainder of this tutorial.

运行下面的命令为应用安装Fabric的依赖。我们使用到fabric-ca-client用以在我们的app中和CA Server交互，以及检索身份信息。以及fabric-client用以加载身份信息和与节点交互、订购服务。
Run the following command to install the Fabric dependencies for the applications. We are concerned with fabric-ca-client which will allow our app(s) to communicate with the CA server and retrieve identity material, and with fabric-client which allows us to load the identity material and talk to the peers and ordering service.

`npm install`

运行startFabric.sh脚本启动你的网络。这条命令将会启动一系列的Fabric实体，并且运行一个由Golang编写的智能合约容器。
Launch your network using the startFabric.sh shell script. This command will spin up our various Fabric entities and launch a smart contract container for chaincode written in Golang:

`./startFabric.sh`

你也可能需要使用Node.js来编写智能合约。如果你决定采用这条路径，使用下面的命令代替：
You also have the option of running this tutorial against chaincode written in Node.js. If you’d like to pursue this route, issue the following command instead:

`./startFabric.sh node`

> Note

> Be aware that the Node.js chaincode scenario will take roughly 90 seconds to complete; perhaps longer. The script is not hanging, rather the increased time is a result of the fabric-shim being installed as the chaincode image is being built.

Alright, now that you’ve got a sample network and some code, let’s take a look at how the different pieces fit together.

## How Applications Interact with the Network
For a more in-depth look at the components in our fabcar network (and how they’re deployed) as well as how applications interact with those components on more of a granular level, see Understanding the Fabcar Network.

Developers more interested in seeing what applications do – as well as looking at the code itself to see how an application is constructed – should continue. For now, the most important thing to know is that applications use a software development kit (SDK) to access the APIs that permit queries and updates to the ledger.




