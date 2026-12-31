# Verana Hub — Specification draft 1

Status: draft 1 of 2026-10-20. **Not decided.** This document writes one option as a specification, the dedicated hub chain: option 5 of [One VNA supply over several networks](multi-network-options.md), which compares it with the others. Companion of the Verifiable Public Registry (VPR) specification v5 and of [Verana Tokenomics, Model D](../tokenomics/tokenomics-model-d.md). Audience: the node team, the Council's technical committee, counsel for the token file. Requirement ids `[HUB-*]` are provisional.

Three things to know before reading it:

- It was written before the VPR specification v5 was merged and has not been aligned with the merged text. In v5 the council is a group of corporations of the registry ([GOV-1]); a hub that hosts no corporation needs another rule than the one of section 6.
- On a registry it uses the plain IBC voucher of `uvna` (`ibc/<hash>`). Since then it is decided (2026-12-31, Model D §1) that each network issues its own `uvna`, backed one for one by the VNA locked for it: the draft has to follow wherever it names the voucher.
- It sets no maximum on the VNA a registry may hold. The options document proposes one per network, decided by the Council.

## 1. Purpose

The Verana network is split into two kinds of chains:

- the **Verana Hub**: one Cosmos SDK chain that holds the entire VNA supply, the Council's governance, the canonical VNA price feed, the list of recognised registries, the top tier of the distribution (council and foundation budgets, yield to bonded holders, burn) and nothing else;
- **registries**: sovereign Cosmos SDK chains that run the VPR modules (corporations, ecosystems, schemas, participants, sessions, digests, trust deposits, sponsorship, network fees), one per country, sector or default scope, using VNA brought from the hub over IBC.

The hub is a chain that changes rarely, is audited once and is what exchanges, custodians and the token's legal file look at. Registries evolve with the VPR specification. A registry is a peer of every other registry; none is special, and a country's registry can start under Council-member validators and hand over to national validators without touching its state.

## 2. Terminology

- **hub**: the Verana Hub chain.
- **registry**: a chain recognised in the hub's registry list and running the VPR modules.
- **native denom**: on the hub, `uvna`. On a registry, the IBC voucher of `uvna` received through the registry's hub channel (`ibc/<hash>`), which the VPR specification calls "native denom" in registry-relative form. All VPR amounts, fees, deposits and budgets on a registry are in that voucher.
- **hub channel**: the single ICS-20 channel between the hub and a registry, recorded in the registry list.
- **registry list**: the hub's on-chain list of recognised registries ([HUB-REG]).
- **forwarding**: the per-epoch IBC transfer of a registry's pool remainder to the hub's distribution account ([HUB-DIST-2]).
- **canonical rate**: the VNA price in the hub's main fiat currency published by the hub's exchange-rate module ([HUB-XR]).
- **Council**: the Verana Council, governance authority of the hub; its members run the hub validators.

## 3. Principles

- `[HUB-P-1]` One supply. VNA is minted only in the hub's genesis; no module on the hub or on any registry can mint it. Burns happen on the hub only.
- `[HUB-P-2]` Registries are peers. The hub runs no VPR module and hosts no ecosystem, schema, participant or trust deposit.
- `[HUB-P-3]` The hub governs the commons only: the token, the canonical rate, the registry list, the hub's budgets. Everything inside a registry is governed by that registry's governance and its ecosystems' frameworks.
- `[HUB-P-4]` Trust units, trust deposits, slash obligations and gates are per registry and never cross chains.
- `[HUB-P-5]` The hub's economic rules are final at genesis (supply, distribution tiers, forwarding, gas price model); later changes are chain upgrades, expected to be rare.

## 4. Modules

| Module | Role on the hub | Origin |
| --- | --- | --- |
| `x/bank` | VNA balances, transfers, burn module account | Cosmos SDK |
| `x/group` | Council: one group, one decision policy, one member one vote; the group policy address is the governance authority of every hub module | Cosmos SDK (same fork as the registries) |
| `x/upgrade`, `x/params`/module params | chain upgrades and parameters, authority = the Council policy | Cosmos SDK |
| IBC core + ICS-20 transfer | channels to registries, voucher issuance | ibc-go |
| `x/xr` | canonical VNA/main-fiat rate: `ExchangeRate`, `ExchangeRateAuthorization`, Get Price, same rules as the VPR exchange-rate module | VPR module, reused |
| `x/registry` | registry list ([HUB-REG]) | new, small |
| `x/hubdist` | hub epochs, hub distribution and burn ([HUB-DIST]), bonding yield when enabled | new, derived from the VPR distribution rules |
| fee checker | fiat gas price per epoch, exact deduction ([HUB-FEE]) | VPR network-fee rule, reused |
| `x/feegrant` | optional, for Council operators | Cosmos SDK |

