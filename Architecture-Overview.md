# Architecture Overview

This page provides an in-depth overview of the projects that make up the main Union repository. This page aims to ensure that auditors and contributors are familiar with Union's projects and how these projects work together.

## Projects

While the Union repo hosts many projects, the projects below comprise our core infrastructure.

- **The Union Node (`uniond`)** - Our CosmosSDK-based node built on top of [CometBLS].
- **Unionvisor** - A supervisor for the `uniond` binary, ensuring it is updated correctly.
- **Galois** - The Union prover, used to conduct zero-knowledge proofs.
- **Voyager** - A relayer between Union's projects and its counterparties.

### The Union Node

The Union Node, often called by its binary `uniond`, is our CosmosSDK-based node running [CometBLS] for consensus.

You can find information on how to run and build `uniond` in the [`uniond`][uniond] project root.

The Union Node is running [our fork of the cosmos-sdk][unionlabs/cosmos-sdk]. In our fork of the cosmos-sdk, we have implemented [epoch staking](https://github.com/unionlabs/union/discussions/14), [CometBLS], and the bn254 signature scheme.

#### Testing & QA

The Union Node contains a basic go test suite to ensure our cryptographic primitives are functioning and that the app/modules build successfully.

We also supply several linting tools via Nix commands in [`uniond/uniond.nix`](https://github.com/unionlabs/union/blob/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/uniond/uniond.nix)

### Unionvisor

Inspired by programs such as [cosmovisor](https://github.com/cosmos/cosmos-sdk/tree/d0f23440bb043bac7d9eeacf2318fa5f1eeea76c/tools/cosmovisor), Unionvisor monitors and performs upgrades of the `uniond` binary. It is designed in order to work with reproducibly built _bundles_ of `uniond` binaries.

You can find information on how to run and build Unionvisor in the [`unionvisor`][unionvisor] project root.

#### Testing & QA

The project files contain extensive test data to simulate upgrades within our cargo test suite.

### Galois

Galois, the Union prover, can be found in the [`galoisd`][galois] project root. 

CLI definitions: [`galoisd/cmd/galoisd`](https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/galoisd/cmd/galoisd).

The GRPC interface definitions: [`galoisd/grpc/api/v1`](https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/galoisd/grpc/api/v1)

#### Testing & QA

Minimal testing for non-adjacent blocks can be found in [`galoisd/pkg/lightclient/nonadjacent/circuit_test.go`](https://github.com/unionlabs/union/blob/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/galoisd/pkg/lightclient/nonadjacent/circuit_test.go).

### Voyager

Our relayer that integrates with Galois, optimised for relaying ZK proofs.

> **Warning**
> Voyager is pending a major rewrite. The current implementation can be found in the [`voyager`][voyager] project root.

#### Testing & QA

Voyager has minimal testing for converting between events.

# Primary Workflows

Besides running our binaries, there are several workflows to be aware of to understand how our products work together.

This section will walk you through those workflows and help you understand what parts of the codebase they touch.

## Opening a Connection

An IBC connection and channel need to be opened before transactions between Union and its counterparties can begin. This can be accomplished by interfacing with the Voyager following the workflow below.

These steps will demonstrate opening a connection between a local Union and Ethereum devnet.

> **Note**
> This documentation aims to provide a code walk-through alongside the execution of the commands to open a channel. See our tutorial for [how to open a channel](https://docs.union.build/sdk/advanced/open-a-channel) for more information.

### Creating Clients

Before creating a connection and channel to conduct transactions, Voyager needs to be made aware of the client networks. This can be done with the `client create` sub-command of Voyager:

```sh
# Create a union client
relayer client create union ethereum08-wasm \
    --on union-devnet \
    --counterparty ethereum-devnet \
    --evm-preset minimal

# Create an evm client
relayer client create evm cometbls \
    --on ethereum-devnet \
    --counterparty union-devnet
```

The `client create` command has two sub-commands used above: `union ethereum08-wasm` and `evm cometbls`.

This will use the call the [`create_client`](https://github.com/unionlabs/union/blob/5e8d2bdf5fac55b8505e44565a6fb4e5b687163e/relayer/src/chain.rs#L166-L170) function implemented by both `Union` and `Evm`. This function will contact the Union or Ethereum chain to get a client ID unique to the respective network.

The entry-point for the `client create` command can be found [here](https://github.com/unionlabs/union/blob/5e8d2bdf5fac55b8505e44565a6fb4e5b687163e/relayer/src/main.rs#L124-L177). After this point, the command follows this sequence diagram:

```mermaid
sequenceDiagram
    participant Union
    participant Relayer
    participant Evm

    par Create WASM Client
        Relayer->>+Union: create_client
        Union-->>-Relayer: client_id
    and Create IBC Handler Instance
        Relayer->>+Evm: create_client
        Evm-->>-Relayer: client_id
    end
```

With the client ID retrieved, the connection handshake can begin.

### Connection Handshake

To start the connection handshake, we can use the `connection open` sub-command of Voyager.

```sh
relayer connection open \
    --to-chain union-devnet \
    --to-client 08-wasm-0 \
    --from-chain ethereum-devnet \
    --from-client cometbls-new-0
```

 The example above creates a connection to the Union devnet from the Ethereum devnet. 

<!-- TODO: Elaborate on this process. It's details aren't captured by the sequence diagram and the process itself is complex and lengthy. -->
This will start the process of collecting state data from both chains, submitting a proof request to Galois, and relaying the chain state and proof between networks. While relaying this data, a connection attempt is made and confirmed.

The entry-point for this command is [here](https://github.com/unionlabs/union/blob/5e8d2bdf5fac55b8505e44565a6fb4e5b687163e/relayer/src/main.rs#L180-L210). After this point, the command follows this sequence diagram:

```mermaid
sequenceDiagram
    participant Union
    participant Relayer
    participant Evm

		note over Union, Evm: connection handshake

    Relayer->>+Evm: MsgConnectionOpenInit
    Evm-->>-Relayer: connection_id

    Relayer->>+Union: MsgConnectionOpenTry
    Union-->>-Relayer: <<success>>

    Relayer->>+Evm: MsgConnectionOpenAck
    Evm-->>-Relayer: <<success>>

    Relayer->>+Union: MsgConnectionOpenConfirm
    Union-->>-Relayer: <<success>>
```

Once success has been reported, the IBC connection is established.

### Channel Handshake

Finally, a channel needs to be opened for the transaction to be conducted.

To start a channel handshake, you can use the `channel open` sub-command of Voyager. 

```sh
relayer channel open \
    --from-chain union-devnet \
    --from-connection connection-1 \
    --from-port wasm.CONTRACT_ADDRESS \
    --to-chain ethereum-devnet \
    --to-connection connection-2 \
    --to-port transfer
```

<!-- TODO: Elaborate on this process. It's details aren't captured by the sequence diagram and the process itself is complex and lengthy. -->
Similar to the `connection open` sub-command, the `channel open` sub-command will collect state data from both chains, submit a proof request to Galois, and relay the chain state and proof between networks.

The entry-point of this command can be found [here](https://github.com/unionlabs/union/blob/5e8d2bdf5fac55b8505e44565a6fb4e5b687163e/relayer/src/main.rs#L213-L287). After this point, the command follows this sequence diagram:

```mermaid
sequenceDiagram
    participant Union
    participant Relayer
    participant Evm

		note over Union, Evm: channel handshake

    Relayer->>+Evm: MsgChannelOpenInit
    Evm-->>-Relayer: channel_id

    Relayer->>+Union: MsgChannelOpenTry
    Union-->>-Relayer: <<success>>

    Relayer->>+Evm: MsgChannelOpenAck
    Evm-->>-Relayer: <<success>>

    Relayer->>+Union: MsgChannelOpenConfirm
    Union-->>-Relayer: <<success>>
```

Once success has been reported, the IBC channel is established.

## Instantiating Union's ICS20 Contract

Voyager and our bridged transactions depend on our [ICS20] contract being deployed and instantiated via the `uniond` wasm module.

In our devnet, we use nix to deploy our [ICS20] transfer and [ping-pong](https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/cosmwasm/ucs00-pingpong) contract through our [devnet genesis](https://github.com/unionlabs/union/blob/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/networks/genesis/devnet.nix). However, after the contract is deployed - it still needs to be instantiated with the following command:
 
```sh
# Instantiate the contract
uniond tx wasm instantiate 1 \
  '{"default_timeout":10000,"gov_contract":"union1jk9psyhvgkrt2cumz8eytll2244m2nnz4yt2g2","allowlist":[]}' \
  --label blah \
  --from alice \
  --gas auto \
  --keyring-backend test \
  --gas-adjustment 1.3 \
  --amount 100stake \
  --no-admin \
  --chain-id union-devnet-1 \
  -y

# Check for success
uniond query wasm list-contracts-by-code 1 | yq '.contracts[-1]' --raw-output
```

## Sending Transactions

There are two main transaction workflows: Cosmos → Ethereum and Ethereum → Cosmos.

### Cosmos → Ethereum

To start a transaction from Cosmos to Ethereum, you can use the wasm command that we [import](https://github.com/unionlabs/union/blob/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/uniond/app/app.go#L203) into `uniond`.

We use the `tx wasm execute` sub-command of `uniond` to call the ICS20 contract we have deployed.

> **Note**
> The `channel` value comes from the channel IDs established by the channel handshake.*

```sh
uniond tx wasm execute \
  union14hj2tavq8fpesdwxxcu44rty3hh90vhujrvcmstl4zr3txmfvw9s3e9fe2 \
  '{"transfer":{"channel":"channel-7","remote_address":"be68fc2d8249eb60bfcf0e71d5a0d2f2e292c4ed"}}' \
  --amount 100stake \
  --from alice \
  --keyring-backend test \
  --chain-id union-devnet-1 \
  --gas 10000000 \
  -y
```

### Ethereum → Cosmos

To conduct a transaction from Ethereum to Cosmos, Voyager can be used to initiate the transaction. This can be done with the `transfer` sub-command.

The entry point for the transfer command can be found [here](https://github.com/unionlabs/union/blob/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/relayer/src/main.rs#L317-L365).

```sh
relayer transfer \
  --from ethereum-devnet --to union-devnet \
  --amount 10 \
  --denom "transfer/channel-0/stake" \
  --receiver union1jk9psyhvgkrt2cumz8eytll2244m2nnz4yt2g2 \
  --source-port transfer \
  --source-channel channel-0
```

Following the execution of this command, we'll call into the [`relayer::chain::evm::Evm::transfer()`](https://github.com/unionlabs/union/blob/4a595b6003eb3e7ae0a9413d85b2a8327c4387b7/relayer/src/chain/evm.rs#L247-L287) function which is responsible for calling the `send_transfer` function of our [ICS20] contract.

## Galois Proofs

Galois proofs are initiated by Voyager as part of the [`relayer::chain::cosmos::Ethereum::update_counterparty_client()`](https://github.com/unionlabs/union/blob/2fb5a687ae4f89438ae4e1b68356ca868c0a0ca0/voyager/src/chain/cosmos.rs#L708-L1050) function. The `update_counterparty_client()` function is called from three places:

1. Multiple times in the connection handshake.
2. Multiple times in the channel handshake.
3. Once in the `relay_packets()` function that is part of the `relay` sub-command of Voyager.

This section will walk through the interaction between Voyager and Galois.

### Galois Request

Before a proof can be conducted a [`ProveRequest`] must be constructed. A [`ProveRequest`] is made from a vote, and a trusted and untrusted commit.

The [`ProveRequest`] is constructed from the signatures and metadata of the most recent signed commit of the Cosmos chain.

Until we support validator set drift, the trusted and untrusted commit are the same. This commit is made up of: the list of validators, the list of signatures, and a bitmap indicating if the validators signed or not.

The vote is constructed from information about the block and chain from the commit.

The [`ProveRequest`] is then submitted to [Galois][galois] which conducts the proof and returns a [`ProveResponse`].

### Galois Response

The [`ProveResponse`] contains a zero-knowledge proof, a trusted and untrusted validator set root.

The [`ProveResponse`] is then used in combination with the most recent signed Cosmos commit to construct a `cometbls::header::Header`. The `SignedHeader` is built from information form the commit, and combined with the untrusted validator set and zero-knowledge poof to form the `Header` which is submitted to [`update_client()`](https://github.com/unionlabs/union/blob/2fb5a687ae4f89438ae4e1b68356ca868c0a0ca0/voyager/src/chain/evm.rs#L667-L706) to update the EVM via the IBC contract.

[ICS20]: https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/cosmwasm/cw20-ics20 
[CometBLS]: https://docs.union.build/architecture/cometbls
[uniond]: https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/uniond
[unionlabs/cosmos-sdk]: https://github.com/unionlabs/cosmos-sdk
[unionvisor]: https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/unionvisor 
[voyager]: (https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/relayer)
[galois]: https://github.com/unionlabs/union/tree/014d85e6201ba4d0c940af30ecc69eeeb146bdb8/galoisd
[`ProveRequest`]: https://github.com/unionlabs/union/blob/1cd311d04f14788ae1b3f5438d01eda54cabc958/galoisd/proto/api/v1/galois.proto#L27-L31
[`ProveResponse`]: https://github.com/unionlabs/union/blob/1cd311d04f14788ae1b3f5438d01eda54cabc958/galoisd/proto/api/v1/galois.proto#L33-L37