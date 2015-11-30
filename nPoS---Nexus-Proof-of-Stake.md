Nexus 2.0: Introducing Final Testnet Release for nPoS
If all goes well and I see network functioning properly, then I can move to release. I'd say a good week's worth of data should sufficiently cover to my levels of veracity.

Let me recap what Nexus Proof of Stake has settled into as far as features:

A] Block Average Using Following Weighted Averages Equation. Total blocks to search back is 5.
![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2FDifficulty.png&t=558&c=vh4xbT3KB5oa2g)

B] Coinstake Transaction Marked with Fibonacci Byte Series

C] Coinstake Transaction cannot be produced independent of a block. This prevents the common issue in Proof of Stake with network forking and syncing issues related to Staking, as in with Nexus, Stake blocks will always be produced on the main chain.

D]Interest Rate Calculations using ln(x) function for Variable Interest:

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2FInterest.png&t=558&c=6M-JJm2R8oIo1A)

The Interest Rates are exclusive to Trust Keys, which means, your interest rate is 0.5% when you do not have a trust key, it increases on following curve to 3% after 1 year of continued staking.

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2FInterest-graph.png&t=558&c=HXSsiqTQEdnIqQ)


E] Block Hash Calculated by nNonce with Energy Efficiency Threshold Described by this equation:

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2Fthreshold.jpg&t=558&c=MEJAGk6F7Xn1qg)

This allows staking to find a hash that satisfies your current weight, and prevents anyone from having more computing power from having any advantage as if you try to search to quickly, your blocks will be rejected for not satisfying the energy efficiency threshold.

F] Weight is calculated into your target and determined by this Equation:

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2Fweights.png&t=558&c=inPKHx3U_vWzaw)

G] Goodbye Stake Modifier. This was in previous versions of Proof of Stake due to its aid in security dealing with the "loose" coinstake transaction that is produced independent of blocks by finding a "kernel" that creates a secondary hash to meet the stake difficulty requirements. Stake searching was done by searching back in time from coinstake/block timestamp to find a "hash" that meets difficulty.

H] Total Coins Staking doesn't just influence how easy it is to find a Proof of Stake hash, it also determines how low your energy threshold is. This means that if you have more Niro up to the "MAX_STAKE_AMOUNT", you can search with up to 8 nNonce / Second which allows energy efficiency, and also regulation in the block production. The Required Energy Threshold is modeled from this Equation:

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2FRequired.png&t=558&c=3sc86drW8bH36g)

Your weight directly influences your required energy threshold, or exactly how quickly you are able to search for a block hash that meets the current difficulty. This is much safer than calculating it in the hash, as the hash even at consistent targets can vary in their difficulty to find, which means that regulating the time differences between different weights using the block hash is very inconsistent resulting in insecure staking, even under higher difficulty.

I] Trust Keys are established and stored in the "Trust Pool" which is a seperate memory-only structure I developed soley for use with trust keys. This allows this pool to add or remove blocks from a trust key to determine the age and root of the Trust Key.

J] Two Transaction Types for Staking, The Trust Transaction and the Genesis Transaction. The Genesis transaction is the very first transaction that the network has seen with given trust key. It must adhere to the rules of Genesis Transactions, and be accepted into the Trust Pool to create the Trust Key. Trust Transactions then must use the hash of the Trust Key which is combined from GenesisBlock (first block trust key created), nTime (time of block), vchPubKey (binary data of public key), hashGenesisTx (hash of the Genesis Transaction) as the first input previous output in order to verify that Trust Transaction is tied to given Genesis Transaction, so that it cannot be manipulated. The Genesis Transaction marks the root of the Trust Key to determine its age and interest rates.

Weight for a Genesis Transaction Versus a Trust Transaction Follow These two curves. You can see that the Genesis Transaction Weight takes up to 90 days to reach full, as to where a Trust transaction builds your weight up in your Trust Key, to be maintained as long as the trust key doesn't expire. Genesis Transaction weights reset every new Genesis Transaction.

![](https://ip.bitcointalk.org/?u=http%3A%2F%2Fnexusniro.com%2Fbinaries%2Ftestnet%2Fweight-graph.jpg&t=558&c=13MILPt39v4e9g)

Note the Green is Trust Weight, and the Blue is Genesis Weight. Genesis Weight Expires after Genesis Transaction, Trust Weight Builds every Trust Block created by given Trust Key.

K] Trust Transactions cannot be created before Minimum Interval, or what this means is that a Trust Transaction can only be produced every X blocks (5 blocks for this testnet) in order to be validated by the network. This prevents the Trust Key holder from being able to create a chain comprised solely of Trust Blocks, or to attempt to build up Genesis or Trust Weight in order to attack as they will find their limitations after the Genesis Transaction.

L] Trust Weight and Trust Interest builds the longer you stake, and expires after the given trust key reaches its expiration time. This means that a Trust Key must continue to service the network to maintain their trust and therefore the benefits of having that trust. This testnet has the Trust Key Expiration set to 1 Day.



Following will list additional features in Nexus 2.0 on top of Nexus Proof of Stake:
A] Transactions Require 3 Confirmations.

B] RPC commands available "dumprichlist", "getaddressbalance", "getglobaltransaction"

C] Fast Sync Enhanced [to be even faster]

D] Block Signature using Signature Hash generated from extra fields in block header to seal all block data into the block and signature.

E] Addresses are displayed for Mined, Trust, and Genesis Transactions rather than previously displayed (n/a).