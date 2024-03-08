# Introduction

Since the beginning of `ibc-go`, native light client implementations that are embedded into the chain's code was the only way of developing a light client. These had a few downsides:

1. Light client code updates were only possible by doing a chain-upgrade.
2. It was hard to deploy a new light client code to a chain. Because for this, you would have to convince the chain to do an upgrade with your light client implementation. And this is harder than developing a light client.

The fact that IBC started to expand to the other ecosystems brought the need of having a way of uploading light client codes without needing to do a chain upgrade. This is exactly the purpose of `08-wasm` module which enables wasm smart contracts to be deployed.

# Architecture Overview

Before digging into the implementation details, let's see how wasm light client support is achieved.

The module uses `libwasmvm` under the hood which is developed for `CosmWasm`. The main difference between the traditional `CosmWasm` and wasm smart contracts is you can't run submessages in wasm smart contracts and you have a more strict querier which we will get into that later.

The module is very simple to integrate to. The smart contract is being called when a light client specific computation is needed to be done such as header or membership verification. Other than that, the `08-wasm` module handles all the internal routing and boilerplate itself. It provides an API for the light clients to implement which is passed into the contract as a message like how the regular `CosmWasm` functions.

TODO: mermaid

# Implementation Details

## API

There are read-only and read-write API's that are needed to be implemented. Read-write API's are called via using the `sudo` entrypoint while the read-only API's are being called via using the `query` entrypoint. The implementation should handle all the messages as if it's a regular `CosmWasm` contract. Here is an example:

```rust   
fn sudo(
    deps: DepsMut<Self::CustomQuery>,
    env: Env,
    msg: SudoMsg,
) -> Result<Binary, Error> {
    match msg {
       SudoMsg::VerifyMembership { ... } => {}
       SudoMsg::UpdateState { ... } => {}
       // ...other messages
    }
}

fn query(
    deps: Deps<Self::CustomQuery>,
    env: Env,
    msg: QueryMsg,
) -> Result<Binary, Error> {
    match msg {
        QueryMsg::VerifyClientMessage { ... } => { }
        QueryMsg::CheckForMisbehaviour { ... } => { }
    }
}
```



