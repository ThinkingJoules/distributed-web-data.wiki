# Isn't this impossible?
I'm perhaps playing with semantics a bit. So let me explain.
## Context
This would be for non-monetary VMs. Something closer to blockchain as a database. There is no 'wallet' as there is no exchange of tokens allowed.
## Tokenless
Given the context, I would want the core protocol permissionless and [accessible](https://github.com/ThinkingJoules/linked-data-thoughts/wiki/Permissionless-vs-Accessible). Acquiring tokens to pay txn fees or use the network is **NOT** accessible enough for my use case.
## Spam protection
Use a PoW function and some protocol defined threshold to act as a transaction fee to aid in spam prevention/excessive state growth. Not sure on a PoW algo for this, if we want to allow phones to generate work (for txns) in a reasonable time (I think RandomX would work on phones too? Have to check).
## Validators and stake
I would use a fair and accessible PoW function such as [RandomX](https://github.com/tevador/RandomX) for giving validators 'stake' to avoid any sort of [Sybil attacks](https://en.wikipedia.org/wiki/Sybil_attack). Basically, the consensus would be PoS, but the stake is **generated** by way of PoW! This gets around the need for acquiring tokens directly. Like most PoS systems, Validators 'put stake' in a validation period and earn a reward if they meet some sort of uptime requirement during said period. So I would envision the mining of your stake (really it is just some bits at this point) to happen before you start validating. You then 'reward' the entire stake to their NodeID if they met the uptime. Reading through the chain, you could then determine their 'total' stake and get a distribution of 'heavier' nodes. This would be the Sybil protection. We could add some sort of decay function so early nodes don't always have a ton of stake, since they would have had more time to accrue more work. Could also add slashing or any other mechanism to help add ways to sink stake away so it isn't such a one-way process.
## Consensus
I would currently adapt the [Snow Consensus](https://assets.website-files.com/5d80307810123f5ffbb34d6e/6009805681b416f34dcae012_Avalanche%20Consensus%20Whitepaper.pdf) since they have the most scalable protocol for number of validators (therefore most accessible if you wanted to actively validate) and throughput.
## Security
Security can be measured by way of opportunity cost associated with not mining Monero or anything else that does have a token, and uses the RandomX PoW.
Basically, as long as Monero or something with easier extractable value than a system without tokens, the only attack vector is someone burning money just to mess with the system. Having a really slow decay rate can help here, as there will be a couple of high stake (trust) anchors for whomever started the system. Need to explore more on how and what failure modes there are for things with highly skewed stake.

# Special class of blockchains?
Since I'm describing something that looks and acts like a regular blockchain, but it doesn't have tokenomics (since it's tokenless), is this really a blockchain? At this point blockchains are synonymous with a token denominated thing. Since this is more of a database, is it perhaps better to go with a new name to avoid the connotations of blockchains (ICO's, scams, etc)? Not sure, it is exactly blockchain in format, so it is less accurate in other ways. Tokenless Blockchain is most accurate, and that is achieved through Proof of Staked Work (PoSW)? Interested in thoughts.
