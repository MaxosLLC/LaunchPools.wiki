# LaunchPool design doc

This document explains the details related to LaunchPools. Feel free to contribute.

### Problem

Methods for funding startups are suboptimal for investors. SPACs, being the recent trend,
has shown that people don't care much about the underlying company. 

### Glossary

##### Stake: an amout of certain token that will be used to finance a pool.
##### Pool: synonim to launchpool. Keeps tracks of all stakes, commitments and times.
##### Investor: entity whose money will be staked and committed to a pool.
##### Beneficiary: entity that is looking to raise funding.
##### Proposal: terms and conditions of a funding. 

### Out of scope

- Non stable coins. (We only allow stablecoins for now).
- Giving rewards out to investors.
- Yield on stakes.

### Solution

Initially, a launchpool is created by a beneficiary. It specifies a min and max commitment
amount, a set of allowed tokens and an expiration time. With the pool created, and
before the expiration time is reached, investors are allowed to `stake` their coins (transfer
to the LaunchPool contract from their balance). The order in which stakes are received is
important, as it will determine eventual participation and rewards. 

When the total staked amount in the pool surpasses `minCommitment` amount, the pool
becomes elegible for `committing` to proposals. Proposals are made by beneficiaries, and
they contain the terms and conditions for investors' participation on funding. For
the current version, proposals are purely an off-chain entity. For each pool, only one
proposal can be active at any point in time. Investors are then given the opportunity to
`commit` their stakes to the proposal based in the order in which they were added.
This means that for hot deals, not everyone who staked will have the chance to participate.

If the LaunchPool stakes reach the desired amount, all 
the committed funds are transfered to the beneficiary, all the unused stakes
are returned, and the LaunchPool closes. If no proposal ever obtains
the minimum desired amount, all stakes are returned and the LaunchPool
is closed as well.

### Security Considerations

Oh man. Too many:

1. Contract might be buggy and trap peoples moneys.
2. Contract admin misplaces their private key.
3. Contract admin has their private key stoken.
4. Ethereum gets hacked.
5. User's metamaks or wallet gets hacked.
6. Our backend server gets hacked.


### Questions:

1. What is min/maxCommitment? Is it the total amount for a proposal to pass, the min amount
that a user can commit, or the min staked amount before proposals can be put to vote?