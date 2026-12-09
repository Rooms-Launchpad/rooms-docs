# Rooms Protocol V1

Rooms is a Solana protocol for community-funded token launches, token allocation, trading fee rewards, team custody and SOL escrow.

## Current interface

Program: `TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms`
IDL program version: `1.0.0` · Anchor IDL specification: `0.1.0`
Updated: **9 December 2026**.

The canonical interface is [idl/rooms.json](./idl/rooms.json), with its generated TypeScript type at [idl/rooms.ts](./idl/rooms.ts). It contains 52 instructions and 36 event definitions, including two Jupiter vault entries whose execution is disabled on Devnet. [Historical V1 changelog](./changelog/CHANGELOG.md) records the earlier interface.

| Network | Program address | Interface status |
| --- | --- | --- |
| Devnet | `TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms` | Deployed and matches the published IDL. Equal-room reward freezing supports closed associated token accounts. Raydium launch permission is present as of 29 October 2026. |
| Mainnet | — | This program/interface is not deployed on mainnet. |

The canonical IDL targets the current Devnet deployment, including Devnet Raydium CPMM config 6. Existing vault, ledger, and trade accounts retain their layouts and PDA addresses. Trading Rules v2 adds separate rules and lot accounts. It does not describe accounts belonging to retired program IDs; those accounts are not migrated to this program.

## Protocol model

A room accepts SOL contributions before finalization. PumpFun launches migrate to PumpSwap; Raydium launches create CPMM pools. Raydium raise targets are 30, 90 or 180 SOL. Token allocations are proportional to contributions, and `airdrop_tokens` uses a cumulative allocation target so an already-paid target cannot pay twice.

The IDL defines room types `Open`, `AccessCode`, `Riddle` and `Approval`. Open rooms verify access automatically; other types require a verified `RoomAccess`. Reward structures are `Equal`, `Creator`, `Custom` and `Team`. Equal rewards use contribution weights with the creator bonus; Creator and Custom rewards pay the designated recipient. Team rooms seal a reward snapshot from a persistent Team roster. Later membership changes do not alter that room's sealed reward owners.

`freeze_rewards` requires the Rooms authority and applies to contributors in finalized Equal rooms, with the creator exempt. It checks one token account against half the contributor's allocation, rounded down. Initialized accounts must belong to the contributor and match the room mint. A closed canonical Token-2022 associated address counts as zero when it is System-owned and has empty data, including when it holds native SOL. Previously earned rewards remain claimable after a freeze.

Team fee rewards and team trading funds use separate vaults. Every buy takes the same fraction of eligible traders' free balances, with indivisible lamports assigned by largest remainder and then by lower ledger slot. The opener must be a current trader with positive free balance.

The owner sets the trade limit (default 2000 bps, range 100–5000), invested cap (default 6000 bps, range 1000–10000), and maximum quote slippage (default 500 bps, range 100–1500). Remaining open-lot cost basis determines invested capital. The program applies the trade limit and invested cap to each buy. A cap decrease or withdrawal can leave the vault above its cap, which blocks subsequent buys until sufficient headroom exists.

Any current trader can submit a team sale. Any lot owner can sell up to their own remaining tokens. Team sales allocate tokens by each owner's remaining token share. Net proceeds follow the number of tokens each owner sold and are credited to their free balance. An own sale leaves the other owners' parts unchanged. The owner controls trader permissions. A trader cannot be disabled while they own an open position.

On Devnet, vault token trading routes through the Rooms PumpSwap or Raydium swap instruction and accepts supported Rooms-launched tokens with canonical route accounts. Clients pass a fresh quote's absolute minimum output and the expected vault revision. The client applies the configured slippage ceiling when quoting. The program validates actual output against the signed minimum and rejects stale revisions. Launch rewards enter trading balances through the claimant's explicit `commit_rewards_to_vault`, sharing the same claim checkpoint as a wallet claim. Jupiter vault trading is disabled on Devnet.

