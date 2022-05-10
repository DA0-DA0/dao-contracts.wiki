Every member of a DAO DAO DAO has a voting weight. Members may take
positions on proposals. The job of the DAO DAO voting system is then
to determine:

1. How to assign weights to members.
2. The status of a proposal given the positions taken on it.

## Assigning weights

In DAO DAO weights are a function of time. A DAO's [voting
contract](https://github.com/DA0-DA0/dao-contracts/wiki/DAO-DAO-v1-Contracts-Design#the-voting-contract)
is a function that takes a member's address and a time and returns
their voting power at that time.

Voting weight being a function of time is important because in most
DAOs voting weight is assigned based on the amount of a governance
token you own. Governance tokens are typically transferable. For
example, Alice could vote on a proposal and then transfer those tokens
to Bob. To prevent double voting using Bob's tokens, the DAO needs to
know how many tokens each member had at the time of a proposal's
creation.

Most tokens do not store information about token balances over
time. To make DAO DAO DAO's compatible with all [cw20
tokens](https://github.com/CosmWasm/cw-plus/tree/main/contracts/cw20-base)
we require that tokens are staked with the DAO.

### Staking

In order to get voting power in a DAO DAO DAO governance tokens need
to be staked. This staking is handled by our [staking
contract](https://github.com/DA0-DA0/dao-contracts/tree/main/contracts/stake-cw20).

To stake tokens, an owner of a DAO's governance tokens sends those
tokens to the DAO's staking contract. The staking contract then makes
a note of how many tokens the sender has sent, and when those tokens
were sent. Voting power contracts then query this staking contract to
determine how much voting power an address has at a given time.

Flash loan attacks occur when an attacker takes out a large loan to
purchase many governance tokens and uses those tokens to preform a
hostile takeover of a DAO. The nature of flash loans is that the loan
only lasts for one block (the smallest unit of time on a blockchain).

To prevent flash loan attacks our staking contract does not reflect
staked balances until one block after those tokens have been
staked. For example, if Alice staked 10 tokens on block N queries for
their voting power would not reflect those 10 new tokens until block
N+1.

### Multisigs

Some DAO DAO DAOs don't want to use tokens for determining governance
power. In this case they may opt to use multisig style voting. In this
voting configuration member's and their weights are determined at the
time of the multisig's creation. They are then only modifiable via
governance proposals.

In this voting configuration voting power is still a function of
time. The [cw4-group
contract](https://github.com/CosmWasm/cw-plus/tree/main/contracts/cw4-group)
is used to provide this information.

## Proposal status

Generally speaking, there are three states that a proposal may be in:
open, passed, and closed. All proposals begin as open and during that
time may be voted on by DAO members. Once sufficient votes have come in
to either pass or fail that proposal the proposal's status changes and
voting closes. There are two ways the passing threshold for a DAO DAO
proposal may be specified:

1. An absolute percentage.
2. A quorum requirement and passing threshold.

Percentages may either be "majority" or a particular percentage.

### Absolute percentage

If a proposal's threshold is an absolute percentage then a proposal
passes when that percentage of all voting weight has voted yes for the
proposal. In the case of a majority percentage passing a proposal is
considered passed if the following is true:

```
yes_votes * 2 > total_possible_votes
```

In the case of a non-majority passing percentage a proposal is
considered passed if the following is true:

```
yes_votes >= total_possible_votes * passing_percentage
```

Note that in the non-majority case the condition for passing is `>=`
whereas in the majority case it is `>`. We made this design decision
after much internal discussion becase it seems to match how one would
intuitively expect a voting system to work.

### Quorum and threshold

For many DAOs absolute percentage style voting might be sub-optimal
because it requires high voter turnout for a proposal to pass. If a
DAO is large and has many voters it may be hard to rally enough voter
turnout to pass a proposal.

To address this we also support quorum style voting. The quorum is the
percentage of voters that must turn out for a proposal to be
considered. One that percentage has been reached passing is then
determined by comparing the passing percentage and the number of votes
cast.

For a majority threshold:

```
yes_votes * 2 > total_vote_turnout
```

For a non-majority threshold:

```
yes_votes >= total_vote_turnout * passing_percentage
```

Quorum is considered to be met if:

```
total_vote_turnout >= total_possible_votes * quorum
```

The code for doing these calculations can be found in proposal modules
and in the [voting
package](https://github.com/DA0-DA0/dao-contracts/blob/41898e17ab4f8f4d67b7217927656a3623661dd9/packages/voting/src/voting.rs).
