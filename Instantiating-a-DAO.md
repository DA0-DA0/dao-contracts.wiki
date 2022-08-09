To instantiate a DAO you will need to:

1. Build the contracts.
2. Upload the contracts to a CosmWasm blockchain.
3. Craft an instantiate message.
4. Instantiate the DAO via our CosmWasm admin template.

For an automatically updating guide on doing this, see our [`deploy_local.sh`](https://github.com/DA0-DA0/dao-contracts/blob/main/scripts/deploy_local.sh#L38-L43) script.

## Building the contracts.

Install [docker](https://www.docker.com/) and run this from the root of the [dao-contracts](https://github.com/DA0-DA0/dao-contracts) repository:

```
docker run --rm -v "$(pwd)":/code \
  --mount type=volume,source="$(basename "$(pwd)")_cache",target=/code/target \
  --mount type=volume,source=registry_cache,target=/usr/local/cargo/registry \
  --platform linux/amd64 \
  cosmwasm/workspace-optimizer:0.12.6
```

## Storing the contracts.

Take a moment to consider what configuration you'd like your DAO to have and then store the appropriate contracts. Two popular DAO configurations look like this:

1. Token based DAO with cw20 token staking. ![image](https://user-images.githubusercontent.com/30676292/182299299-3bba2ed7-b453-4ead-a829-3543d79adcba.png)
2. Non-token based DAO with multisig style membership. ![image](https://user-images.githubusercontent.com/30676292/182299359-80a044e3-bd83-420b-bcbe-6eea57d37b4c.png)

The titles on the boxes there correspond to the contracts that make up those configurations. So, if you'd like one of those configurations exactly (but why would you, you're reading the advanced instantiation docs), you can store those contracts. Otherwise, you'll want to think about the configuration you want and swap out the needed parts.

For example, if you wanted native token staking you'd want to replace `cw20-staked-balances-voting` with `cw-native-staked-balance-voting` in the token based DAO diagram.

To store the contracts you'll end up running something that looks like this:

```
junod tx wasm store artifacts/cw_native_staked_balance_voting.wasm  --from ekez --fees 1200000ujunox --gas auto --gas-adjustment 2
```

Consult the documentation of whatever blockchain you're using on the precise details.

Juno is a nice blockchain and has docs [here](https://docs.junonetwork.io/smart-contracts-and-junod-development/tutorial-erc-20/compile#uploading). You can find docs about installing `junod` [here](https://docs.junonetwork.io/validators/getting-setup). For RPC nodes, at the time of writing I recommend using `https://rpc.uni.juno.deuslabs.fi:443` for testnet and `https://rpc-juno.itastakers.com:443` for mainnet.

## Crafting an instantiate message.

Explaining how to do this from first principles is far beyond this scope of this wiki page. If you have never instantiated a contract before, I'd recommend starting by walking through [this](https://docs.junonetwork.io/smart-contracts-and-junod-development/tutorial-erc-20) tutorial, then read through the "JSON conversion" section of [these](https://docs.daodao.zone/docs/recipes/executing-smart-contracts#json-conversion) DAO DAO docs.

Once you understand how contract instantiation works you'll just need to make an instantiate message for your DAO. Two useful resources:
1. [This](https://github.com/DA0-DA0/dao-contracts/blob/main/scripts/deploy_local.sh#L85) section of our `deploy_local.sh` script which instantiates a DAO using `junod`.
2. The [DAO DAO webpage](https://daodao.zone) will show the JSON message being used to instantiate the DAO on the review page of proposal creation if you press the "Show Instantiate Message" button.

---

🌱 When constructing the instantiate message for modules, the resulting message must be base64 encoded when placed into the `msg` field of the `ModuleInstantiateInfo`. For example, if your instantiate message was `{"foo": 10}` you would set the `msg` field to `eyJmb28iOiAxMH0=` as that is the base64 encoding of the instantiate message.

---

## Instantiating the DAO via our CosmWasm admin template.

To allow DAOs to [migrate](https://docs.cosmwasm.com/docs/1.0/smart-contracts/migration/) their core contracts we instantiate them via the [`cw-admin-factory`](https://github.com/DA0-DA0/dao-contracts/tree/341844f8f96db6b0a9de1f98d7f00ef382e9c88f/contracts/cw-admin-factory) contract.

![image](https://user-images.githubusercontent.com/30676292/182301829-70c8848d-7a21-435d-9f3f-35baf21a2cc4.png)

This contract is reasonably straightforward to use. Just put together your instantiate message, base64 encode it, and send it to the factory contract's [`InstantiateContractWithSelfAdmin`](https://github.com/DA0-DA0/dao-contracts/blob/341844f8f96db6b0a9de1f98d7f00ef382e9c88f/contracts/cw-admin-factory/src/msg.rs#L10-L18) method.

If you'd like to use the ones we use in the DAO DAO frontend it's `juno1a4ups3462sscvdk5ydw3mf56690n6n3cwaju0jllh52cnes4mdhspl5gp6 ` on the Juno testnet and `juno1eeqgsjyqxcscpxwa6ut36py8vfpu6hxrwy62n2vgu8ud72wa9pyqv38q7y` on the Juno mainnet. Otherwise, you can totally store it yourself.