**Vault presales are disabled.** Their instruction/account definitions are present in the IDL, but entry and the complete allocation/refund lifecycle are not enabled.

## Raydium CPMM interface

`RoomPlatform` is `PumpFun = 0`, `Raydium = 1`. Historical platform discriminants from retired programs must not be interpreted with this IDL. The former Meteora launch, swap, fee-collection and dynamic-fee-sharing instructions are absent.

| Devnet account | Address |
| --- | --- |
| Raydium CPMM program | `DRaycpLY18LhpbydsBWbVJtxpNv9oXPgjRSfpF2bWpYb` |
| CPMM config 6 | `8Pg5wr9H5i2GKbiH8315UiM1W9LJQT2tNiuqBeaoGKjz` |
| Pool creation-fee receiver | `3oE58BKVt8KuYkGxx8zBojugnymWmBiyafWgMrnb6eYy` |

The shared launch authority is derived from `[b"raydium_launch_authority"]` under the Rooms program. Raydium's permission is derived from `[b"permission", launch_authority]` under CPMM. Finalization requires this permission; the current Devnet permission is present and matches the launch authority as of 29 October 2026. Each room's `room_vault` is its pool creator and creator-fee recipient.

| Raise target | Minimum contribution | Maximum contribution | Tokens deposited into liquidity | Contributor allocation |
| --- | ---: | ---: | ---: | ---: |
| 30 SOL | 0.045 SOL | 0.45 SOL | 333,333,334 | 666,666,666 |
| 90 SOL | 0.108 SOL | 1.08 SOL | 166,666,667 | 833,333,333 |
| 180 SOL | 0.2025 SOL | 2.025 SOL | 111,111,112 | 888,888,888 |

Launch tokens use Token-2022, six decimals and a total supply of one billion. Token allocation is `floor(room.token_allocation * user.lamports_contributed / room.raised_lamports)`, calculated in raw integer units. Mint authority is revoked at finalization.

The targets include the 0.15 SOL CPMM creation fee and launch account costs. Those costs are paid from the room vault, reducing the SOL deposited as liquidity; the finalization signer does not fund pool creation or launch rent. The transaction fee payer still pays Solana network fees. Contribution charges remain 3% in addition to accepted principal, plus a 0.0021 SOL first-contribution token-account reserve. Finalization retains contributor token-account reserves.

Config 6 currently charges 0.005% ordinary trading fees plus 1.495% creator fees, collected exclusively in WSOL in either trade direction. Its current default creator-fee protocol deduction is zero. Rates and creator-specific deductions may change; collection accounts for actual net WSOL. Finalization rejects disabled/repriced configurations and a default creator-fee deduction above 5%. All issued LP tokens are burned; ordinary LP fees remain in the pool and are not distributed.

For net collected creator fees `C`, the admin receives `floor(C / 4)`, referrals receive `floor((C - admin) / 5)`, and room rewards receive the remainder: approximately 25% / 15% / 60%. Collection includes earlier direct permissionless Raydium collections into the canonical room WSOL account, refunds temporary account rent, and supports zero-fee retries.

Swaps through Rooms additionally charge 0.5% from WSOL input on buys or WSOL output on sells. `min_out` is an absolute output floor from an off-chain quote, net of this wrapper fee. A sell closes the WSOL output account to the caller, including any preexisting WSOL and rent; the swap event reports only the new net trade output. New pools enforce their stored `open_time` before swaps.

## Instruction reference

Account order, signer/writable flags, arguments, discriminators, layouts and error numbers are defined by the JSON IDL. All SOL values use integer lamports; token amounts use raw integer base units. Use integer arithmetic and preserve `u64`/`u128` precision when consuming the interface.

### Configuration and access

| Instruction | Behavior |
| --- | --- |
| `initialize_global_config` | Initialize the protocol configuration and fee accounts. |
| `rotate_rooms_authority` | Replace `GlobalConfig.rooms_authority`; requires the program upgrade authority and new authority to sign, and the expected old authority to match. |
| `migrate_team_authority` | Replace a Team's expected old authority with the current configured Rooms authority; requires the program upgrade authority and new authority to sign. Roster, governance, reward snapshots and balances remain unchanged. |
| `verify_access` | Verify a signed, time-bounded authorization for a gated room. |

