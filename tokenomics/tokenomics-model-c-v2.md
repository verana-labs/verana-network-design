# Verana Tokenomics — Model C draft.v2

Two economic units: a transferable native token, **VNA**, and a non-transferable, decaying trust unit, **TU**. Trust is a subscription: TU is minted by spending VNA and loses value at a published rate, so keeping a trust score requires ongoing paid activity. Spent VNA funds the network at cost and pays a hard-capped yield to staked VNA holders; the surplus is burned.

## 1. Units

- **VNA** (`uvna`) — native, transferable, **fixed supply** set at genesis; never minted; burns make supply strictly non-increasing. Carries all real value: fees, rewards, yield, slash replenishment. Native on the **Verana Hub** only; on every registry chain it is the hub-backed IBC voucher of `uvna`, which the VPR spec calls "native denom" in registry-relative form (§14).
- **TU (Trust Unit)** — the only balance held in a trust deposit:
  - **non-transferable** and **non-convertible** (never redeemable → no run risk);
  - **fiat-indexed at mint** — minted at the current USD index value;
  - **decaying** — the index declines each epoch (§3);
  - **trust-only** — its sole use is the trust score.
- TU is **not collateralized**: the VNA spent to mint it is distributed/burned (§7), never held in reserve.

## 2. Index and oracle

- `tu_peg_value(t)` — USD value of 1 TU. Set at genesis (e.g. USD 0.01) and **declining deterministically each epoch** by `tu_decay_rate` (protocol schedule, **not** oracle-fed).
- Oracle: **VNA/USD only** — `ExchangeRate` module, TWAP-fed, `max_deviation_bps`, `min_interval`, governance staleness halt. Seeded at genesis with an enabled VNA/main-fiat rate and an operator authorization; before the token is listed, governance declares the reference price the operator pushes. The **canonical rate lives on the hub**; each registry runs its own exchange-rate module in its own main fiat currency (USD, COP, EUR...), fed by operators that relay the canonical rate crossed with the fiat pair they need (§14).
- Conversion: `price_tu_in_vna(t) = tu_peg_value(t) / vna_price`.

## 3. Trust decay (the subscription)

