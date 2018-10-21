# Getting Started
Before we begin, if you haven’t already done so, you may wish to check that you have all the Prerequisites installed on the platform(s) on which you’ll be developing blockchain applications and/or operating Hyperledger Fabric.
在我们开始之前，请先检查是否在我们即将进行开发区块链应用和操作超级账本的平台上安装了所有的依赖项。

Once you have the prerequisites installed, you are ready to download and install HyperLedger Fabric. While we work on developing real installers for the Fabric binaries, we provide a script that will Install Samples, Binaries and Docker Images to your system. The script also will download the Docker images to your local registry.

安装了所有的依赖项之后，你就可以下载安装HyperlLedger Fabric。我们提供了一个可以安装实例、二进制和Docker镜像的脚本，同时脚本还会下载Docker镜像到你的本地机器。

# Hyperledger Fabric SDKs
Hyperledger Fabric offers a number of SDKs to support various programming languages. There are two officially released SDKs for Node.js and Java:

HyperLedger Fabric提供了一系列SDK来支持不同的开发语言。官方Release了两种语言的SDK：Node.js和Java：

Hyperledger Fabric Node SDK and Node SDK documentation.

Hyperledger Fabric Java SDK.

In addition, there are three more SDKs that have not yet been officially released (for Python, Go and REST), but they are still available for downloading and testing:

除此之后，还有三个官方还未正式发布的SDK，它们分别是Python、Go和REST，可以下载测试：

Hyperledger Fabric Python SDK.
Hyperledger Fabric Go SDK.
Hyperledger Fabric REST SDK.

# Hyperledger Fabric CA

Hyperledger Fabric provides an optional certificate authority service that you may choose to use to generate the certificates and key material to configure and manage identity in your blockchain network. However, any CA that can generate ECDSA certificates may be used.

Hyperledger Fabric提供了一个可选的证书认证服务，在你的区块链网络中，你可以选择使用它来生成证书和密钥材料来配置和管理身份。当然，任何可以生成ECDSA证书的CA都可以使用。