### Launches and contributions

| Instruction | Behavior |
| --- | --- |
| `create_room` | Create a PumpFun or Raydium CPMM launch, including optional team association. |
| `increase_contribution` | Add SOL to an unfinalized room within its contribution limits. |
| `decrease_contribution` | Withdraw a specified amount before finalization, subject to contribution rules. |
| `finalize_pump` | Finalize a PumpFun launch with token metadata. |
| `migrate_pump_pool` | Migrate the finalized PumpFun launch to PumpSwap. |
| `finalize_raydium` | Create a CPMM pool, revoke mint authority and burn all issued LP tokens atomically. |
| `airdrop_tokens` | Distribute token allocations using a cumulative allocation target in basis points. |

### Swaps and fee rewards

| Instruction | Behavior |
| --- | --- |
| `swap_pump` | Buy or sell through the Rooms PumpSwap route with a mandatory minimum output. |
| `swap_raydium` | Buy or sell through CPMM with an absolute minimum output net of the Rooms wrapper fee. |
| `collect_pump_fees` | Collect PumpSwap creator fees into the room reward flow. |
| `collect_raydium_fees` | Collect net WSOL creator fees, unwrap SOL and accrue room rewards. |
| `claim_rewards` | Claim the signer's eligible accumulated launch rewards. |
| `freeze_rewards` | Freeze eligible Equal-room reward accumulation under the holding rule. |

### Teams and reward snapshots

| Instruction | Behavior |
| --- | --- |
| `create_team` | Create a persistent team roster and its separate fee-reward vault. |
| `add_team_member` | Add a wallet to the persistent team roster. |
| `remove_team_member` | Remove a wallet with governance and trading-ledger custody guards. |
| `seal_room_team` | Snapshot and seal a Team room's reward owners from the linked roster. |
| `sweep_room_to_team_vault` | Move collected Team-room fee rewards into the team reward vault. |

### Team trading vaults

| Instruction | Behavior |
| --- | --- |
| `initialize_team_governance` | Bootstrap the team owner/admin identities. |
| `vault_init` | Owner-signed creation of separate trading-vault accounts; enables the owner as the initial trader. |
| `vault_init_automatic` | Configured Rooms authority creates an empty vault for the existing governance owner; defaults to 20% and owner participation. Cannot reinitialize existing vaults. |
| `vault_set_admin` | Update a team admin flag under owner authority. |
| `vault_transfer_owner` | Transfer ownership with signatures from both owners; balances and trader flags remain unchanged. |
| `vault_migrate_rules` | Initialize the vault rules and derive invested cost from the complete list of open trades, ordered by trade ID. A signer pays for the new account. |
| `vault_set_rule` | The owner sets the invested cap or maximum quote slippage. |
| `vault_set_trade_limit` | The owner sets the immediate vault-wide trade limit from 100 to 5000 basis points. |
| `vault_set_trader` | The owner enables a member or disables a trader with no open positions. A disabled trader can still withdraw their own free balance. |
| `vault_deposit` | Deposit the trader's own SOL into their free balance. |
| `vault_withdraw` | Withdraw the signer's own free balance to their recorded wallet. |
| `vault_buy` | Open a proportional position in a Rooms-launched token through an allowed direct swap route, using the expected vault revision. |
| `vault_sell` | Sell from the whole team lot or the signer’s own part using the expected vault revision. Credit net proceeds by tokens sold. |
| `vault_buy_jupiter`, `vault_sell_jupiter` | Jupiter ExactIn vault trade ABI. Execution is disabled on Devnet. |
| `vault_exit` | Remove a member with no open positions. Paying out a free balance requires that wallet's signature. Owners must transfer ownership before leaving. |
| `commit_rewards_to_vault` | Commit the signer's whole eligible claim for a room into their own free balance using shared claim accounting. |
| `vault_acknowledge_trade` | Acknowledge indexing of a closed trade under Rooms authority before account reclamation. |
| `vault_close_trade_account` | Reclaim an acknowledged, closed trade account's rent to its original payer. |
| `vault_close_lot_account` | Reclaim a fully sold lot account’s rent to its recorded payer. |
| `vault_enter_presale` | Reserved ABI; vault presale entry is disabled in this release. |
| `vault_settle_presale` | Reserved settlement ABI; the vault presale lifecycle is not enabled in this release. |

