# Verana network design

The design of the Verana network above a single registry: the economics of the VNA token, how one or several networks are organised around one fixed supply, and how the first mainnet starts.

These are design documents. The normative rules of a registry are in the [Verifiable Public Registry (VPR) specification](https://verana-labs.github.io/verifiable-trust-vpr-spec/), and the parameters that the Council sets are in the [network governance framework](https://github.com/verana-labs/verana-council-gov/tree/main/network-gf). Where a document here and one of those differ, they prevail.

## Documents

| Document | What it is | Status |
| --- | --- | --- |
| [tokenomics/tokenomics-model-d.md](tokenomics/tokenomics-model-d.md) | Model D: VNA, the trust unit and its decay, fees, the distribution, slashing, parameters, and the same `uvna` on every network | Draft v1. It is Model C draft v2, which the VPR specification v5 implements for one network, with the rule for several networks |
| [tokenomics/tokenomics-model-c-v2.md](tokenomics/tokenomics-model-c-v2.md) | Model C draft v2, kept as it was written: the model that the VPR specification v5 implements | Superseded by Model D. Its sections 1, 2, 7, 13 and 14 describe a hub chain as the topology, which is not decided |
| [topology/multi-network-options.md](topology/multi-network-options.md) | The ways to use the same VNA on several networks with a fixed supply, compared; what each asks of the first mainnet | Analysis. One point decided (the same `uvna` on every network), the rest open |
| [topology/verana-hub-spec-draft.md](topology/verana-hub-spec-draft.md) | One of the options, a dedicated hub chain, written as a specification | Draft 1. Not decided |
| [genesis/allocation.md](genesis/allocation.md) | The allocation of the 1,000,000,000 VNA that the genesis file of the first mainnet will implement: the table, and for each line the holder, the form at genesis and the release rule | Working draft. The table is the starting point; everything else is open |

## Contributing

Changes come by pull request. A document says at its top what is decided and what is not; a pull request that turns an open point into a decision says who decided it.

## Licence

[CC BY-SA 4.0](LICENSE), as the Verana specifications.