- Mint: `minted_tu = d × vna_price / tu_peg_value(t)` — the same USD mints more TU units over time, so a static balance loses fiat value at exactly `tu_decay_rate`.
- Equivalence: fiat score at T = `Σ usdᵢ × peg(T)/peg(tᵢ)` — uniform exponential decay of every past contribution, computed in **O(1)** (one global index; no per-account updates or timestamps).
- Rankings compare raw `tu` directly (the common `peg(T)` factor cancels).
- `tu_decay_rate`: half-life 18–24 months. Single global index; per-schema indexes possible later (O(#schemas)).
- A governance change to `tu_decay_rate` is **prospective only**: it is applied at the next epoch boundary, after that boundary's decline, so it first affects the following one. The index path already elapsed is never recomputed — `tu_peg_value(t)` for past epochs, past mints, scores, and fiat-fixed slash obligations are all unaffected; only the future decline steepens or flattens.
- Epoch mechanics: epochs are counted from genesis by block time; the boundary block of an epoch is the first block whose time falls in the next epoch. After its transactions, in order: (1) validator uptime over the closed epoch, (2) pool payout (§7), skipped and carried over if the VNA/fiat rate is stale, (3) index decline, (4) application of a pending `tu_decay_rate` change, (5) conversion of the network gas price for the next epoch (§5). The module keeps the last closed epoch in state and every block processes, in sequence, each epoch that has ended since, with all the steps: the index never pauses, a decay change enacted before a halt governs the missed declines, and epochs without blocks pay nothing. `0 ≤ tu_decay_rate < 1`; half-life in epochs = ln 2 / −ln(1 − rate).
- Messaging: **"trust decay"**, never "TU inflation" (VNA stays hard-capped).
- Ledger precision: `tu`, `fiat_cost`, the peg and every derived amount are decimals with 18 fractional digits; every operation rounds down to that precision; a fraction of a TU is an ordinary, slashable balance (deposit-bound amounts of a few cents mint fractions of a TU). Raw balances grow ~×1.4/yr; use 128-bit/decimal arithmetic; redenomination possible at an upgrade.

## 4. Trust deposit and score

Each corporation has one trust deposit holding `td.tu`. Trust score = `td.tu` (relative) or `td.tu × tu_peg_value(t)` (fiat). The score reflects **recent** paid usage: earned, never bought, and gone if not maintained.

## 5. Fee pricing

- Credential-schema fees are priced in **FIAT**, **stablecoin**, or **VNA** — **TU is not a pricing asset** (a decaying unit cannot label prices).
- FIAT/stablecoin-priced fees are settled in VNA at the oracle rate (or off-chain for FIAT), so usage costs are price-stable for businesses.
- Fee types: **network/transaction fees** (VNA, per state change) and **trust fees** (onboarding, pay-per-issuance, pay-per-verification, distributed across the credential-schema **Participant tree**).
- **Network fees are a network parameter, not a validator setting** (spec [NET-FEE-1..3]). The gas price is set by governance in the main fiat currency (`network_gas_price`) and converted into VNA **once per epoch** (step 5 of the boundary block; last stored rate if the oracle is stale, fees never halt). Required fee = gas limit × that price, enforced by every validator at admission and execution; no validator-local minimum. The signed fee is a **maximum**: the chain deducts the required fee and never the declared excess, so clients sign generously and pay exactly (query `Get Network Gas Price`). Failed transactions pay; unused gas is not refunded (refund = later option). Fee-granted transactions (operator, vs-agent, sponsor) are capped per message type by `max_gas_per_msg_type`, so a grantee can draw at most max gas × price per message whatever the corporation set on its own grants. Rationale: PoA validators are paid budgets from the pool and do not compete on fees; a fiat-fixed price makes costs budgetable for public entities and sponsors. Genesis MUST define the main fiat currency, `network_gas_price` and the VNA/main-fiat exchange rate together.

## 6. Trust-unit minting and fee flows

- Whenever a party earns or commits a deposit-bound VNA amount `d`: mint `d / price_tu_in_vna(t)` TU to its deposit; route the full `d` to the distribution pool (§7). No VNA is retained.
- `trust_deposit_rate` = 5 %: the **payer** adds a 5 % surcharge (minted to its own deposit); each **payee** in the Participant tree has 5 % of its fee share deposit-bound (minted to its deposit). Deposit-bound flow ≈ 10 % of trust-fee volume.
- Onboarding: validation fees escrowed while PENDING; released to the validator on VALIDATED (wallet portion + deposit portion minted); refunded on cancellation (pending mints unwound). This is the **only** refund path — deposits are otherwise never freed.
- *(Optional)* UA / Wallet-UA rewards: `user_agent_reward_rate` / `wallet_user_agent_reward_rate` of trust fees, in VNA.
- Participants' fee income (the other ~90 %) is ordinary flow-through revenue — not burned, not restricted.

## 7. Distribution: budgets, capped yield, burn the residual

Two tiers (§14). **Registry tier**: deposit-bound VNA (§6) and network fees enter the registry's pool per epoch; the pool pays item 1 (the registry's validators) and **forwards the remainder to the hub** by IBC; items 2–5 never execute on a registry. **Hub tier**: the hub's distribution account receives the forwarding of every registry plus the hub's own fees and pays, per hub epoch, its own validator budgets (the Council members' nodes), then items 2–5 below. The order and rules of the items are unchanged:

1. **Validators** — USD target per active node (oracle-priced; covers opex), **docked by uptime**. KPI = signed-block ratio per epoch (consensus signing info; objective, no oracle). Full payment at/above `validator_target_uptime`; linear pro-ration down to `validator_min_uptime`; zero below. Docked amounts join the burn residual. Persistent under-performance escalates to the Council's Technical/Validator committee (term review) — separate from payment docking.
2. **Council treasury** — governance-set USD budget.
3. **Foundation treasury** — governance-set USD budget.
4. **Staked VNA holders** — **capped, fee-funded, pro-rata**: yield accrues only to VNA **bonded through a dedicated bonding mechanism** that reuses staking-style reward accounting without conferring consensus or governance power (`unbonding_period`, example **28 days**), pro-rata to each holder's time-weighted bonded VNA over the epoch, hard-capped at `vna_holder_max_yield_rate` (a yearly fraction of bonded VNA, converted per epoch by linear pro-rata × `epoch_length` / 365 days; no oracle needed). Active only while `bonding_enabled` is true (false at genesis): until the mechanism is specified and legal review is done (§12), this item is skipped and the remainder burns.
5. **Residual → burned.**

- Per epoch, the holder payout = min(pool remainder after budgets, Σ per-holder caps); the excess burns.
- Staking-style reward accounting with a stake-seconds accumulator gives O(1) distribution, makes snapshot gaming impossible (yield follows time-in-bond, bonding just before the boundary earns nothing), and takes bonded VNA off the float behind a 28-day exit — a voluntary lock.
- The distribution parameters (budgets, uptime thresholds, yield cap, unbonding period, `bonding_enabled`) are changed by governance proposal through the Distribution module's Update Module Parameters message ([MOD-DS-MSG-1]), with bounds (min uptime ≤ target uptime ≤ 1, budgets and yield cap ≥ 0, positive unbonding period; `bonding_enabled` true only once the mechanism is specified and legal review is done, a proposal condition the protocol cannot check). The values in force at a boundary apply to that boundary's payout. **Bonding confers no consensus or governance power**: the chain stays Council-run PoA, one member one vote; bonding is a dedicated mechanism reusing the accumulator, not a delegation to validators — reward accounting only.
- Epochs with no blocks (chain halt) pay nothing; the pool carries over to the next boundary. A registry whose forwarding transfer cannot be sent (channel closed, relayer absent) keeps the remainder in its pool and forwards later; a registry never burns locally (a burned voucher would leave the escrowed VNA stuck on the hub).
- Bonding and the holder yield exist **on the hub only**, where VNA is native; registries never implement a yield.
- Validators are ordinary holders too: they are **free to bond their own VNA** (e.g. vested grants) and earn the capped, fee-funded, pro-rata yield **on top of** the node budget — additional revenue for aligned members, under exactly the same rules and cap as everyone else (no validator privilege in the yield slice).
- Structural sell pressure is **bounded by construction**: opex budgets (flat-to-sublinear in volume) plus the capped yield on bonded VNA. Burn is the elastic residual and grows automatically with adoption.
- Burn is USD-denominated → **self-damping** (price up → fewer VNA burned) and **countercyclical** (price down → more VNA burned).
- Payouts stream linearly per epoch; treasuries publish sale policies (TWAP).
- Bootstrap: while pool < budgets, the shortfall is covered by treasuries/vesting grants — never by emission.
- Reference: ~$50k/day fee volume ≈ budgets break-even, holder yield and burn ≈ 0; both scale above it.

## 8. Slashing and replenishment

- Each deposit tracks the **fiat cost basis** of its TU (`fiat_cost`, in the main fiat currency: Σ fiat value of every mint at mint time). Since the peg only declines, `fiat_cost` ≥ current value, always.
- Slash removes a **fraction of the deposit** chosen by the slashing authority (`percent` of the TU currently held in the slashed Participant entry for an ecosystem slash, one message per entry; `percent` of the whole deposit for a network slash; the amount removed is `tu × percent` rounded down to the ledger precision, so `percent` = 1 removes the whole balance) and records the obligation at **mint-time cost basis**: `slashed_fiat = fiat_cost × slash_tu / tu` (pro-rata average basis) — what was originally paid for the slashed TU, **not** their decayed value. Reputation decays; **liabilities do not**: defrauding an ecosystem costs the same today or in a year. No premium floor or cap: the obligation is exactly the cost basis of the units removed.
- Scope while unrepaid — **ecosystem slash**: every participation of the corporation **in the
  slashing ecosystem** is non-trustable, and no new TU can be minted through that ecosystem's
  participations. Participations in other ecosystems keep operating — but the slash is recorded
  **on-chain and publicly visible**, so every other ecosystem and corporation sees it and decides
  on its own terms whether to keep trusting the corporation (quarantine where the offence
  happened; a public record everywhere). **Network slash**: the same restrictions apply
  network-wide — all the corporation's participations are non-trustable and no TU can be minted
  at all until repaid.
- Replenishment: pay VNA worth `slashed_fiat` at current rates, routed to §7; the **slashed TU are restored** at their decayed current value — the gap between the basis paid and the value restored is the penalty premium. No fresh TU are minted. Repayment is in full, in one message; installments are a later-version candidate. Restoring trust still costs **more VNA when VNA is cheap** (structural buy pressure when the market is weak).
- Network-level slash by governance proposal; ecosystem-level slash by the ecosystem governance authority or an ancestor validator in the branch, entry by entry, as a fraction of the TU accumulated through the slashed entry (an ecosystem that sanctions several entries of a corporation slashes each).

## 9. Supply, security, funding

- **No emission, no dilution**: total supply only shrinks (burns). Founders/team/validators are funded from pre-allocated vesting and the fee pool — never inflation.
- **Security is governance-gated**, not capital-gated: Council-run PoA, one member one vote, each member operates a validator. Token holdings confer economic upside, zero governance power.
- Steady state: the network runs entirely on fees via §7.

## 10. Properties

- **Recurring demand** — decay makes trust a subscription; demand scales with adoption.
- **Bounded sell pressure** — distribution capped at opex budgets + a capped yield on bonded VNA; everything else burns.
- **Fee-funded staking yield** — reward distribution scales only with real usage; with no emissions, it cannot become an inflation-funded dump.
- **Voluntary lock** — yield requires bonding; bonded VNA sits off-float behind a 28-day exit, without granting any consensus or governance power.
- **Elastic deflation** — residual burn grows with usage, damps on price rises, supports on price falls.
- **No dilution, no capture** — fixed supply; one member one vote; TU soulbound; trust never buyable.
- **Liabilities don't decay** — slash obligations equal the mint-time fiat cost basis of the slashed TU, not their decayed value.
- **Scoped quarantine, global visibility** — an unrepaid ecosystem slash blocks the corporation only within the slashing ecosystem; the on-chain record is public, and every other ecosystem decides for itself. A network slash blocks network-wide.
- **No run risk** — TU non-convertible; no redemption loop.

## 11. Per actor

| Actor | Outcome |
| --- | --- |
| Businesses (payers) | Fiat-stable costs; must renew trust (subscription) |
| Validators | USD-cost coverage per node, docked by uptime KPI; may bond their own VNA for the capped yield (same rules as any holder); no price death spiral |
| Foundation / Council | Budgeted USD funding; surplus burns |
| Investors / team | Recurring demand + elastic burn + bounded selling; no dilution; capped fee yield on bonded holdings |
| Retail | Stake VNA for a capped, fee-funded, pro-rata yield — buy-and-hold, no emissions to dump |
| Public | Decaying scores reflect current behavior |

## 12. Open questions

1. Single global decay index vs. per-schema/ecosystem rates.

A: Single global decay for now.

2. Budget governance: who sets/reviews USD targets; caps on their growth.

A: Council.

3. Bootstrap: treasury drawdown schedule while the pool < budgets.

A: TBD by Council

4. Legal review of the staked-holder yield: fee distribution to passive stakers is dividend-like and strengthens the securities analysis; the cap, fee-funding, and bonding requirement help, but this needs counsel before it ships.

A: Pending verification; `bonding_enabled` stays false until then.

5. First registry at launch: a global registry run by the Council, the first national registry, or both (§14, hub spec §17).

A: TBD.

6. Hub validator budget versus registry validator budgets when the same Council members run both.

A: TBD by Council.

## 13. Parameters — genesis vs. governance

| Parameter | Meaning | Default / example | Set at genesis | Adjustable by GP |
| --- | --- | --- | --- | --- |
| `vna_total_supply` | Fixed cap | 1,000,000,000 VNA | yes | **no** (immutable) |
| `tu_peg_value(0)` | Genesis USD value of 1 TU (index start) | USD 0.01 | yes | **no** (index only moves by decay) |
| `tu_decay_rate` | Per-epoch index decline (trust decay), 0 ≤ rate < 1 | half-life 18–24 mo | yes | yes (prospective — applied at the next boundary, §3) |
| `trust_deposit_rate` | Deposit-bound fraction of trust fees | 5 % | yes | yes |
| `vna_holder_max_yield_rate` | Yearly cap on staker yield (fraction of bonded VNA) | governance-set | yes | yes |
| `unbonding_period` | Staking exit delay (bonded VNA → liquid) | 28 days | yes | yes |
| `bonding_enabled` | Yield to bonded VNA (§7 item 4) active | false | yes | yes (only once the bonding mechanism is specified and legal review is done, §12) |
| `validator_node_budget` | USD target per active node per epoch | governance-set | yes | yes |
| `validator_target_uptime` | Signed-block ratio for full epoch payment | e.g. 99 % | yes | yes |
| `validator_min_uptime` | Floor below which the epoch payment is zero | e.g. 90 % | yes | yes |
| `council_budget` | Council USD budget per epoch | governance-set | yes | yes |
| `foundation_budget` | Foundation USD budget per epoch | governance-set | yes | yes |
| `user_agent_reward_rate` | UA reward (fraction of trust fees) | 5 % | yes | yes |
| `wallet_user_agent_reward_rate` | Wallet-UA reward (fraction of trust fees) | 5 % | yes | yes |
| `epoch_length` | Index update / payout / streaming period | e.g. 1 day | yes | yes |
| `max_deviation_bps` | Oracle circuit breaker per rate update | governance-set | yes | yes |
| `min_interval` | Oracle anti-spam between rate updates | governance-set | yes | yes |
| `validity_duration` | Oracle staleness window (rate expires, halt past it) | governance-set | yes | yes |
| `twap_window` | Averaging window of the VNA/USD feed | governance-set | yes | yes |
| `ExchangeRateAuthorization` | Oracle operator authorizations (who may push rates) | — | yes | yes (grant/revoke by GP) |
| genesis `ExchangeRate` VNA/main fiat | Enabled rate seeded at genesis; reference price declared by governance before listing | — | yes | updated by the oracle operator |
| `main_fiat_currency` | ISO-4217 unit of the peg value, budgets, obligations and gas price | USD | yes | **no** (immutable) |
| `network_gas_price` | Price of one unit of gas in main fiat currency; converted to VNA once per epoch (§5) | governance-set | yes | yes (effective at the next boundary) |
| `max_gas_per_msg_type` | Max gas per message type for fee-granted transactions (§5) | measured profile + margin | yes | yes |

Burn is not a parameter: it is the automatic pool residual after items 1–4 of §7.

**Where each parameter lives (§14).** Hub: `vna_total_supply`, the hub's `main_fiat_currency`, `council_budget`, `foundation_budget`, `vna_holder_max_yield_rate`, `unbonding_period`, `bonding_enabled`, the canonical `ExchangeRate` and its authorizations, plus `hub_gas_price` and `hub_validator_node_budget`. Registry (one set per registry): `tu_peg_value(0)`, `tu_decay_rate`, `trust_deposit_rate`, `validator_node_budget`, uptime thresholds, agent reward rates, `epoch_length`, the registry's `main_fiat_currency`, its own `ExchangeRate` and operators, `network_gas_price`, `max_gas_per_msg_type`. `epoch_length` and `twap_window` exist on both.

## 14. Topology: Verana Hub and registries

- **One token, one supply, many registries.** The Verana Hub is a minimal Cosmos SDK chain (bank, Council group governance, IBC, the exchange-rate module, a registry list, the hub distribution) that holds the whole VNA supply and the Council's governance. Every VPR deployment is a separate sovereign PoA chain (a **registry**: per country, sector or default scope) that uses VNA through a single ICS-20 channel to the hub. The hub runs no VPR module and hosts no ecosystem; the Council exists as a corporation on every registry and controls that registry's ECS ecosystem. Specification: `verana-hub-spec-draft.md` in this folder.
- **Why.** The token chain stays small, is audited once and changes rarely, which is what listing, custody and the legal file need; the token launch is decoupled from VPR readiness; registries are peers (no special first chain, no later migration: a country registry starts under Council-member validators and hands over to national validators as a validator-set change); a registry bug cannot reach the supply; per-chain state stays in the band where PoA validators are comfortable (tens of millions of services per registry).
- **Economics per chain.** Trust units, deposits, slash obligations and gates are per registry and never cross chains. Each registry runs its own main fiat currency, peg value, decay, network gas price and validator budgets. The hub runs the top of the distribution (§7): council and foundation budgets, the holder yield when enabled, and the global burn.
- **Flows.** Registry pool → its validators → forwarding of the remainder to the hub distribution account (per epoch, IBC) → hub validators, council, foundation, yield, burn. Treasuries are hub accounts and move VNA to a registry when they act there. Users, integrators and sponsors move VNA to a registry with a standard IBC transfer; a sponsored public entity never sees it.
- **Bootstrap of a registry.** A registry's genesis sets its network gas price to zero (no voucher exists before its hub channel is open); the Council registers and activates it, transfers the initial VNA, and the registry's governance then raises the gas price and seeds its own exchange rate.
- **Supply accounting.** Circulating VNA = hub balances + per-channel escrows; vouchers on registries are views of the escrow, not supply. A burned voucher would leave the escrow stuck, which is why burns happen on the hub only.