### Referrals

| Instruction | Behavior |
| --- | --- |
| `initialize_referral_vault` | Initialize the separate referral reward vault. |
| `claim_referral` | Claim against a signed cumulative referral entitlement with expiry. |
| `sweep_referral_vault` | Move an authorized explicit amount of referral-vault SOL to the configured admin vault. |

### Escrow

| Instruction | Behavior |
| --- | --- |
| `begin_escrow` | Create or top up a sender-to-recipient SOL escrow. |
| `approve_escrow` | Approve a pending escrow as recipient. |
| `reject_escrow` | Reject an escrow as recipient. |
| `withdraw_escrow` | Reclaim an unapproved escrow as sender. |
| `claim_escrow` | Claim an approved escrow as recipient, applying the protocol fee. |

## Account and event definitions

The IDL includes `Escrow`, `GlobalConfig`, `ReferralClaim`, `Room`, `RoomAccess`, `RoomTeam`, `RoomUser`, `Team`, `TeamGovernance`, `TradingVault`, `VaultLedger`, `VaultLot`, `VaultPresalePosition`, `VaultRules`, `VaultTrade`. System-owned SOL vaults and authority PDAs are supplied as instructed by the account definitions; their native SOL is not an Anchor account struct.

Events expose contributions, launches, swaps, reward collection/claims, referral claims, escrow transitions, authority/governance changes and trading-vault activity. Their exact fields and the program error codes are defined in the IDL. `Airdrop` remains an event definition only: `airdrop_tokens` does not emit it, including on successful distribution. Disabled presale definitions do not imply an available event-producing lifecycle.

### CPI event instructions

The interface has 52 canonical instruction names. The former `_v2` entrypoints and legacy log-only event handlers are removed. The 38 instruction definitions below include the CPI account envelope. Account data layouts and PDA seeds remain compatible with the previous CPI interface.

Events use authenticated Rooms self-CPI inner instructions. There is no duplicate `Program data:` log event or log fallback; event-emission failure propagates as an instruction failure. The other 14 instruction interfaces omit the event envelope.

| Instructions | CPI event availability |
| --- | --- |
| `create_room`, `increase_contribution`, `decrease_contribution`, `finalize_pump`, `finalize_raydium`, `migrate_pump_pool`, `seal_room_team` | Enabled. |
| `swap_raydium`, `collect_pump_fees`, `collect_raydium_fees`, `claim_rewards`, `freeze_rewards`, `commit_rewards_to_vault` | Enabled. |
| `vault_init`, `vault_init_automatic`, `vault_set_admin`, `vault_transfer_owner`, `vault_set_trade_limit`, `vault_set_trader`, `vault_deposit`, `vault_withdraw`, `vault_buy`, `vault_sell`, `vault_exit`, `vault_migrate_rules`, `vault_set_rule` | Enabled. |
| `vault_buy_jupiter`, `vault_sell_jupiter` | Present in the IDL. Execution is disabled on Devnet. |
| `rotate_rooms_authority`, `migrate_team_authority`, `claim_referral` | Enabled. |
| `begin_escrow`, `approve_escrow`, `reject_escrow`, `withdraw_escrow`, `claim_escrow` | Enabled. |
| `vault_enter_presale`, `vault_settle_presale` | Present in the IDL; presale lifecycle remains disabled. |

