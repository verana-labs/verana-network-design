# Genesis allocation of VNA

Status: working draft of 2026-12-31. **Decided on 2026-12-31: the table of section 1 is the starting point, and the release rule of lines 3 to 6 is a 12-month cliff followed by 36 months of continuous release, counted from the token launch (section 4). Nothing else is decided**: for each line, who holds it at genesis, in what form and under what release rule is open. The decisions to take are in [section 6](#6-decisions-to-take).

This document is the allocation that the genesis file of the first mainnet will implement. It becomes final when the token issuer signs it. The rules for building the genesis file, and the plan for airdrops and usage incentives, will be separate documents of this folder.

Audience: the token issuer, the Council's technical committee, the node team, counsel for the token file.

## 1. The table

The whole supply, 1,000,000,000 VNA, is created at genesis and never increased ([Model D](../tokenomics/tokenomics-model-d.md), §1 and §9).

| # | Line | Share | VNA | Purpose | Release |
| --- | --- | --- | --- | --- | --- |
| 1 | Foundation Treasury | 24% | 240,000,000 | | |
| 1a | of which liquidity | 6% | 60,000,000 | Listing and market-making | Drawn at the token launch and the listing |
| 1b | of which retained | 18% | 180,000,000 | Operation of the protocol, runway | Controlled by the Foundation |
| 2 | Network Bootstrap & Incentives | 20% | 200,000,000 | Grants to validators and ecosystems while fees do not cover the budgets | Released as grants, under vesting. No emission curve |
| 3 | Team & Advisors | 20% | 200,000,000 | The people who build the protocol | 12-month cliff, then 36 months |
| 4 | Founding Members Bootstrap | 12% | 120,000,000 | The first operators of the network | 12-month cliff, then 36 months |
| 5 | Private Round | 10% | 100,000,000 | The investors of the private round | 12-month cliff, then 36 months |
| 6 | Future Round Reserve | 7% | 70,000,000 | Later rounds | 12-month cliff, then 36 months, from the date it is used |
| 7 | Council Treasury | 5% | 50,000,000 | Budgets of the operation of the network | Controlled by the Council |
| 8 | Ecosystem / Partnerships | 2% | 20,000,000 | Partners and ecosystems | Against milestones |
| | **Total** | **100%** | **1,000,000,000** | | |

## 2. What the table implies

| Group | Lines | Share | VNA |
| --- | --- | --- | --- |
| Liquid at the token launch | 1a | 6% | 60,000,000 |
| Under a 12-month cliff, then 36 months | 3, 4, 5, 6 | 49% | 490,000,000 |
| Released against grants, budgets and milestones | 1b, 2, 7, 8 | 45% | 450,000,000 |

Nothing else is liquid at the token launch, and no line under a cliff can be sold during the year that follows it.

Three things are not lines of the table and must come from one of them:

- **The seats of the genesis validators.** Each seat is bonded with 1 VNA of the supply.
- **The operating VNA of the genesis corporations** (the Council members), which pay network fees from the first block.
- **The first VNA of a later network**, if other networks are opened ([topology](../topology/multi-network-options.md), section 5.5).

There is no line for airdrops. Earlier drafts had one of 2%; that share is now line 8.

## 3. Line by line

For each line: what is defined, and what is open. "Form at genesis" is a proposal in every case.

### 1. Foundation Treasury (24%)

- **Defined**: two parts, liquidity (6%) and retained (18%).
- **Proposed form at genesis**: two accounts of the Foundation, each under several keys. The liquidity account is free. The retained account is free as well, under the spending policy of the Foundation.
- **Open**: the entity that holds it is being formed; whether the retained account is also the `foundation_account` that receives the foundation budget of the distribution ([DIST-1] of the VPR specification), or a separate one; the policy for selling (the model asks treasuries to publish one).

### 2. Network Bootstrap & Incentives (20%)

- **Defined**: grants, not emission. It covers the period in which fees are below the budgets: the model pays validators first from the pool, and the shortfall comes from treasuries and grants, never from new tokens.
- **Proposed form at genesis**: one programme account, under several keys, not in the hands of any recipient. A grant leaves it when it is awarded, into a locked account of the recipient when the grant vests over time.
- **Proposed uses, to confirm**: the shortfall of validator budgets; the seats of the genesis validators and the operating VNA of the genesis corporations; the first VNA of a later network; the sponsorship of the first fees of verified organisations (the usage incentives of the airdrop plan).
- **Open**: who holds the account and who awards a grant; the rules and the schedule of the grants; how much of it each use may take.

### 3. Team & Advisors (20%)

- **Defined**: the share and the release rule.
- **Proposed form at genesis**: a reserve account of the issuer. A person's tokens move to a locked account in that person's name as they are earned. Reason: a lock on the chain cannot be undone, so tokens placed in the locked account of someone who then leaves cannot be taken back.
- **Open**: the list of recipients and the amount of each; the exact release rule (section 4); what "earned" means for each.

### 4. Founding Members Bootstrap (12%)

- **Defined**: the share and the release rule. Naming rule: this line is never labelled "Council".
- **To reconcile first**: the network governance framework states that membership of the Council confers no token allocation ([NGF-GOV-19]). The line has to be defined so that it is not a claim attached to membership: for instance a grant to an organisation for operating a validator during the bootstrap period, on stated conditions. Otherwise the line, or the clause, has to change.
- **Proposed form at genesis**: a reserve account of the issuer, as for line 3, with a locked account per recipient once its conditions are met. Not the account of the member corporation: that account, as the node builds it at genesis, carries no lock.
- **Open**: the recipients, the amount of each (equal or not), the conditions; whether a member that joins after genesis receives anything.

### 5. Private Round (10%)

- **Defined**: the share and the release rule.
- **Proposed form at genesis**: a reserve account of the issuer. The tokens are delivered to each investor, into a locked account, when the instrument of the round gives the right to them, which may be after genesis.
- **Open**: the list and the addresses.

### 6. Future Round Reserve (7%)

- **Defined**: the share; the release rule applies from the date the reserve is used.
- **Proposed form at genesis**: a reserve account of the issuer, not spendable without a recorded decision.
- **Open**: who decides to use it; what happens to what is never used (kept, or burned).

### 7. Council Treasury (5%)

- **Defined**: the share; its use, the budgets of the operation of the network.
- **To reconcile first**: the framework funds the Council after launch through the `council_budget` line of the distribution ([NGF-ECON-12]), and states that the Council does not issue or own the token ([NGF-POW-9]). A treasury held at genesis has to be stated as a budget reserve for the period in which the pool does not cover that line, with the same public accounting.
- **Proposed form at genesis**: the council account of the chain (`council_account`), which only a decision of the Council moves.
- **Open**: whether it is paid in full at genesis or released over time; its relation to line 2, which covers the same shortfall for validators.

### 8. Ecosystem / Partnerships (2%)

- **Defined**: the share; released against milestones.
- **Proposed form at genesis**: a programme account, as for line 2.
- **Open**: who holds it and who judges a milestone; whether airdrops, if any, come from this line.

## 4. The release rule "12-month cliff, then 36 months"

For lines 3 to 6.

**Decided (2026-12-31).** Nothing is released during the first 12 months. The tokens are then released over the 36 months that follow, starting from zero at the end of the cliff. The release is continuous: a little becomes available with every block, in a straight line, with no monthly step. It is complete 48 months after the start.

The start is the token launch, for lines 3, 4 and 5: one clock for the team, the founding members and the investors, whatever the date at which each recipient receives its tokens. For line 6 the start is the date at which the reserve is used.

Still to define: the date of the token launch itself, and who declares it. If it is the genesis, the two dates of each lock can be written into the genesis file. If it is later, they are known only then: tokens under the rule stay in reserve accounts until the date is declared (the proposal of section 3), or their locks are created at that date.

What the node offers for a locked account at genesis:

| Form | Supported by the genesis command | Fits the rule |
| --- | --- | --- |
| Release in a straight line between two dates | Yes | **Yes: this is the form to use.** The first date is the end of the cliff, the second is 36 months later. Before the first date nothing is released |
| Release of everything at one date | Yes | No |
| Release by periods | No: such an account has to be written into the genesis file directly, with its 36 periods | Not needed: it would serve a monthly step |

No form allows taking tokens back. A locked account cannot pay network fees with locked tokens: a recipient needs a small free amount, or a fee grant.

## 5. Accounts at genesis

A first view of the accounts that the genesis file would hold, with the proposals of section 3. Every VNA of the supply is in one of them.

| Account | Line | Held by | State |
| --- | --- | --- | --- |
| Foundation liquidity | 1a | Foundation | Free |
| Foundation retained | 1b | Foundation | Free, under policy |
| Bootstrap programme | 2 | To decide | Free, grants by decision |
| Validator seats | 2 | The chain (bonded) | 1 VNA per genesis validator |
| Genesis corporations | 2 | Each Council member | Free, operating amount |
| Team reserve | 3 | Issuer | Reserve |
| Founding members reserve | 4 | Issuer | Reserve |
| Private round reserve | 5 | Issuer | Reserve |
| Future round reserve | 6 | Issuer | Reserve |
| Council treasury | 7 | Council | Moved by Council decision |
| Ecosystem programme | 8 | To decide | Free, against milestones |

Locked accounts of recipients appear at genesis only for tokens that are already due to a recipient at that date.

## 6. Decisions to take

1. The entity that issues the token and signs this allocation, and the entity that holds each account of section 5.
2. Line 4: how it is defined so that it agrees with [NGF-GOV-19], or which of the two changes.
3. Line 7: a treasury at genesis beside the `council_budget` line, and how it is released.
4. Line 2: who awards a grant, for which uses, with which limits; and whether the seats of the validators, the operating VNA of the genesis corporations and the first VNA of later networks come from it.
5. The date of the token launch, from which the release rule is counted (section 4), and who declares it.
6. Lines 3 to 5: reserve accounts of the issuer with delivery when due (proposal), or locked accounts of the recipients from genesis.
7. Line 6: who decides to use it, and what becomes of what is not used.
8. Airdrops and usage incentives: from which line, if any.
9. The rule for accounts under one key: above which amount an account must be under several keys.

## 7. Consistency checks

- The lines sum to 100% and to 1,000,000,000 VNA.
- The groups of section 2 sum to 100%: 6% + 49% + 45%.
- `vna_total_supply` of the genesis file equals the sum of the balances of section 5, to the base unit (1 VNA = 1,000,000 `uvna`).
