# fabric-samples之fabcar学习理解
## fabcar下各文件说明
> enrollAdmin.js     invoke.js       package.json    query.js        registerUser.js    startFabric.sh

## 1、startFabric.sh

`#!/bin/bash`

`#`

`# Copyright IBM Corp All Rights Reserved`

`#`

`# SPDX-License-Identifier: Apache-2.0`

`#`

`# Exit on first error`

`set -e`

`# don't rewrite paths for Windows Git Bash users`

`export MSYS_NO_PATHCONV=1`

`starttime=$(date +%s)`

`LANGUAGE=${1:-"golang"}#运行脚本第一个参数为指定智能合约语言，例如startFabric.sh node，未指定参数默认为使用golang智能合约`

`CC_SRC_PATH=github.com/fabcar/go`

`if [ "$LANGUAGE" = "node" -o "$LANGUAGE" = "NODE" ]; then`

        `CC_SRC_PATH=/opt/gopath/src/github.com/fabcar/node`

`fi`

`# clean the keystore`

`rm -rf ./hfc-key-store`

`# launch network; create channel and join peer to channel`

`cd ../basic-network`

`# 启动基本网络，一个CA节点、一个Oderer节点、一个Peer节点`

`./start.sh`

`# Now launch the CLI container in order to install, instantiate chaincode`

`# and prime the ledger with our 10 cars`

`#启动CLI容器用于安装和实例化chaincode（智能合约）`

`docker-compose -f ./docker-compose.yml up -d cli`

`#安装fabcar智能合约`

`docker exec -e "CORE_PEER_LOCALMSPID=Org1MSP" -e "CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp" cli peer chaincode install -n fabcar -v 1.0 -p "$CC_SRC_PATH" -l "$LANGUAGE"`

`#实例化fabcar智能合约`

`docker exec -e "CORE_PEER_LOCALMSPID=Org1MSP" -e "CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp" cli peer chaincode instantiate -o orderer.example.com:7050 -C mychannel -n fabcar -l "$LANGUAGE" -v 1.0 -c '{"Args":[""]}' -P "OR ('Org1MSP.member','Org2MSP.member')"`

`sleep 10`

`#调用fabcar智能合约的initLedger函数初始化数据`

`docker exec -e "CORE_PEER_LOCALMSPID=Org1MSP" -e "CORE_PEER_MSPCONFIGPATH=/opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/peerOrganizations/org1.example.com/users/Admin@org1.example.com/msp" cli peer chaincode invoke -o orderer.example.com:7050 -C mychannel -n fabcar -c '{"function":"initLedger","Args":[""]}'`

`printf "\nTotal setup execution time : $(($(date +%s) - starttime)) secs ...\n\n\n"`

`printf "Start by installing required packages run 'npm install'\n"`

`printf "Then run 'node enrollAdmin.js', then 'node registerUser'\n\n"`

`printf "The 'node invoke.js' will fail until it has been updated with valid arguments\n"`

`printf "The 'node query.js' may be run at anytime once the user has been registered\n\n"`


## 2、package.json

`{
    "name": "fabcar",

    "version": "1.0.0",

    "description": "Hyperledger Fabric Car Sample Application",

    "main": "fabcar.js",

    "scripts": {

        "test": "echo \"Error: no test specified\" && exit 1"

    },

    "dependencies": {

        "@google-cloud/vision": "^0.21.0",

        "fabric-ca-client": "unstable",

        "fabric-client": "unstable",

        "grpc": "^1.14.1"

    },

    "author": "Anthony O'Dowd",

    "license": "Apache-2.0",

    "keywords": [

        "Hyperledger",

        "Fabric",

        "Car",

        "Sample",

        "Application"

    ]

}`
该文件定义了应用需要依赖的node模块。

## 3、enrollAdmin.js

登录用户admin到ca服务器。

## 4、registerUser.js

注册并登录用户user1

## 5、query.js

使用用户user1调用智能合约mycc的query接口查询区块链上a的值。

## 6、invoke.js

使用user1的身份调用智能合约mycc的invoke接口从a转账10给b。