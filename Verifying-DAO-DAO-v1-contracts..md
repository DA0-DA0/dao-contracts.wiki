Just because a DAO is viewable on the DAO DAO webpage doesn't mean
that it is using the DAO DAO smart contracts. A malicious smart
contract that implements the same interface as the DAO DAO contracts
would appear, for all intents and purposes, as a regular DAO.

If you're planning on doing anything mission critical with a DAO DAO
DAO you should consider verifying it is using the correct smart
contracts. Here is how:

1. Write down the address of the DAO.

   This can be found either in the "Addresses" section of the DAO page
   or in the URL.

2. Configure `junod`.

   This will allow you to query the Juno blockchain directly. You can
   find instructions for getting `junod` installed
   [here](https://docs.junonetwork.io/validators/getting-setup).

3. Clone and build the
   [dao-contracts](https://github.com/DA0-DA0/dao-contracts) git
   repository.

   To clone, [install
   git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git),
   and then run:

   ```
   git clone https://github.com/DA0-DA0/dao-contracts.git
   ```

   To build, [install docker](https://docs.docker.com/get-docker/),
   and then run:

   ```
   docker run --rm -v "$(pwd)":/code \
    --mount type=volume,source="$(basename "$(pwd)")_cache",target=/code/target \
    --mount type=volume,source=registry_cache,target=/usr/local/cargo/registry \
    cosmwasm/workspace-optimizer:0.12.6
   ```

   from inside the dao-contracts directory.

Having finished those first three steps, there should be a number of
`.wasm` files in the `artifacts/` directory inside dao-contracts. DAO
DAO DAOs are constructed out of three contracts:

1. A core contract: `cw_core.wasm`.
2. A proposal contract: `cw_proposal_single.wasm`.
3. A voting power contract. If token based voting is being used,
   this contract will be `cw20_staked_balance_voting.wasm`. If
   non-token based voting is being used this contract will be
   `cw4_voting.wasm`.

To verify that our DAO is using the contracts from the dao-contracts
git repo, for each contract, we will:

1. Download the contract's code from the Juno blockchain.
2. Compare the contract's code to the code that we built locally.

If the two programs have the same code it means that the contract is
what we expect. If they are different, something may be amis.

To start, we'll collect the addresses of all our contracts. The
address from earlier corresponds to the `cw-core` contract. We can ask
that contract for the other addresses running:

```
junod query wasm contract-state smart <DAO_ADDRESS> '{"dump_state":{}}'
```

Make sure to replace `<DAO_ADDRESS>` above with the address you wrote
down earlier. Once you run this you ought to get a response that looks
something like this:

```
data:
  admin: juno1jv65s3grqf6v6jl3dp4t6c9t9rk99cd83d88wr
  config:
    automatically_add_cw20s: true
    automatically_add_cw721s: true
    description: A Juno SubDAO in charge of organizing and running Hack Juno.
    image_url: https://cloudflare-ipfs.com/ipfs/bafybeibnuzc52kmcu4c5pxxwkr3vyp34gsrdomlvw3e66w4ltidr2v4oxi
    name: Hack Juno
  pause_info:
    Unpaused: {}
  proposal_modules:
  - juno139tumjnzrsu4td5pk8jz5d4sllcnj7f5ut2ld3ja8q3cd4hudyjsd8uuh4
  version:
    contract: crates.io:cw-core
    version: 0.1.0
  voting_module: juno145cessdvpguc8alqwgf27qhny9ysz44n34h7d54z3uc9w6vcr8qsex42tm
```

Here, the `voting_module` field corresponds to the voting power
contract we will verify against and the address under
`proposal_modules` corresponds to the `cw_proposal_single` contract.

To download the code associated with a contract, first determine the
code ID that contract was instantiated with by checking the value of
the `code_id` field after running:

```
junod query wasm contract <CONTRACT_ADDRESS>
```

Then, download that contract's code by running:

```
junod query wasm code <CODE_ID> check.wasm
```

Finally, compare the shasum of the two wasm files. If the shasums are
the same, the contract is the one you expect. To compute a shasum, run:

```
shasum <WASM_FILE>
```

## An example

To crystallize things, lets walk through an example and verify a test
Hack Juno DAO with the address
`juno1g325q3ddaxk943s52z9ejac4envfje98y0pnfw7lpnmxxdwdyw2sum2jgg`. This
example assumes you have already followed steps 1 through 3 above.

First, we'll query the DAO to get its module's addresses:

```
$ junod query wasm contract-state smart juno1g325q3ddaxk943s52z9ejac4envfje98y0pnfw7lpnmxxdwdyw2sum2jgg '{"dump_state":{}}'
data:
  admin: juno1jv65s3grqf6v6jl3dp4t6c9t9rk99cd83d88wr
  config:
    automatically_add_cw20s: true
    automatically_add_cw721s: true
    description: A Juno SubDAO in charge of organizing and running Hack Juno.
    image_url: https://cloudflare-ipfs.com/ipfs/bafybeibnuzc52kmcu4c5pxxwkr3vyp34gsrdomlvw3e66w4ltidr2v4oxi
    name: Hack Juno
  pause_info:
    Unpaused: {}
  proposal_modules:
  - juno139tumjnzrsu4td5pk8jz5d4sllcnj7f5ut2ld3ja8q3cd4hudyjsd8uuh4
  version:
    contract: crates.io:cw-core
    version: 0.1.0
  voting_module: juno145cessdvpguc8alqwgf27qhny9ysz44n34h7d54z3uc9w6vcr8qsex42tm
```

From this we determine that our voting module contract address is
`juno145cessdvpguc8alqwgf27qhny9ysz44n34h7d54z3uc9w6vcr8qsex42tm` and
our proposal module contract address is
`juno139tumjnzrsu4td5pk8jz5d4sllcnj7f5ut2ld3ja8q3cd4hudyjsd8uuh4`.

Next, we'll verify the voting module contract against the
`cw4_voting` contract:

```
$ junod query wasm contract juno145cessdvpguc8alqwgf27qhny9ysz44n34h7d54z3uc9w6vcr8qsex42tm
address: juno145cessdvpguc8alqwgf27qhny9ysz44n34h7d54z3uc9w6vcr8qsex42tm
contract_info:
  admin: juno1g325q3ddaxk943s52z9ejac4envfje98y0pnfw7lpnmxxdwdyw2sum2jgg
  code_id: "429"
  created: null
  creator: juno1g325q3ddaxk943s52z9ejac4envfje98y0pnfw7lpnmxxdwdyw2sum2jgg
  extension: null
  ibc_port_id: ""
  label: DAO_Hack Juno_cw4-voting
$ junod query wasm code 429 check.wasm
Downloading wasm code to check.wasm
$ shasum check.wasm
9a33c618ebd172fcb063a55b9c1e2e2afbde36c1  check.wasm
$ shasum dao-contracts/artifacts/cw4_voting.wasm
9a33c618ebd172fcb063a55b9c1e2e2afbde36c1  dao-contracts/artifacts/cw4_voting.wasm
```

From the above sequence of commands we can see that the two shasums
are the same. That means this DAO is using the correct voting module!
To finish this verification you should check the proposal module and
the DAO contract itself using the same steps as above.

## Verifying voting modules

Before we can be sure that our contracts are valid we also need to
verify that our voting module is using the correct underlying
contract. For token based DAOs, staking is used to determine voting
power, this corresponds to the
[cw20_stake](https://github.com/DA0-DA0/dao-contracts/tree/main/contracts/cw20-stake)
contract. For non-token based DAOs, the
[cw4_group](https://github.com/CosmWasm/cw-plus/tree/main/contracts/cw4-group)
contract is used.

### cw4_group

To verify a cw4_group contract, first find it's address by running:

```
junod query wasm contract-state smart <VOTING_ADDRESS> '{"group_contract":{}}'
```

Then, follow the same docker build steps from above but using the
[cw-plus](https://github.com/CosmWasm/cw-plus) git repo. Compare the
contract's code to the `cw4_group.wasm` file.

### cw20_stake

To verify a cw4_group contract, first find it's address by running:

```
junod query wasm contract-state smart <VOTING_ADDRESS> '{"staking_contract": {}}'
```

Then, verify the contract against the `cw20_stake.wasm` file in
`dao-contracts/artifacts`.
