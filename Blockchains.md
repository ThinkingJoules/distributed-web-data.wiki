# What is a blockchain
An append only log of state changes that can be read from the beginning to find the current state of the virtual machine. I say virtual machine instead of database because the machine can make rules around valid state-transitions, and so certain log entries can be rejected by the machine. This machine is run on a bunch of different nodes, who participate in some sort of consensus mechanism. Put all this together and you have a way for a bunch of computers to agree not only on state, but also a serialized order of events and updates.

# When to use it
There are a couple reasons.
* Avoid the double spend problem. (Blockchains make it trivial to detect double spends, since the alternative is trying to find all the state manually do attempt to uphold this rule).
  * Money - Someone can't spend the same money to two people at once.
  * Reputation - Someone can't retract (repudiate) statements from the record. (In this sense they can't fully delete it from the record, they might mark it as deleted in a state transition, but everyone can still see some said X at Y time and later retracted it).
* You need a permissionless data set. Anyone who follows the protocol (VM rules) can participate.
  * Permissionless is a thorny and vague term. See [ways to think of permissionless]() for meanings.

# When not to use it
* Data contains personally identifiable information (PII).
* Corollary to the above point: You want to be able to remove state from the total system.
* Almost always, just use a regular database.

# Performance
Blockchains will always have performance considerations. There is a single underlying reason to use blockchains: Consensus on the state of the VM.
So performance requires looking at different consensus mechanisms in blockchains. There are many flavors that is beyond the scope of this wiki page. It really depends what type of 'Proof Of __' you are doing. I view everything through Proof of Stake, since even proof of work, you have 'staked' your money in miners. There is lots of nuance of course, and PoW vs PoS is hotly debated to which is more 'secure'. I think that is unanswerable until you can agree on the biggest threat angle. 
For the context of non-monetary blockchains like what will probably be needed for data in the distributed web, I don't think being attacked is much of a threat, due to the fact there is (hopefully) not going to be a token to provide easily liquid and extractable value.
## Basic tradeoffs
Performance and Decentralization are on a spectrum. Most modern PoS consensus mechanisms can have finality of a transaction in 1-30 seconds. WAY faster than Bitcoin's 10 minutes. 
The main difference is in the communication complexity. O(N^2) vs O(N) vs O(1). Working from left to right is also a scale of how many people can participate in the consensus (VM rules verification). Most popular PoS chains use O(N^2). I know of one example of O(N) (Harmony Blockchain) and one example of O(1) (Avalanche Blockchain).
O(N^2) protocols have an upper limit of around 300 nodes (validators) before the communication complexity begins to impact the transaction finality latency. O(1) are theoretically unlimited, or in other words, the latency is bound by hardware/networking constraints.
## Throughput
The transaction throughput is in the thousands per second for most of the newer PoS protocols (and quite high compared to Bitcoin's 7TPS). I think Avalanche is one of the highest at around 7,000 TPS. In their [whitepaper](https://assets.website-files.com/5d80307810123f5ffbb34d6e/6009805681b416f34dcae012_Avalanche%20Consensus%20Whitepaper.pdf) they tested without signature verification (expensive cryptography) and we able to get closer to 20k TPS. 
**So at this point, the most performant consensus protocols are limited by signature verification and NOT consensus.**