No smart-contract module, no staking-based consensus power (validators are the Council members, proof of authority, validator set changed by Council proposal), no VPR module.

## 5. Supply and accounts

- `[HUB-SUP-1]` `vna_total_supply` is fixed at genesis and immutable. The genesis allocation (treasuries, vesting, validators, reserve) is defined in the token allocation document, not here.
- `[HUB-SUP-2]` Two module accounts: the **distribution account** (receives forwarding, hub fees and bonding flows; pays budgets and yield) and the **burn account** (whatever reaches it is burned at the next epoch boundary). Registries forward to the distribution account, never to the burn account.
- `[HUB-SUP-3]` Supply on the hub counts escrowed tokens: a token sent to a registry stays in the hub's ICS-20 escrow for that channel. Total circulating VNA = hub balances + escrows; a registry's vouchers are a view of its escrow, not additional supply.

## 6. Governance

- `[HUB-GOV-1]` The Council group is the authority of all module parameters, of the registry list, of validator set changes, of exchange-rate authorizations and of chain upgrades.
- `[HUB-GOV-2]` Hub validators are the Council members' nodes. Joining or leaving the Council changes the validator set by proposal.
- `[HUB-GOV-3]` Nothing inside a registry is a hub proposal: a registry's parameters, ecosystems and sanctions are decided on that registry.

## 7. Registry list `[HUB-REG]`

Entity `RegistryEntry`:

- `id` (uint64, key)
- `name` (string): human-readable name
- `chain_id` (string): the registry chain id; unique
- `scope` (string): jurisdiction or sector, free text (ISO 3166 code when a country)
- `main_fiat_currency` (string): the registry's own main fiat currency, as declared at admission
- `client_id`, `connection_id`, `channel_id` (string): the hub side of the hub channel, set when the channel is open
- `voucher_denom` (string): the `ibc/<hash>` denom of VNA on the registry, derived from the channel
- `endpoints` (list of URL): RPC, REST and reference indexer endpoints published by the registry's governance
- `gf_url`, `gf_digest_sri` (string): the registry governance framework document and its digest
- `status` (enum): `PROPOSED`, `ACTIVE`, `SUSPENDED`, `RETIRED`
- `created`, `modified` (timestamp)

Entity `EcosystemRedirect` (for migrations between registries): `source_registry_id`, `ecosystem_id` (on the source registry), `target_registry_id`, `target_ecosystem_id`, `effective` (timestamp). Resolvers follow it when a schema or credential names the source.

Messages (all Council proposals): `Register Registry` (creates a `PROPOSED` entry from the admission file: chain id, genesis hash, governance framework, validator set, main fiat currency, endpoints), `Activate Registry` (after the hub channel is open and verified: records client, connection, channel, voucher denom; sets `ACTIVE`), `Update Registry` (endpoints, governance framework document), `Set Registry Status` (`SUSPENDED`, `RETIRED`; suspension is a signal for resolvers and indexers and MAY be accompanied by closing the channel), `Add Ecosystem Redirect`.

Queries: `Get Registry`, `List Registries` (status filter), `Resolve Registry` (by chain id or voucher denom), `List Ecosystem Redirects`.

- `[HUB-REG-1]` One hub channel per registry. VNA MUST NOT be transferred directly between two registries: a registry-to-registry transfer would create a different voucher denom on the receiving registry. Transfers go registry → hub → registry.
- `[HUB-REG-2]` A registry's VPR deployment MUST name its registry id and the hub chain id in its genesis, and its indexer MUST publish them, so that a credential or schema identifier can be mapped to a registry through `Resolve Registry`.
- `[HUB-REG-3]` A registry that is `SUSPENDED` or `RETIRED` keeps its state and its channel's escrow; the status only tells resolvers how to treat its records. Retiring a registry whose ecosystems were migrated is done after every redirect is in place.

## 8. Canonical rate `[HUB-XR]`