Instructions outside this table do not gain an event envelope. `swap_pump` emits no Rooms event, and `airdrop_tokens` does not emit the defined `Airdrop` event. Event presence remains conditional on the instruction's behavior; successful non-emitting instructions need not produce an event.

Event-enabled instructions group their original accounts under `base` and append `events.event_authority` and `events.program`. The event authority is the PDA derived from `[b"__event_authority"]` under the Rooms program. The appended program account must be the executable Rooms program. Both appended accounts are read-only and are not transaction signers; the program signs the event authority inside its event self-CPI. Use the exact nesting and order in the IDL. Missing optional accounts in `base` need their explicit program-ID sentinel on the wire; Anchor TypeScript callers should supply `null` explicitly.

For `vault_buy` and `vault_sell`, the Raydium remaining-account route is the flattened canonical `swap_raydium` account list: 22 metas, including its two event accounts. The Pump route remains 29 metas. The old 20-meta Raydium route is no longer accepted.

Trading Rules v2 changes the vault buy and sell instruction data and account lists. `VaultTradeSoldV2` reports the selling signer, scope, new revision, and each owner’s post-sell tokens, remaining cost basis, and free balance. `VaultRuleChanged` reports the changed setting and old and new values. Existing callers must use the current IDL and account lists. Calls using removed suffixed discriminators or old log-only account lists fail. Rebuild cached unsigned transactions and collect fresh signatures; do not edit signed transaction bytes.

CPI event instruction data is Anchor's event envelope: the eight bytes `e4 45 a5 2e 51 cb 9a 1d`, followed by the event's eight-byte discriminator and its Borsh fields. Decode these fields using the canonical IDL. Transaction instruction/inner-instruction metadata is sufficient for this payload; a log-only Anchor event subscription does not receive these Rooms events. An IDL update alone does not update an existing log subscription or add the required accounts to a previously built transaction.

Consumers must resolve account indexes against the transaction's full account list and authenticate each event: its target and immediate caller must both be Rooms, and its sole account must be the canonical event-authority PDA. Reconstruct immediate callers from instruction stack heights. A matching byte prefix or program address alone is insufficient; reject direct top-level event dispatch and foreign callers. Only accept events from committed Rooms invocations in successful transactions; failed or caught invocation traces do not establish committed state. Metadata-only consumption covers direct Rooms instructions and its own error-propagating self-CPI routes. Foreign ancestor programs can catch failed child CPIs; require complete successful ancestor-outcome proof for those paths and reject missing proof.

For CPI events, preserve execution order and identify distinct events by transaction signature plus their exact outer-instruction and inner-instruction positions. Do not deduplicate by payload: several instructions can emit identical values in one transaction. Historical log events retain their original identities; changing carrier must not re-credit an already processed transaction.

Contribution events contain executed results. `ContributionIncreased.lamports_added` is the accepted amount, which may be below the requested instruction amount; `current_contribution`, `total_raised` and `users` are the resulting contribution, room total and contributor count. Use these event fields for accounting rather than the requested instruction argument.

## Compatibility details

- Clients use Solana V1 transactions with inline account addresses and explicit compute-unit and loaded-account-data limits. V0/address-lookup-table transactions and ComputeBudget instructions are not used for these protocol flows.

- The current `remove_team_member` account order is `team`, `trading_ledger`, `governance`, `rooms_authority`. Derive and supply the guard PDAs even before a trading vault exists. The ledger seed uses the trading-vault PDA; do not interpret Anchor's stringified Rust expression in its seed metadata as a literal Solana seed.
- For non-Team contribution/claim instructions, an Anchor TypeScript client should pass the optional `roomTeam` as `null` explicitly, avoiding an uninitialized derived account.
- Account seed annotations are convenience metadata; the program enforces the actual account relationships. Consult the argument/account definitions rather than constructing arbitrary signed route instructions.
- `vault_exit` performs payout and membership removal atomically. Closed trading positions require indexing acknowledgement before rent reclamation.
- The program remains upgradeable. Confirm the deployed network interface before submitting transactions.
