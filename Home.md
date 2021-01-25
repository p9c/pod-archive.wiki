# Welcome to ParallelCoin Wiki

## Phase One of Plan 9 (Plan 9 from Crypto Space Hard Fork)

Phase one is both the debut of the developers and administrators working on the project, their current career thesis, and aiming to render the ParallelCoin blockchain up to date as a simple payment network with limited currency issuance, and improving security against malicious miners and promoting maximal wide distribution of the tokens to improve the 'currency area' driving adoption.

- long division based proof of work (CPUs have the fastest dividers)
- shorter block times - 68 seconds (to improve distribution with big miner userbase)
- 9 different, prime based parallel block schedules with proportional rewards (to reduce timing attack surface)
- multicast based mining control system for mining farms (preshared keys just like wifi)
- cross platform GUI wallet with access to all necessary features (windows, mac, linux, bsd at first, then android and iOS)

## Phase Two of Plan 9 (You will be assimilated)

In short words, phase two is building a proof of work and causality based, weakly asynchronous distributed system with modular, versioned, extensible components standing in place of a transaction execution engine.

(Synchrony is required for issuance control of tokens only, not for transactions, thus 'weakly asynchronous')

In addition we will be seeking to collaborate with projects building open source, security audited hardware, detached signers, offline mesh network systems that can maintain transaction throughput in areas with temporary outages of service, with integrating into current exchange systems from ATMs to exchanges, and ultimately negotiating contracts with gaming and online application developers to integrate this system into at least part of theirs.

Further regarding the mesh - without access to a current chain the nodes can form a new, temporary chain, that functions across the mesh and whatever network connections *do* work, and when connectivity returns, the nodes then publish the record into the global network. The voucher based system that allows VPN function can potentially fill in with novation added to it for an even more weakly connected mesh.

Also note, that 'compute' as I use it here just means 'work' and by work everything from checking a transaction builds on a valid previous transaction, to serving up a virtual reality collaborative environment, to using the network to obfuscate the path of traffic for large scale adversaries, to storing files to relaying streaming video and propagating it to unlimited scale.

- switch to edwards curves for all security-related hash functions
- gotiny, or some similar binary codec, will replace all binary coding for inter-node messages and block and transaction formats
- change from elliptic curve to Schnorr signatures
- eliminate the transaction processing scripting engine and replace it with a versioned API format that moves execution to optional part of node function
- separate signature checking from state playback so fast nodes can specialise in the execution, while others merely certify blocks
- mining no longer regulates the production of blocks, only the issuance of tokens. Instead of only the fungible base DUO token, there is tokens that grant limited time (number of blocks, as in from the issuance control) right to sign in various capacities for various things. Mainly immediate finalising of transactions and of blocks. Blocks are produced by nodes that have valid block production tokens, transactions are done by those who hold transaction tokens, and so on as the number of APIs running on the network grows. There is no trust in timestamps, even still, and nodes will reject blocks that are dated wrong in their view. This may sometimes lead to a bit of forking and blocks that produce such rejected stamps will be deprioritised by nodes that see this view, mitigating bad behaviour in minting by forking them off the chain (and it applies to false rejectors too, as it can go both ways).
- blocks are scheduled by nodes calling the turn of the next node in line, and then voting when the node's exceeded a time limit and the next in line is called. With the number of nodes in the network this non-consensus information (of time passing) is transmuted into an election for the opinion that the time has passed, and we can say that this is asynchronous, and only token issuance is synchronous.
- blocks are composed entirely of just the transactions and a signature and previous block reference, there is no version or extra nonsense. 
- instead of a compiler and virtual machine to run complex transaction types, these are modules that run as independent executables (easy to contain also therefore) that a node will automatically download, compile and deploy if the user sets the node to do this and has provided the node the signing key behind the token granting this permission.
- by eliminating stake as a regulator of behaviour, instead we replace it with an identity. Before you can mine or validate or compute, you have to register an identity. This identity is required when operating the functions the token enables. The identity has a record of bad behaviour reports, and both reported identities and identities that are reporting nodes to be faulty when other nodes majority disagree is a bad behaviour, and with each block a small amount is added to the score, and each bad behaviour causes a loss of days worth of additional score, and because it's all recorded, a node that is falsely giving bad behaviour reports on other nodes, their reports turn around and apply to them (yay hammurabi). 

  In this way the field of validators is open, but will form marketplaces on-chain surrounding the mineable tokens, as some users may specialise in mining these tokens, or DUO, or validating, or computing. Computing is another thing. For each type of transaction API, eg validating is just one, but each other type of compute, tied to the message types involved (transactions). Nodes will have configuration to set a price to pay for the type of transactions they run compute for, as well as the possibility of buying them to trade, either between tokens or for DUO currency. In this way also the system will cope better with changing ratios of compute and validation, and total magnitude of the number of network participants.
- the new system will be 100% Go, and 100% based on source code only, only the initial spore installer is in binary form and rebuilds itself to run.
- the spore shell system underpins the mechanism for arbitrarily upgradeable transaction processing (which scripting is one solution for), and ideally eventually one of the modules in the system will be creating a namespace and hosting all the modules and weighting their priority of storage by their demand, as well as a security audit mechanism that automates the discovery and security warning for a given module.
- the spore shell, the new 'wallet', which basically runs apps that do things on the network, eventually grows into a complete runtime and app delivery platform, and then also, its own development environment platform, and, well, the sky is the limit but the idea is to replace all centralised systems with entirely decentralised, open systems, from court archives and estates to proof of ownership of property tied to cryptographically secured micro markings and other machine readable proofs, to interest bearing deposits, to exchanges, to marketplaces.
- this is not a 'panacaea' system but rather an attempt to build a distributed system framework that eliminates the need for anyone to roll anything again when it's already been done and polished. What *we* as Plan 9 Crypto will build on it, will be things that are essential to things for us, so we make the nice fast chain, the framework, we build a few of our own things like chat, social networks, etc, but the overall goal is we are building the technology that everyone will inevitably adopt:

### YOU WILL BE ASSIMILATED!!!