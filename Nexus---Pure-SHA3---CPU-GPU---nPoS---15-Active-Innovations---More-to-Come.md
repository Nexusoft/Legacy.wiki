**Nexus is a movement led by a Software Architect / Engineer named Colin Cantrell. Nexus much more than just a decentralized P2P cryptocurrency network that utilizes advanced algorithms and methods for maintaining absolute security and robustness in an era of quantum computing environments. Our goal is the betterment of human kind through distributed computing and technological development.  We believe that human progress is made through enlightenment of the human race on topics of energy utilization, education, financial independence, food production, social/cultural tradition, religion/spirituality, and more.  Thus, Nexus is a decentralized P2P protocol that lays a foundation for the construction of a new way of life.**

SHA3
571 bit keys
Decentral Checkpoints
New difficulty adjustments
CPU + GPU fair mining
Distribution Reward System
Reward Curve
Time Clocks
10x faster then bitcoin
Interest
Trust Keys

**Advanced Security**
Bitcoin uses a maximum of 256 bits for the hashing using Secure Hashing Algorithm V2. The second point of 256 bit cryptography used in Bitcoin is that of the asymmetrical encryption used in the generation of receiving addresses, which puts the private keys to 256 bit output length, and the public keys after 2 rounds of SHA2 hashing and RIPEMD160 to 160 bit output length.
Niro uses 1024 bit hashing for block hashes using Skein and Keccak. 512 bit hashing for transaction hashes, and 256 bit hashing for address hashing.
The private keys that Niro uses are 571 bit giving Niro the strongest quantum resistance compared to any other coin so far developed.

**Decentralized Checkpoints**
Bitcoin checkpoints have to be hard coded into the program and compiled into new binaries to allow the blockchain to be secured before that given checkpoint.
Nexus has automated decentralized check-pointing in which all nodes agree on a given checkpoint every 60 minutes to consistently secure the chain from attackers.

**Difficulty**
Bitcoin checks the difficulty every 2 weeks to re-target based on the average block times.
Nexus retargets every block using an asymmetrical approach allowing the difficulty to rapidly deflate, but slowing increase to keep block production rate at its maximum while still providing security

**Mining**
The mining used in Bitcoin is searching for a 256 bit SHA2 hash of a given difficulty.
Nexus employs two Niro mining channels each using SHA3 functions skein and Keccak to produce an SK1024 hash. One channel is optimized towards GPU/FPGA/ASIC, while the other is optimized towards CPU miners with eventual GPU mining as the network grows and more users contribute development.

**Minting**
Bitcoin minting is regulated by the difficulty and the block reward halving which can cause issues of inflation / deflation if large amounts of computing power jump on and off the mining network.
Nexus has a reserve system built into it which release a small amount of Niro into reserves to be used in block production every minute. The makes the minting of Niro independent of block production rates or difficulty adjustments. This prevents a common problem known as “instamining”.

**No Fees**
Bitcoin is a deflationary currency, which means that it will slowly deflate once the mining has completed its complete distribution. This is due to bitcoins being able to be burned, and also prompts the need for transaction fees.
Nexus allow free Niro transactions and slight inflation for the miners to keep a stimulated mining industry keeping the network secure over time.

**Node Trust**
Nodes that carry and process the main chain blocks / transactions in Nexus are awarded a trust to each other in their trust keys. These keys contain the verifiable signature to ensure that the nodes that are honest in working on the main chain are awarded a larger weight in their votes. These votes carry weight to agree upon checkpoints and blocks that are produced, and can also carry a penalty if the node submits a vote with its trust that is in violation of the other trusted nodes.
Bitcoin has no such feature.

**Protocol**
Bitcoin uses an archaic, single threaded, synchronous protocol for handling the propagation of blocks and transactions.
Nexus uses what is termed the “Lower Level Protocol” which is multithreaded and load balanced across multiple threads to allow the fastest protocol responses possible. This reduced possibilities of stale blocks and increases the network’s transaction processing and accuracy. Using this template protocol there are many different protocols that are used by Nexus such as the Core LLP, Mining LLP, Messaging LLP, Sync LLP, Lite LLP, etc.

**Reversible Transactions**
Bitcoin transaction are final once sent out, there is no way to reverse it or know if your transaction is sent to an invalid address.
Nexus prevents these two issues by allowing reversible transactions, and 2 way signatures which prevent coins from being lost, or allow you to reverse it within the allowable time.  Users will set a reversible time limit on their wallets during which all outgoing transactions are reversible. Receiving wallets will know that the transaction is not complete and how much time is left for it to be. This will allow users who send coins to the wrong address claim them back, and help prevent scams.

**Rewards**
Bitcoin minting is controlled by block reward halving every 4 years which slowly reduces the block rewards over steps in time, to act as an exponential decay model in steps.
Niro uses radioactive decay equations to reduce the block reward every minute preventing shock to the market and mining industry when block rewards half.

**Syncless Wallets**
All Bitcoin wallets must synchronize the chain which can takes days at times depending on network load.
Niro uses the Node Trust and Lite LLP to allow nodes to verify their coin holdings by the relay network’s trust, compared to Bitcoin which it must be verified independently. This allows wallets to still verify their holdings, while allowing the system to remain decentralized as there will be layers of the network that hold varying degrees of trust to all carry different aspects of the transaction processing load.
Bitcoin time syncing uses a median time to synchronize the clocks to within a 4 hour minimum drift

**Timestamps**
Nexus has its own protocol dedicated to time keeping allowing the minimum drift to be 20 seconds

**More Info:**
Niro implements what is termed the “Core LLP”. This is responsible for the core time functions, as well asunifying the network to a single clock. It is always checking the clock’s current time against itself, to detect if the clock was changed. This happens either by a user’s manual adjustments, or by an operating system synchronizing with a global time server to bring their clocks back on track. This is due to a hardware limitation, where physical computers all see time slightly different from each other, causing their clocks to read very different times, even if synchronized.
This directed the design of the Unified Time System, that builds a moving average of their offset to the unified clock, checking their time to clock every 10 minutes. This keeps their offset adjusting to their clock’s drifting. This allows Coin Shield to synchronize the clocks to within a few seconds of each other, keeping difficulty adjustments smooth, preventing time warp attacks, and allowing time based securities to be developed around it.

**Transaction Processing**
Nexus Transactions process 10x faster than Bitcoin transactions.

**Useful Work**
Niro has a Prime channel for CPU miners which searches for Dense Prime Clusters, that will help number theorists determine the density of prime numbers larger than 308 digits on average. This is because Niro CPU miners are searching from an SK1024 hash, up to 2^64 integers past, to find a cluster that fits the given difficulty.

**Variable Interest**
Nexus Proof-of-Stake or nPoS allows variable staking depending on Trust Weight.  Trust Weight is gained over time by operating a Trust Node (a staking node).  As nodes develop more trust by staying online for longer periods of time, they also are rewarded higher staking rates.