- `[HUB-XR-1]` The hub's main fiat currency is defined at genesis and immutable (USD in the current plan). The hub holds the `ExchangeRate` entry VNA/main fiat with the TWAP, deviation and interval rules of the VPR exchange-rate module, and the Council authorizes its operators. Before listing, the Council declares the reference price the operator pushes.
- `[HUB-XR-2]` Registries run their own exchange-rate module and their own main fiat currency. Their operators relay the canonical rate, crossed with the fiat pair they need (for example VNA/USD × USD/COP), under the deviation and interval limits of the registry. Relaying is an operator duty stated in the registry's governance framework, not a protocol link: a registry never reads the hub's state in consensus.
- `[HUB-XR-3]` The hub's own fiat-denominated amounts (gas price, budgets, bonding cap) use the canonical rate converted once per hub epoch, with the last stored rate as fallback, exactly as the VPR network-fee rule does.

## 9. Token flows and the two-tier distribution `[HUB-DIST]`

Registry tier (VPR specification, Distribution section, amended):

- `[HUB-DIST-1]` A registry's distribution pool receives its deposit-bound amounts and its network fees. At its epoch boundary it pays its validators' budgets docked by uptime (item 1 of the VPR payout order) and **forwards the remainder** to the hub's distribution account by ICS-20 transfer over the hub channel. Items 2 to 5 of the VPR payout order (council, foundation, yield, burn) no longer execute on a registry.
- `[HUB-DIST-2]` If the forwarding transfer cannot be sent (channel closed, relayer absent, timeout), the remainder stays in the registry pool and is forwarded at a later boundary; the registry never burns locally.

Hub tier:

