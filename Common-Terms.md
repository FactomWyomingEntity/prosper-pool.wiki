Here is a list of definitions of words that are used throughout the wiki. If you do not understand what a term/word means in the context of the pool or mining, feel free to submit an issue, and it will be added here.

# Definitions

- [Hash-Rate](#hash-rate) 
- [Target](#target)
- [Difficulty](#difficulty)
- [pDiff](#pdiff)
- [Share](#share)
- [Job](#job)
- [Reference Miner](#reference-miner)
- [Channel](#channel)
- [User vs Miner](#user-vs-miner)


## Hash-Rate

An amount of lxr hashing operations per second

## Target

8 byte hexadecimal value that comes from the top 8 bytes of the lxr(oprhash+nonce).The higher the target, the more difficult that target is.

## Difficulty

Difficulty is a floating-point number that can describe the amount of work needed to generate a given target.  The difficulty is proportional to the hash rate, meaning a target with difficulty 2 requires twice as many hashes (on average) as a target with difficulty1.  All difficulty numbers are related to a base difficulty 1, which is arbitrarily chosen.

## pDiff

pDiff is the base difficulty for determining the difficulty of work submitted to a mining pool.  pDiff is currently set at0xffff000000000000, which is about 32K h/s for 2s of work.  All difficulty reported by the pool is in relation to pDiff.  Meaning a difficulty of100 is 100x the work of pDiff.

## Share

A share is a proof of work found by a miner that has a high enough Target that the pool will accept it. When the pool accepts the share, it does not mean it will submit it to the Factom network, as the share target is always lower than the network’s. The accepting of shares is to account for a miner’s work.

## Job

A block is a generic Pegnet block with a set of winners and rewards. A Job is the last pegnet block on the network that has not been built on top of yet, and therefore we can mine in the hopes of winning the block.

## Reference Miner

Refers to the first public pegnet solo miner: https://github.com/pegnet/PegNet

## Channel

In GoLang a channel is a mechanism to send a message from 1 internal process to another. Many of the processes in the pool will sit idle unless they receive an external message over a channel.  This design choice creates an event based system.

## User vs Miner

A miner is a single `prosper-miner` process connected to the pool. A miner belongs to a user, and a User can have many miners. The User is the account associated with an entity that has signed up for the pool and operates miners.
