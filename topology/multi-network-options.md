# One VNA supply over several networks: options

Status: analysis of 2026-12-31. **One point is decided: every network uses the same `uvna`, backed one for one by VNA locked on the vault chain** ([section 5.4](#54-the-same-uvna-on-every-network), Model D §1). Everything else is open. The document lists the ways to use the same VNA on several Verana networks with a fixed total supply, compares them, and says what each asks of the first mainnet. Recommendations are marked as such. The decisions to take are in [section 12](#12-open-decisions).

Audience: the node team, the Council's technical committee, counsel for the token file.

Checked against: the VPR specification at `c5bb425`, verana-node at `5251a24`, ibc-go v11.2.0. The designs of sections 5 to 8 are not implemented and not tested: each needs a rehearsal on a test network and an audit.

## 1. Requirements

1. Later, other Verana mainnets may be opened, each a sovereign chain running the VPR modules, and only by a decision of the Council.
2. Every network uses the same token, VNA.
3. The total supply stays fixed: it is created once, and opening a network never changes it. It only decreases, by burning.

## 2. Terms

- **network**: a chain that runs the VPR modules, with its own validators, parameters and governance framework.
- **vault chain**: the one chain on which the whole VNA supply was created and on which VNA is locked for the other networks.
- **locked VNA**: VNA held on the vault chain in an account that no key controls, one account per network.
- **backed VNA**: VNA that exists on a network other than the vault chain. Each unit of it corresponds to one unit locked for that network on the vault chain.
- **hub**: a vault chain that is not a network: it runs no VPR module and hosts no corporation, ecosystem or credential schema.

## 3. Where things stand today

The VPR specification v5 and the node describe one chain.

- The supply is `vna_total_supply`, fixed at the first genesis. VNA is never minted afterwards, and the residual of the distribution pool is burned on the chain itself ([DIST-1]).
- No VPR module can create VNA. In the node, the only module account with the right to mint is the one of IBC transfers, which mints the vouchers of tokens coming from other chains ([app_config.go](https://github.com/verana-labs/verana-node/blob/5251a24/app/app_config.go#L186)). The distribution module can only burn ([epoch.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/ds/keeper/epoch.go#L188)).
- Each VPR has an identifier, `vpr_id`, set at its first genesis and never changed. It is part of every credential schema identifier (`vpr:verana:<vpr id>:cs:<id>`). A chain restarted under another chain id from an exported genesis keeps it.
- A service or a wallet keeps a list of the VPRs it trusts, with the indexer of each ([WL-VPR] of the Verifiable Trust specification). Trust between networks therefore needs no common chain. An indexer, though, resolves the references of its own VPR only.

Four facts of the node matter for what follows:

| Fact | Where | Consequence |
| --- | --- | --- |
| The first genesis of a chain must hold exactly `vna_total_supply`, which must be greater than 0 | [genesis.go](https://github.com/verana-labs/verana-node/blob/5251a24/app/genesis.go#L160), [params.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/td/types/params.go#L94-L95) | A second network started with this software would create new VNA |
| Each validator seat is bonded with 1 VNA at genesis | [council.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/poa/types/council.go#L43-L45) | A network cannot start without VNA |
| A network gas price that rounds to 0 is refused at the first genesis | [network_fee.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/td/keeper/network_fee.go#L39-L41) | A network cannot run free of fees while it waits for its first VNA |
| The denom `uvna` and the address prefix `verana` are constants | [keys.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/td/types/keys.go#L41), [app.go](https://github.com/verana-labs/verana-node/blob/5251a24/app/app.go#L106) | Every network would have the same addresses (section 10) |

No rule was found in the node that reserves to the Council the creation of an IBC client or channel: the list of allowed client types is the ibc-go default, which allows all.

## 4. The options

| # | Option | Total fixed? | If one network is compromised | Main drawback |
| --- | --- | --- | --- | --- |
| 1 | One mainnet only, with many ecosystems on it | Yes | Everything is exposed | No sovereign network |
| 2 | Slices: each network is created with its own share of the supply | Yes, if every genesis is right | Its slice | VNA cannot move between networks, so prices diverge; the number of networks must be guessed now |
| 3 | Burn on the first mainnet, create the same amount in the genesis of the new network | Yes, by procedure | Its slice | One way only; each opening looks like a new issuance |
| 4 | **Vault on the first mainnet** | Yes | What is locked for it | The first mainnet has a special role |
| 5 | **Vault on a dedicated hub chain** | Yes | What is locked for it | A second chain to build, audit and run, even with one network |
| 6 | Vault on an external chain | Yes | What is locked for it | The supply depends on a chain and a bridge that the Council does not govern |
| 7 | **Vault on the first mainnet, moved to a hub later** | Yes | What is locked for it | One migration (section 7) |
| 8 | Burn and mint between equal networks | **No** | It can mint without limit and send it out | One fault breaks the whole supply |
| 9 | Burn and mint, with a ceiling per network | Yes | Up to its ceiling | Needs a central ledger anyway; the total is a sum over all chains |
| 10 | VNA never leaves its chain; the other networks use prepaid, non-transferable credits | Yes | No VNA exposed | Large rewrite of the VPR; no VNA payment between participants there |

Left out: a different token per network (requirement 2), and copying the ledger to a new chain (it doubles the supply).

Options 4, 5 and 7 are one inventory model, described in section 5. They differ only in where the vault sits (sections 6 to 9). Option 10 could be added later for a network that wants no crypto-asset on its chain.

**Recommendation: one vault (options 4, 5 or 7).** The decision of section 5.4 places the design in this family. It is the only family in which the total is read on one chain, the loss from a compromised network is bounded by construction, and VNA moves freely between networks.

## 5. The inventory model with one vault

### 5.1 Rules

1. **Created once.** The whole supply exists on the vault chain. No other network can create VNA, except against VNA locked for it (rule 3).
2. **A list of networks.** The Council of the vault chain keeps an on-chain list of the networks it has approved, each with its connection to the vault chain and a **maximum**, the most VNA that may be locked for it. The maximum is a limit, not an allocation. The vault chain connects to the networks of the list and to no other chain for VNA.
3. **Lock first, issue second.** To move VNA to a network, the vault chain locks it in the account of that network, and the network then issues the same amount. To move it back, the network destroys it, and the vault chain then unlocks it. Nothing is ever issued before it is locked.
4. **Between two networks, through the vault.** Network A destroys, the vault chain moves the locked amount from the account of A to the account of B, network B issues. Never directly: a direct transfer would create VNA that the vault does not back.
5. **One place to burn.** Only the vault chain burns. A network sends the residual of its pool to the vault chain, where it is burned. VNA destroyed on a network without that step would stay locked for ever.
6. **A loss is not replaced.** If a network is compromised and the VNA locked for it is taken out, nothing is minted to replace it. The Council may compensate from its treasury. (Proposal.)

### 5.2 The check anyone can make

For each network: VNA locked for it on the vault chain = VNA existing on that network + transfers in transit.

For the whole: total supply = supply of the vault chain = free VNA on it + the locked amounts.

| Example | VNA |
| --- | --- |
| Created at genesis | 1,000,000,000 |
| Burned so far | 2,000,000 |
| Locked for network A | 40,000,000 |
| Locked for network B | 15,000,000 |
| Free on the vault chain | 943,000,000 |
| **Total supply** | **998,000,000** |

### 5.3 What a compromised network can take

IBC keeps one locked account per connection, and a release that exceeds the balance of that account fails. A network whose validators collude, or whose software has a fault, can therefore take out at most what is locked for it, and the maximum of rule 2 bounds that amount in advance.

The rate limiter that ships with ibc-go is not enough for rule 2: its limits are whole percentages of the total supply of the denom ([flow.go](https://github.com/cosmos/ibc-go/blob/v11.2.0/modules/apps/rate-limiting/keeper/flow.go#L14-L16)), so its smallest step on the vault chain is 1% of the supply. The maximum per network needs its own check: refuse a transfer that would take the locked amount of a network above its maximum.

### 5.4 The same `uvna` on every network

With plain IBC, VNA arrives on a network as a voucher named `ibc/<hash>`, a name that differs on every network. The [hub draft](verana-hub-spec-draft.md), written before this decision, does this.

**Decided (2026-12-31): each network issues its own `uvna` against the voucher.** The network holds the voucher and issues `uvna` one for one; on the way back it destroys the `uvna` and returns the voucher. Cronos does this with CRO (section 13). The VPR modules, the wallets, the frontends and the exchanges then see the same `uvna` on every network, and nothing in the VPR specification has to be written in terms of a voucher. The module that does the conversion is the only place of a network that can issue `uvna`, and only against a voucher of the vault chain.

### 5.5 Starting a network

A new network needs VNA before its first block: the seats of its validators, and the fees of its first transactions. Two ways, to choose from:

- **Paired genesis.** By decision of the Council, the vault chain locks an amount X for the new network. The genesis of the network holds exactly X, in the accounts that the decision names. Both sides are public and can be checked before the network starts.
- **Empty start.** The network starts with no VNA: validator seats do not need VNA, and the network gas price is zero until the first transfer has arrived.

In both cases `vna_total_supply` on such a network is no longer the supply of VNA: the reference is the vault chain.

The first VNA of a network comes from an existing allocation, decided before its genesis. It is never created for the occasion.

## 6. Where the vault sits: the first mainnet or a hub

### 6.1 What a hub gives

1. **A chain that changes rarely**, for exchanges and custodians. The first mainnet will be upgraded with each version of the VPR, and each upgrade can make them pause deposits and withdrawals.
2. **Isolation from outages.** If the first mainnet stops, VNA stops for every network. With a hub, an outage of a network stops that network only.
3. **Neutrality.** No network is above the others. A national network may refuse to have its token held on another network and accept a neutral hub.
4. **Freedom for the first mainnet.** It can be handed over to other validators, restarted or retired without touching the token.
5. **Independent timing.** The token can exist before the registry is ready.

It adds little protection to the supply itself: no VPR module can mint VNA (section 3), and the same Council members would validate both chains.

### 6.2 What a hub costs

- A second chain to build, audit and operate from the first day, with a relayer between the two.
- One more transfer for every user: VNA must be brought to a network before anything can be done there, and every residual travels back.
- A definition of the Council on the hub. In the VPR specification v5 the members of the council are corporations of the registry ([GOV-1]); a hub hosts none.

### 6.3 Which features need a hub

| Feature | What it needs |
| --- | --- |
| The same VNA on several networks, the list of networks, the maximum per network | A vault chain; the first mainnet can be it |
| One burn; council and foundation budgets funded by every network; a yield on bonded VNA | A vault chain |
| Trust between networks | Neither ([WL-VPR]). An indexer resolves its own VPR only: a gap in both cases |
| VNA live before the registry | A hub |
| No network above the others | A hub |
| Handing over, restarting or retiring the first mainnet freely | A hub |
| VNA unaffected by the upgrades and outages of a registry | A hub |

### 6.4 Recommendation

Launch on the first mainnet alone, without a hub, if the first mainnet is a global network run by the Council; decide on the hub when a second network is approved, and move before it opens (section 7).

Start with the hub if one of these holds: the first mainnet is a national or sector network; a second network is certain before the first one launches; the token must exist before the registry; an exchange or a custodian that matters requires a separate token chain.

## 7. Launching the first mainnet alone, and moving to a hub later

### 7.1 What must be right at launch

Everything else can come later by a software upgrade. These cannot:

| What | Why it cannot wait |
| --- | --- |
| **The identifier and the address prefix of the first network** | `vpr_id` is permanent and part of every schema identifier, and addresses are stored as text in the state of the chain. Names chosen as if there were one mainnet for ever will sit badly beside other networks and a hub. |
| **IBC transfers closed at genesis** | Open, VNA would leave to other chains as vouchers that are outside the inventory, and would have to be brought back before any move. It is a genesis setting of the transfer module, for both versions of IBC. Side effect: no token of another chain (a stablecoin, for instance) can arrive over IBC until the Council opens it. |
| **The wording of "never minted"** | The VPR specification ([DIST-1]) and the network governance framework ([NGF-ECON-18]) forbid any minting and any use of the residual other than burning. They should allow issuing VNA against the same amount locked on the vault chain, and sending the residual there to be burned. |
| **What the token documents say** | That the supply may move to another chain, one for one, by decision of the Council. |

Not needed at launch, since the first mainnet is then the only network: the list of networks, the maximum per network, the conversion module of section 5.4, the rules of section 5.5.

### 7.2 The migration (vault out)

1. **The hub starts with no VNA**, run by the Council members, and connects to the first mainnet only.
2. **The first mainnet is upgraded.** Burning is paused, so its supply S stops changing and can be read by anyone.
3. **The hub creates S, once**, directly in the locked account of the first mainnet. The code that creates it cannot run a second time.
4. **The first mainnet switches.** From then on its `uvna` is backed VNA: sending it to the hub destroys it on the first mainnet and unlocks it on the hub. Its residual goes to the hub to be burned.
5. **Holders and exchanges move when they want**, one for one, with no deadline.

| VNA | Before | After step 4 | Later, for example |
| --- | --- | --- | --- |
| On the first mainnet | 998M | 998M | 398M |
| Locked for it on the hub | none | 998M | 398M |
| Free on the hub | none | 0 | 600M |
| **Total supply** | **998M** | **998M** | **998M** |

No balance, no address and no service of the first mainnet changes. Until step 4 the hub can be abandoned: what it created is locked and nothing can take it out.

### 7.3 The other way (registry out)

The first mainnet becomes the hub, and the registry restarts on a new chain from an exported genesis. The VPR specification already lets a registry restart under another chain id with the same `vpr_id`, and the indexer specification says how an indexer follows such a restart.

Holders and exchanges move nothing. But every service changes its chain id, its endpoints and its address prefix at the same moment, with downtime, and which balances follow the registry has to be decided account by account. To consider only if exchanges cannot move and few services exist.

### 7.4 Implications of moving later

- **The protection of the hub arrives gradually.** VNA still on the first mainnet, vesting accounts included, stays exposed to it until it moves.
- **Exchanges that move integrate a second chain.** Those that do not move stay on the first mainnet, which is then a network like the others.
- **The Council decides on two chains**, with the open point of section 6.2.
- **It is much simpler before a second network opens.** After that, each existing network must be pointed to the hub as well.

## 8. Launching with the hub from the start

To build before the launch, in addition to the first mainnet:

- the hub chain itself: balances, the Council, the list of networks, the reference rate, the top of the distribution and the burn (see the [hub draft](verana-hub-spec-draft.md));
- on the network side: backed `uvna` (section 5.4), the start of a network without its own supply (section 5.5), a pool that pays the validators and sends the rest to the hub;
- the definition of the Council on the hub;
- a second audit, and a relayer run to production standard.

The node as it is cannot start behind a hub: it requires the whole supply at its first genesis, refuses a gas price of zero and burns locally (section 3).

## 9. Comparison

| | First mainnet alone, hub later | Hub from the start |
| --- | --- | --- |
| Work before the launch | The four points of section 7.1 | Section 8 |
| Total work | Slightly more, later | Slightly less, all before the launch |
| Chains to run at launch | One | Two, and a relayer |
| Using the first network after a withdrawal from an exchange | Direct | One more transfer |
| Exchanges | Follow the upgrades of the registry | A chain that changes rarely, from the first day |
| If a second network never opens | Nothing wasted | The hub was mostly unnecessary |
| Risk carried | One migration, to rehearse and audit | More new software at launch |

## 10. Exchanges and users

Working assumptions from the discussion of 2026-12-31, not decisions:

- **An exchange needs to support the vault chain only.** For it, VNA is an ordinary token on one chain: one address format, and a memo to recognise a deposit. A new network asks nothing of it.
- **The wallet guides the user between networks.** After a withdrawal to the user's own address on the vault chain, the wallet offers to move the VNA to the network the user works on. To deposit, the wallet brings the VNA back to the user's own address on the vault chain, then makes an ordinary transfer to the exchange with its memo. A transfer sent straight from a network to an exchange is to be avoided: an exchange may not credit a deposit that does not arrive as an ordinary transfer.
- **Support of other networks by an exchange is a bonus.** An exchange may hold VNA on the busiest networks and pay withdrawals there directly. It rebalances through the vault (rule 4 of section 5.1).
- **A forwarding address is optional.** A module of the vault chain can give each user an address whose incoming VNA is sent on automatically to an address on another network, with a fallback address when the transfer fails. It can be added later by an upgrade.

**An address prefix per network.** Today every network would use `verana1…` addresses. For an account with a key this is mostly harmless: the same key controls the address everywhere. For a corporation it is not. The address of a corporation is derived from the sequence number of its group policy only ([council.go](https://github.com/verana-labs/verana-node/blob/5251a24/x/poa/types/council.go#L20-L34)), so the same address on two networks belongs to two different corporations, and VNA sent on the wrong network reaches a stranger. With one prefix per network, wallets and exchanges refuse an address of another network.

A corporation has no account of its own on the vault chain. To deposit at an exchange, or to receive from one, it uses an account with a key that it controls there.

## 11. Gaps to close under every option

| Gap | Where |
| --- | --- |
| A later network started with today's software would create new VNA | Node, VPR specification |
| A validator seat needs VNA at genesis | Node |
| Nothing reserves to the Council the opening of an IBC connection | Node, VPR specification |
| The maximum per network cannot be set with the stock rate limiter | Node |
| The address prefix is a constant | Node |
| An indexer resolves the references of its own VPR only | Indexer specification |
| The rule against minting is not among the invariants of the governance framework ([NGF-AMND-9]): it can be amended as any other clause | Network governance framework |
| The frontend works with one network: one balance, one address prefix, no move between networks (the memo of a transfer is added by verana-spec#169) | Frontend specification, when a second network is approved |

## 12. Open decisions

Decided on 2026-12-31: every network uses the same `uvna`, backed one for one by VNA locked on the vault chain (section 5.4).

Open:

1. The list of networks kept by the Council and the maximum per network (rule 2 of section 5.1). Rules 1, 3, 4 and 5 follow from the decision above.
2. Is the first mainnet a global network run by the Council, or a national one? It settles most of section 6.
3. The hub: from the start, or when a second network is approved (section 6.4).
4. The permanent identifier and the address prefix of the first network, and the prefix kept for a possible hub.
5. Close IBC transfers at the genesis of the first mainnet (section 7.1).
6. How a network starts: paired genesis or empty start (section 5.5), and from which allocation its first VNA comes.
7. Who bears the loss when a network is compromised (rule 6 of section 5.1).
8. The Council of the vault chain and the governance of a sovereign network: who sits where, and what the Council decides for a network beyond its entry in the list.
9. On which chain the council and foundation budgets and the yield are paid once there are several networks.

## 13. Precedents and sources

- **Issuing the native token against a locked voucher.** Cronos locks the IBC voucher of CRO and mints its native token one for one, and does the reverse on the way out: [x/cronos/keeper/ibc.go](https://github.com/crypto-org-chain/cronos/blob/main/x/cronos/keeper/ibc.go).
- **Moving the balances of a live network to another chain.** Polkadot moved balances, staking and governance from its relay chain to Asset Hub in November 2025, about 1.6 billion DOT: [Parity, Polkadot roundup 2025](https://www.parity.io/blog/polkadot-roundup-2025).
- **A fixed supply reopened by a vote.** In March 2025 the Cronos chain voted to issue again 70 billion CRO burned in 2021: [The Block](https://www.theblock.co/news/business/2025-03-18-cronos-blockchain-to-reissue-70-billion-burned-tokens-from-2021-as-controversial-vote-gets-approved-346717). This is the reason for the governance gap of section 11.
- **A forwarding address.** Noble's forwarding module registers an address whose incoming tokens are sent on over IBC, with a fallback address: [noble-assets/forwarding](https://github.com/noble-assets/forwarding). Its licence (BUSL-1.1) does not allow reuse: the idea can be taken, not the code.
- **ibc-go v11.2.0**: [locking and release per connection](https://github.com/cosmos/ibc-go/blob/v11.2.0/modules/apps/transfer/keeper/relay.go), [the rate limiter](https://github.com/cosmos/ibc-go/blob/v11.2.0/modules/apps/rate-limiting/keeper/flow.go#L14-L16).
- **Verana**: [VPR specification](https://verana-labs.github.io/verifiable-trust-vpr-spec/), [Verifiable Trust specification](https://verana-labs.github.io/verifiable-trust-spec/), [network governance framework](https://github.com/verana-labs/verana-council-gov/blob/main/network-gf/network-governance-framework.md), [verana-node](https://github.com/verana-labs/verana-node), [hub draft](verana-hub-spec-draft.md), [Model D tokenomics](../tokenomics/tokenomics-model-d.md).
