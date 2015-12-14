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

I] Trust Keys are established and stored in the "Trust Pool" which is a seperate memory-only structure I developed soley for use with trust keys. This 