- `[HUB-DIST-3]` The hub's distribution account receives forwarding from every registry, the hub's own network fees, and nothing else. At each hub epoch boundary it pays, in order: (1) hub validator budgets docked by uptime (the Council members' nodes, `hub_validator_node_budget` in main fiat currency); (2) the council budget; (3) the foundation budget; (4) the yield to bonded holders, capped per the Model D rules, only while `bonding_enabled` is true; (5) the residual is moved to the burn account and burned. Amounts are converted at the canonical rate; if no valid rate is available the payout is skipped and retried, the index of the hub epoch never pausing.
- `[HUB-DIST-4]` Bonding, when enabled, exists on the hub only: VNA is native there, the staking-style accumulator applies, and registries never implement a yield. Bonding confers no consensus or governance power on the hub either.
- `[HUB-DIST-5]` The burn is global and self-damping as in Model D: budgets are fiat-denominated, the residual grows with usage across all registries, fewer tokens burn when the price rises.
- `[HUB-DIST-6]` Bootstrap: while forwarding is below the hub budgets, the shortfall is covered by treasuries or vesting grants, never by emission. A registry's pool below its validator budgets is covered the same way on that registry.

Treasury flows: council and foundation treasuries are hub accounts; they move VNA to registries when they need to act there (for example to fund the Council's corporation on a registry) by ordinary IBC transfer.

## 10. Hub fees `[HUB-FEE]`

- `[HUB-FEE-1]` The hub applies the VPR network-fee rules: a gas price in main fiat currency (`hub_gas_price`) converted into `uvna` once per hub epoch; required fee = gas limit × that price, enforced by every validator at admission and execution; the signed fee is a maximum and the declared excess is never deducted; failed transactions pay; no refund of unused gas.
- `[HUB-FEE-2]` Hub fees flow to the distribution account. There is no sponsorship and no per-message gas cap on the hub (no VPR fee grants exist there); if the Council uses fee grants for its operators, the per-message cap rule of the VPR MAY be applied with a hub cap table.

## 11. Registry admission and bootstrap `[HUB-ADM]`

1. The candidate registry's governance submits an admission file: chain id, genesis hash, validator set and operators, governance framework document, main fiat currency, endpoints, the VPR specification version it implements.
2. The Council registers it (`PROPOSED`) and, once the registry chain is live, a relayer opens the IBC client, connection and the single transfer channel on both sides.
3. The Council verifies the channel and activates the registry (`ACTIVE`), recording the voucher denom.
4. The Council (or the registry's founding members) transfers the initial VNA to the registry's treasury, validator and operator accounts.
5. The registry's governance sets its network gas price above zero and seeds its own exchange rate.

- `[HUB-ADM-1]` Registry bootstrap period: a registry's genesis MUST set its network gas price to zero, because no voucher exists on the chain before the hub channel is open and the first transfer has arrived; the handshake transactions and the first relays are therefore free. The registry's governance raises the price once step 4 is done. The VPR genesis requirement "main fiat currency, gas price and exchange rate together" is read with a zero price during this period.
- `[HUB-ADM-2]` A registry's validators at launch MAY be Council members' nodes; the handover to national or sector validators is a validator-set change on the registry and requires no hub action beyond an endpoint update.
- `[HUB-ADM-3]` The Council's ECS ecosystem exists on every registry: at admission the Council creates its corporation on the registry, publishes the ECS schemas there (identical content, digest check ignoring the schema identifier) and becomes the controller of that registry's ECS ecosystem, accrediting that registry's ECS-Organization issuers.

## 12. Cross-registry trust resolution

- `[HUB-RES-1]` A credential, a schema identifier and a DID's registry references name the registry (its chain id or registry id). A resolver maps it through `Resolve Registry` to endpoints, follows `EcosystemRedirect` entries, and performs trust resolution against that registry's indexer or nodes, under that registry's governance framework. The hub is consulted for the mapping only, never for trust.
- `[HUB-RES-2]` A verifier on registry A verifying a credential of registry B needs no VNA on B: the fee and session rules apply on the registry where the verified credential's schema lives, and a verifier that must pay there holds a corporation and VNA vouchers there (or is sponsored there).

## 13. Security considerations

- IBC light clients: the hub trusts a registry's validator set for the registry's channel only; per-channel escrow bounds what a compromised registry can withdraw to what was ever sent to it.
- A registry bug cannot reach the supply; a hub bug is the only systemic risk, which is why the hub has no business logic beyond §4.
- Operators of the canonical rate are the single external input of the hub; the deviation and interval limits and the Council's authorization bound their damage.
- Upgrades of the hub are consensus-breaking and rare; registries upgrade independently.
- Key management of the Council group members is the root of hub governance; the group policy decision rules (threshold, voting period) are set at genesis.

## 14. Genesis requirements

- supply and allocations; Council group, members, decision policy and policy address as module authority; validator set;
- `main_fiat_currency`; `ExchangeRate` VNA/main fiat enabled with the reference price; `ExchangeRateAuthorization` for the launch operator;
- `hub_gas_price`, `epoch_length`, `hub_validator_node_budget`, `validator_target_uptime`, `validator_min_uptime`, `council_budget`, `foundation_budget`, `vna_holder_max_yield_rate`, `unbonding_period`, `bonding_enabled` = false;
- empty registry list.

## 15. Parameters

| Parameter | Meaning | Set at genesis | Adjustable |
| --- | --- | --- | --- |
| `vna_total_supply` | fixed supply | yes | no |
| `main_fiat_currency` | unit of the canonical rate, hub budgets and gas price | yes | no |
| `epoch_length` | hub epoch | yes | yes |
| `hub_gas_price` | main fiat per unit of gas, converted per epoch | yes | yes |
| `hub_validator_node_budget` | per hub validator per epoch, main fiat | yes | yes |
| `validator_target_uptime`, `validator_min_uptime` | uptime docking | yes | yes |
| `council_budget`, `foundation_budget` | per epoch, main fiat | yes | yes |
| `vna_holder_max_yield_rate`, `unbonding_period`, `bonding_enabled` | bonding yield (hub only) | yes | yes |
| `twap_window`, oracle operator authorizations | canonical rate | yes | yes |

## 16. Launch sequence

1. Hub genesis with the token, the Council group, the reference price and dormant distribution; listing and custody integrations against the hub.
2. First registry genesis (VPR v5) with a zero gas price; relayer; channel; activation; initial transfers; gas price set.
3. Council corporation and ECS ecosystem created on the first registry; first ecosystems onboarded.
4. Further registries follow §11; a country registry can start under Council-member validators and hand over later.

## 17. Open decisions

1. The first registry: a global registry run by the Council, or the first national registry, or both at launch.
2. Whether registries pay a fixed share of the council and foundation budgets before forwarding (no in this draft: registries pay their validators, forward the rest).
3. Hub validator budget level versus registry validator budgets when the same members run both.
4. Whether `EcosystemRedirect` is needed at launch or added at the first migration.
5. Gas cap table on the hub (only if Council operators use fee grants).

## 18. Changes to the VPR specification implied by this draft

- native denom in registry-relative form (voucher on a registry);
- Distribution section: registry tier pays validators and forwards the remainder to the hub; items 2 to 5 removed from registries; `bonding_enabled` and the yield move to the hub;
- genesis: registry id and hub chain id; zero gas price during bootstrap;
- the Council ECS ecosystem stated as per registry;
- a reference to the hub's registry list for cross-registry resolution (VT specification: resolvers map registry references through it).
