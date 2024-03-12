# Introduction

Our Ethereum light client implementation follows the [Ethereum consensus specification](https://ethereum.github.io/consensus-specs/). This document aims to explain both the light client algorithm and the implementation details.

One thing to note when following the Ethereum consensus specification is that it is an iterative documentation. If the newer version does not add or change anything in a specific part of the specification, it means it is not changed.

This document will also be explaining each specific function of IBC and the flow.


## What we need to track?

We need to track multiple things in order to be able to verify the state of Ethereum:
1. Ethereum chain configuration: fields such as `seconds_per_slot` and `fork_parameters` is crucial for us to be able to do computation. They are not meant to be changed unless there is an upgrade in Ethereum. We will cover how to do this upgrade in the following sections.
2. The light client specific configurations: `trust_level`, `frozen_height`, etc. are used by this client to define it's own state.
3. Ethereum IBC implementation specific configuration: This implementation is meant to track an IBC module which uses a single contract to all the commitments. This makes it easier for us to verify the storage since in this way, we only need proofs belonging to a single contract.

The following is the definition of the [ClientState](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/lib/unionlabs/src/ibc/lightclients/ethereum/client_state.rs#L23) that contains all the necessary field. We will explore the use case of all of them in the future sections.

```rust
pub struct ClientState {
    pub chain_id: U256,
    pub genesis_validators_root: H256,
    pub min_sync_committee_participants: u64,
    pub genesis_time: u64,
    pub fork_parameters: ForkParameters,
    pub seconds_per_slot: u64,
    pub slots_per_epoch: u64,
    pub epochs_per_sync_committee_period: u64,
    pub trust_level: Fraction,
    pub trusting_period: u64,
    pub latest_slot: u64,
    pub frozen_height: Height,
    pub ibc_commitment_slot: U256,
    pub ibc_contract_address: H160,
}
```

The client state is being used to track the light client's state and the counterparty chain's configuration. Note that the light client needs the block headers which contain the commitments that we want to verify. So on each update, we save an instance of the [ConsensusState](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/lib/unionlabs/src/ibc/lightclients/ethereum/consensus_state.rs#L8) type:

```rust
pub struct ConsensusState {
    pub slot: u64,
    pub state_root: H256,
    pub storage_root: H256,
    pub timestamp: u64,
    /// aggregate public key of current sync committee
    pub current_sync_committee: BlsPublicKey,
    /// aggregate public key of next sync committee
    pub next_sync_committee: Option<BlsPublicKey>,
}
```

We will explore these fields as well, so don't worry about it now.

## Creating an instance from the light client

We need to create a proposal in order to upload a contract. You can check out [the official docs](https://ibc.cosmos.network/v8/ibc/light-clients/wasm/governance) to see how that is being done.

After having the light client code ready on chain, you will need the `checksum` of the code to be able to create an instance from it. This part is normally handled by the relayer but I'm documenting the details just in case.

To get the checksums, the following command can be used:

```
uniond query ibc-wasm checksums  
```

We need to send [CreateClient](https://github.com/cosmos/ibc-go/blob/9aa7151d3de0d59d78acf9d103fb5e75b1f88cf4/proto/ibc/core/client/v1/tx.proto#L40) transaction which is handled by the IBC module. You might ask in this point since the client state and the consensus state that we defined above
does not include the checksum, how will the IBC module know which client to instantiate? For this specific reason, IBC introduces 2 wrapper types:

The [ClientState](https://github.com/cosmos/ibc-go/blob/9aa7151d3de0d59d78acf9d103fb5e75b1f88cf4/modules/light-clients/08-wasm/types/wasm.pb.go#L28):
```go
type ClientState struct {
	Data         []byte       `protobuf:"bytes,1,opt,name=data,proto3" json:"data,omitempty"`
	Checksum     []byte       `protobuf:"bytes,2,opt,name=checksum,proto3" json:"checksum,omitempty"`
	LatestHeight types.Height `protobuf:"bytes,3,opt,name=latest_height,json=latestHeight,proto3" json:"latest_height"`
}
```

And the [ConsensusState](https://github.com/cosmos/ibc-go/blob/9aa7151d3de0d59d78acf9d103fb5e75b1f88cf4/modules/light-clients/08-wasm/types/wasm.pb.go#L70):
```go
type ConsensusState struct {
	Data []byte `protobuf:"bytes,1,opt,name=data,proto3" json:"data,omitempty"`
}
```

Our concrete states will be put under the `Data` fields with the encoding of our choice. IBC does not make an encoding assumption for that field. The only encoding format we need to follow strictly here is that these states need to be wrapped by `Any` and be protobuf encoded.

Alright, we will now need to send the appropriate transaction. In case you want to do this by using the CLI, you need to do:

```
uniond tx ibc client create [path/to/client_state.json] [path/to/consensus_state.json]  
```

I'm not entirely sure on this point what the expected format in jsons. So I will put a shameful TODO(aeryz) here.

### Handle insantiation in the implementation

All light client contracts must expose an `instantiate` entrypoint with the [InstantiateMsg](https://github.com/cosmos/ibc-go/blob/9aa7151d3de0d59d78acf9d103fb5e75b1f88cf4/modules/light-clients/08-wasm/types/contract_api.go#L9).

Here is the Rust definition of [the type](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/lib/ics-008-wasm-client/src/msg.rs#L11):
```rust
#[derive(Debug, Serialize, Deserialize)]
pub struct InstantiateMsg {
    pub client_state: Binary, // cosmwasm_std::Binary is just a wrapper around `Vec<u8>` with base64 encoding
    pub consensus_state: Binary,
    pub checksum: Binary,
}
```

The light client needs to store the initial client state and the consensus state under the correct commitment keys. See [our implementation](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/light-clients/ethereum-light-client/src/contract.rs#L21) as an example.

Note here that as we said before, even the light client implementation doesn't need it, it still have to save the states in `Wasm` wrapped `Any` wrapped format which is not ideal but reality bites.

## Entrypoints to be implemented

In CosmWasm, there are no custom callable functions but rather a single entrypoint which is `sudo`. This takes a [SudoMsg](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/lib/ics-008-wasm-client/src/msg.rs#L52) parameter which is an enum of all the expected message types.

Note that in our implementation, this function is automatically defined by using [this macro](https://github.com/unionlabs/union/blob/47e26f1d09802ad7d873ee9f1cb9e7c3539ecc18/light-clients/ethereum-light-client/src/contract.rs#L61).


