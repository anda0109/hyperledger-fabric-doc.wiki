# Hyperledger Fabric Model

This section outlines the key design features woven into Hyperledger Fabric that fulfill its promise of a comprehensive, yet customizable, enterprise blockchain solution:

这一章节对Hyperledger Fabric的关键设计进行概述，实现了全面且可定制的区块链解决方案：

Assets — Asset definitions enable the exchange of almost anything with monetary value over the network, from whole foods to antique cars to currency futures.

资产 - 资产定义可以通过网络交换几乎任何具有货币价值的东西，从整个食品到古董车到货币期货。

Chaincode — Chaincode execution is partitioned from transaction ordering, limiting the required levels of trust and verification across node types, and optimizing network scalability and performance.

Chaincode - Chaincode执行与事务排序分开，限制了跨节点类型所需的信任和验证级别，并优化了网络可扩展性和性能。

Ledger Features — The immutable, shared ledger encodes the entire transaction history for each channel, and includes SQL-like query capability for efficient auditing and dispute resolution.

分类帐功能 - 不可变的共享分类帐为每个通道编码整个事务历史记录，并包括类似SQL的查询功能，以便进行有效的审计和争议解决。

Privacy — Channels and private data collections enable private and confidential multi-lateral transactions that are usually required by competing businesses and regulated industries that exchange assets on a common network.

隐私 - 渠道和私人数据收集实现了私密和机密的多边交易，这些交易通常是在共同网络上交换资产的竞争企业和受监管行业所要求的。

Security & Membership Services — Permissioned membership provides a trusted blockchain network, where participants know that all transactions can be detected and traced by authorized regulators and auditors.

安全和成员服务 - 允许的会员资格提供可信的区块链网络，参与者知道所有交易都可以由授权的监管机构和审计员检测和跟踪。

Consensus — A unique approach to consensus enables the flexibility and scalability needed for the enterprise.

共识 - 达成共识的独特方法可实现企业所需的灵活性和可扩展性。

# Assets

Assets can range from the tangible (real estate and hardware) to the intangible (contracts and intellectual property). Hyperledger Fabric provides the ability to modify assets using chaincode transactions.

资产可以从有形（房地产和硬件）到无形资产（合同和知识产权）。Hyperledger Fabric提供使用链代码事务修改资产的功能。

Assets are represented in Hyperledger Fabric as a collection of key-value pairs, with state changes recorded as transactions on a Channel ledger. Assets can be represented in binary and/or JSON form.

资产在Hyperledger Fabric中表示为键值对的集合，状态更改记录为Channel 分类帐上的事务。资产可以用二进制和/或JSON格式表示。


You can easily define and use assets in your Hyperledger Fabric applications using the Hyperledger Composer tool.

您可以使用Hyperledger Composer工具在Hyperledger Fabric应用程序中轻松定义和使用资产。

# Chaincode

Chaincode is software defining an asset or assets, and the transaction instructions for modifying the asset(s); in other words, it’s the business logic. Chaincode enforces the rules for reading or altering key-value pairs or other state database information. Chaincode functions execute against the ledger’s current state database and are initiated through a transaction proposal. Chaincode execution results in a set of key-value writes (write set) that can be submitted to the network and applied to the ledger on all peers.

Chaincode是定义资产或资产的软件，以及修改资产的交易指令; 换句话说，这是业务逻辑。Chaincode强制执行读取或更改键值对或其他状态数据库信息的规则。Chaincode函数针对分类帐的当前状态数据库执行，并通过事务提议启动。Chaincode执行导致一组键值写入（写入集），可以提交给网络并应用于所有对等方的分类帐。

# Ledger Features

The ledger is the sequenced, tamper-resistant record of all state transitions in the fabric. State transitions are a result of chaincode invocations (‘transactions’) submitted by participating parties. Each transaction results in a set of asset key-value pairs that are committed to the ledger as creates, updates, or deletes.

Chaincode是定义资产或资产的软件，以及修改资产的交易指令; 换句话说，这是业务逻辑。Chaincode强制执行读取或更改键值对或其他状态数据库信息的规则。Chaincode函数针对分类帐的当前状态数据库执行，并通过事务提议启动。Chaincode执行导致一组键值写入（写入集），可以提交给网络并应用于所有对等方的分类帐。

The ledger is comprised of a blockchain (‘chain’) to store the immutable, sequenced record in blocks, as well as a state database to maintain current fabric state. There is one ledger per channel. Each peer maintains a copy of the ledger for each channel of which they are a member.

分类帐由区块链（“链”）组成，用于以块的形式存储不可变的顺序记录，以及用于维护当前结构状态的状态数据库。每个频道有一个分类帐。每个对等方为其所属的每个通道维护一个分类帐的副本。

# Some features of a Fabric ledger:

Query and update ledger using key-based lookups, range queries, and composite key queries

Read-only queries using a rich query language (if using CouchDB as state database)

Read-only history queries — Query ledger history for a key, enabling data provenance scenarios

Transactions consist of the versions of keys/values that were read in chaincode (read set) and keys/values that were written in chaincode (write set)

Transactions contain signatures of every endorsing peer and are submitted to ordering service

