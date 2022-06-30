## Overview

The multiple choice proposal module allows users to create proposals that have multiple custom choices to vote on (vs. single choice, which only allows the options 'Yes', 'No', and 'Abstain.')

This proposal module can be configured with one of two "voting strategies": either "[first-past-the-post](https://en.wikipedia.org/wiki/First-past-the-post_voting)", or "[ranked-choice](https://ballotpedia.org/Ranked-choice_voting_(RCV))". As opposed to single choice proposals, both of these voting strategies require a quorum to be met in order for proposals to pass. With first-past-the-post voting, after the quorum is met, the option with the highest amount of voting power is selected. With ranked-choice voting, users may rank their choices in order of preference, and if there is a candidate with the majority of the first choice votes, they are the automatic winner. If not, the candidate with the least first-preference votes is eliminated, and the corresponding second-preference votes are promoted. This process is repeated until there is a candidate that wins a majority. 

Every multiple choice proposal will also have a "None of the Above" option. This is analogous to "Abstain" in single-choice voting and allows proposals with only unfavorable options to be rejected.

A multiple choice proposal will also always be rejected if the quorum is unmet or if there is a tie.

## Module Design

A user may create a multiple choice proposal with an `ExecuteMsg::Propose` message: 

```    /// Creates a proposal in the governance module.
    Propose {
        /// The title of the proposal.
        title: String,
        /// A description of the proposal.
        description: String,
        /// The multiple choices.
        choices: MultipleChoiceOptions,
    }
```

`MultipleChoiceOptions` is a wrapper type around a vector of `MultipleChoiceOptions`: 

```
pub struct MultipleChoiceOption {
    pub description: String,
    pub msgs: Option<Vec<CosmosMsg<Empty>>>,
} 
```

Upon proposal creation, the `MultipleChoiceOptions` will be validated into `CheckedMultipleChoiceOptions`: 

```
pub struct CheckedMultipleChoiceOption {
    // This is the index of the option in both the vote_weights and proposal.choices vectors.
    // Workaround due to not being able to use HashMaps in Cosmwasm.
    pub index: u32,
    pub option_type: MultipleChoiceOptionType,
    pub description: String,
    pub msgs: Option<Vec<CosmosMsg<Empty>>>,
    pub vote_count: Uint128,
}
```

The `MultipleChoiceOptions.into_checked()` method will append a multiple choice option to the options vector in order to represent the "None of the Above" choice. The "index" member in the option struct denotes the given option's position in the options vector. This allows an option index to be used to select a vote in execute_vote: 

```
pub struct MultipleChoiceVote {
    // A vote indicates which option the user has selected.
    pub option_id: u32,
}
```

as well as for the proposal's vote counts to be incremented by index:   

```
pub struct MultipleChoiceVotes {
    // Vote weights is a vector of integers indicating the vote weight for each option
    // (the index corresponds to the option).
    pub vote_weights: Vec<Uint128>,
}
```



