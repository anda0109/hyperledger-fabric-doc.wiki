Hyperledger Fabric基本网络及示例应用搭建

2018年9月11日

目录
1. 安装环境依赖	3
1.1安装最新版本的curl工具	3
1.2安装docker及docker-compose	3
1.3安装Go	3
1.4安装node.js及npm	3
1.5安装python2.7	3
2. 搭建第一个网络	3
2.1下载官方示例	3
2.2一键部署脚本	4
2.3 调用智能合约query接口	5
2.4 调用智能合约invoke接口	5
3. 构建第一个应用	5
3.1创建区块链网络	5
3.2安装fabcar应用程序依赖	6
3.3登记管理员	6
3.4注册和登记user1	6
3.5执行查询	6
4. 区块浏览器搭建	6
4.1 Postgresql数据库安装	6
4.2数据库初始化	7
4.3修改配置	7
4.4构建应用	7
4.5运行应用	8


## 1.安装环境依赖
1.1安装最新版本的curl工具
检查是否安装成功：
	curl --version
1.2安装docker及docker-compose
	检查是否安装成功：
	docker --version
	docker-compose --version
1.3安装Go
	版本1.10.x，检查是否安装成功：
	go version
1.4安装node.js及npm
注意，由于后面要运行官方提供的应用示例及blockchain explorer，对node.js版本有要求，需要安装8.11.x。高版本的node.js暂不支持。
检查是否安装成功：
node --version
npm --version
环境为:node v8.11.1,npm 5.6.0
1.5安装python2.7
python --version

## 2.搭建第一个网络
2.1下载官方示例

git clone https://github.com/hyperledger/fabric-samples.git 
cd fabric-samples/first-network

2.2一键部署脚本
示例代码内提供了一键部署脚本byfn.sh，其用法如下：
Usage:
  byfn.sh <mode> [-c <channel name>] [-t <timeout>] [-d <delay>] [-f <docker-compose-file>] [-s <dbtype>] [-l <language>] [-i <imagetag>] [-v]
    <mode> - one of 'up', 'down', 'restart', 'generate' or 'upgrade'
      - 'up' - bring up the network with docker-compose up
      - 'down' - clear the network with docker-compose down
      - 'restart' - restart the network
      - 'generate' - generate required certificates and genesis block
      - 'upgrade'  - upgrade the network from v1.0.x to v1.1
    -c <channel name> - channel name to use (defaults to "mychannel")
    -t <timeout> - CLI timeout duration in seconds (defaults to 10)
    -d <delay> - delay duration in seconds (defaults to 3)
    -f <docker-compose-file> - specify which docker-compose file use (defaults to docker-compose-cli.yaml)
    -s <dbtype> - the database backend to use: goleveldb (default) or couchdb
    -l <language> - the chaincode language: golang (default) or node
    -i <imagetag> - the tag to be used to launch the network (defaults to "latest")
    -v - verbose mode
  byfn.sh -h (print this message)
Typically, one would first generate the required certificates andgenesis block, then bring up the network. e.g.:

        byfn.sh generate -c mychannel
        byfn.sh up -c mychannel -s couchdb
        byfn.sh up -c mychannel -s couchdb -i 1.1.0-alpha
        byfn.sh up -l node
        byfn.sh down -c mychannel
        byfn.sh upgrade -c mychannel
Taking all defaults:
        byfn.sh generate
        byfn.sh up
        byfn.sh down

执行：./byfn.sh generate
      ./byfn.sh up


2.3 调用智能合约query接口
docker exec -it cli bash
export CHANNEL_NAME=mychannel
执行查询命令：
peer chaincode query -C $CHANNEL_NAME -n mycc -c '{"Args":["query","a"]}'
上述命令为执行智能合约mycc的query方法，其参数为键“a”

2.4 调用智能合约invoke接口
peer chaincode invoke -o orderer.example.com:7050 --tls true --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C $CHANNEL_NAME -n mycc --peerAddresses peer0.org1.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt --peerAddresses peer0.org2.example.com:7051 --tlsRootCertFiles /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt -c '{"Args":["invoke","a","b","10"]}'

上述功能为执行智能合约mycc的invoke接口，即a向b转入10.

## 3.构建第一个应用
cd fabric-samples/fabcar

fabcar是官方提供的一个简单的使用区块链存储汽车数据的应用示例。每辆汽车有一个key值，例如CAR0、CAR1...，存储的数据包括洗车的颜色、厂商、车主等，通过应用可以增加汽车，转移汽车的所有权等。

以下为运行该应用的步骤，所以有操作均在fabcar目录下进行：
3.1创建区块链网络
运行脚本：./startFabric.sh
上述脚本默认指定使用go语言的智能合约，./startFabric node则使用node版本的智能合约。
该脚本已经构建好了一个基本的Fabric区块链网络，并加载fabcar智能合约。该合约在fabric-samples/chaincode/fabcar。
运行docker ps命令查看构建的区块链网络由哪些结节组成。

3.2安装fabcar应用程序依赖
执行命令:npm install

3.3登记管理员
执行命令:node enrollAdmin.js

3.4注册和登记user1
执行命令:node registerUser.js

3.5执行查询
执行命令:node query.js

该命令会查询出链上的所有汽车资产。
如果能够正确输出查询结果，则网络搭建完成。

## 4.区块浏览器搭建

该应用需要以下条件：
nodejs 8.11.x
PostgreSQL 9.5 or greater
apt-get install jq

4.1Postgresql数据库安装
https://www.cnblogs.com/zhaojonjon/p/7682187.html

4.2数据库初始化
 	cd blockchain-explorer/app/persistence/fabric/postgreSQL/db
执行以下命令：
su postgres
psql -v dbname=fabricexplorer -v user=hppoc -v passwd=123456 -f ./explorerpg.sql ;
psql -v dbname=fabricexplorer -v user=hppoc -v passwd=123456 -f ./updatepg.sql

4.3修改配置
cd blockchain-explorer/app，修改explorerconfig.json文件中的数据库配置。

{
  "persistence": "postgreSQL",
  "platforms": ["fabric"],
  "postgreSQL": {
    "host": "127.0.0.1",
    "port": "5432",
    "database": "fabricexplorer",
    "username": "hppoc",
    "passwd": "123456"
  },
  "sync": {
    "type": "host",
    "platform": "fabric",
    "blocksSyncTime": "3"
  }
}

cd blockchain-explorer/app/platform/fabric，修改config.json文件中fabric-path为本机的路径。

4.4构建应用

cd blockchain-explorer

npm install

cd blockchain-explorer/app/test

npm install

npm run test

cd blockchain-explorer/client/

npm install

npm test -- -u --coverage

npm run build


4.5运行应用

修改blockchain-explorer/app/explorerconfig.json如下：

"sync": {
    "type": "host"
 }

cd blockchain-explorer/

./start.sh 启动区块浏览器服务

访问 http://localhost:8080.

./stop.sh 停止区块浏览器服务

./syncstart.sh 同步区块 

./syncstop.sh停止同步区块