Transactions are ordered into blocks and are “delivered” from an ordering service to peers on a channel

Peers validate transactions against endorsement policies and enforce the policies

Prior to appending a block, a versioning check is performed to ensure that states for assets that were read have not changed since chaincode execution time

There is immutability once a transaction is validated and committed

A channel’s ledger contains a configuration block defining policies, access control lists, and other pertinent information

Channels contain Membership Service Provider instances allowing for crypto materials to be derived from different certificate authorities

使用基于密钥的查找，范围查询和组合密钥查询来查询和更新分类帐
使用丰富查询语言的只读查询（如果使用CouchDB作为状态数据库）
只读历史记录查询 - 查询密钥的分类帐历史记录，启用数据源方案
事务包括以链代码（读取集）读取的键/值的版本以及以链代码（写入集）编写的键/值
交易包含每个认可对等方的签名，并提交给订购服务
交易按顺序排列，并从订购服务“交付”到渠道上的同行
同行根据认可政策验证交易并执行政策
在附加块之前，执行版本控制检查以确保自链码执行时间以来读取的资产的状态未发生更改
一旦事务被验证并提交，就存在不变性
通道的分类帐包含定义策略，访问控制列表和其他相关信息的配置块
通道包含成员资格服务提供程序实例，允许从不同的证书颁发机构派生加密材料

See the Ledger topic for a deeper dive on the databases, storage structure, and “query-ability.”

有关数据库，存储结构和“查询能力”的更深入了解，请参阅Ledger主题。

# Privacy

Hyperledger Fabric employs an immutable ledger on a per-channel basis, as well as chaincode that can manipulate and modify the current state of assets (i.e. update key-value pairs). A ledger exists in the scope of a channel — it can be shared across the entire network (assuming every participant is operating on one common channel) — or it can be privatized to include only a specific set of participants.

In the latter scenario, these participants would create a separate channel and thereby isolate/segregate their transactions and ledger. In order to solve scenarios that want to bridge the gap between total transparency and privacy, chaincode can be installed only on peers that need to access the asset states to perform reads and writes (in other words, if a chaincode is not installed on a peer, it will not be able to properly interface with the ledger).

When a subset of organizations on that channel need to keep their transaction data confidential, a private data collection (collection) is used to segregate this data in a private database, logically separate from the channel ledger, accessible only to the authorized subset of organizations.

Thus, channels keep transactions private from the broader network whereas collections keep data private between subsets of organizations on the channel.

To further obfuscate the data, values within chaincode can be encrypted (in part or in total) using common cryptographic algorithms such as AES before sending transactions to the ordering service and appending blocks to the ledger. Once encrypted data has been written to the ledger, it can be decrypted only by a user in possession of the corresponding key that was used to generate the cipher text. For further details on chaincode encryption, see the Chaincode for Developers topic.

See the Private Data topic for more details on how to achieve privacy on your blockchain network.

Security & Membership Services
Hyperledger Fabric underpins a transactional network where all participants have known identities. Public Key Infrastructure is used to generate cryptographic certificates which are tied to organizations, network components, and end users or client applications. As a result, data access control can be manipulated and governed on the broader network and on channel levels. This “permissioned” notion of Hyperledger Fabric, coupled with the existence and capabilities of channels, helps address scenarios where privacy and confidentiality are paramount concerns.

See the Membership Service Providers (MSP) topic to better understand cryptographic implementations, and the sign, verify, authenticate approach used in Hyperledger Fabric.

# Consensus

In distributed ledger technology, consensus has recently become synonymous with a specific algorithm, within a single function. However, consensus encompasses more than simply agreeing upon the order of transactions, and this differentiation is highlighted in Hyperledger Fabric through its fundamental role in the entire transaction flow, from proposal and endorsement, to ordering, validation and commitment. In a nutshell, consensus is defined as the full-circle verification of the correctness of a set of transactions comprising a block.

Consensus is achieved ultimately when the order and results of a block’s transactions have met the explicit policy criteria checks. These checks and balances take place during the lifecycle of a transaction, and include the usage of endorsement policies to dictate which specific members must endorse a certain transaction class, as well as system chaincodes to ensure that these policies are enforced and upheld. Prior to commitment, the peers will employ these system chaincodes to make sure that enough endorsements are present, and that they were derived from the appropriate entities. Moreover, a versioning check will take place during which the current state of the ledger is agreed or consented upon, before any blocks containing transactions are appended to the ledger. This final check provides protection against double spend operations and other threats that might compromise data integrity, and allows for functions to be executed against non-static variables.

In addition to the multitude of endorsement, validity and versioning checks that take place, there are also ongoing identity verifications happening in all directions of the transaction flow. Access control lists are implemented on hierarchical layers of the network (ordering service down to channels), and payloads are repeatedly signed, verified and authenticated as a transaction proposal passes through the different architectural components. To conclude, consensus is not merely limited to the agreed upon order of a batch of transactions; rather, it is an overarching characterization that is achieved as a byproduct of the ongoing verifications that take place during a transaction’s journey from proposal to commitment.

Check out the Transaction Flow diagram for a visual representation of consensus.