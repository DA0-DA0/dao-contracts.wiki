# Proposal Hooks Interactions

With the implementation of v1, DAO proposal modules can now feature hooks that notify another contract on a change of status in a proposal e.g. from `passed` to `executed` or when a user votes.

To prevent malicious hook contracts from locking it `cw-proposal-single` will automatically remove hooks that fail to execute the first time they fail. Hook authors should take care to write reliable hooks.

## Vote Hooks

Vote hooks fire whenever a vote is cast.

## Proposal Hooks

### New Proposal Hook
This hook is fired when a new proposal hook is created and simply provides the `id` of the proposal in its message.

### Proposal Status Changed Hook
This hook is fired when a proposal changes status. A state machine with all the transitions between proposal statuses can be seen below:

![voting-flow](https://user-images.githubusercontent.com/46447937/175436458-f8f32d6f-a23c-438d-9661-86b081f24a57.png)


