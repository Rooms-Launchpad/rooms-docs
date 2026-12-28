# Rooms Protocol V1

Rooms supports community-funded token launches, trading, rewards, team vaults and escrow on Solana. New Rooms presales use USDC and launch on Raydium CPMM.

## Current interface

The [JSON IDL](./idl/rooms.json) defines 111 instructions, 27 account types and 66 events. Use the [generated TypeScript type](./idl/rooms.ts) with that same JSON. Both use program version `1.0.0` and Anchor IDL specification `0.1.0`. The version alone does not identify the release.

| Network | Status as of 28 December 2026 |
| --- | --- |
| Devnet | [Rooms program](https://explorer.solana.com/address/TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms?cluster=devnet) at `TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms`, upgraded at slot 536348560. The published IDL matches the deployed interface. |
| Mainnet | This release is Devnet only. |

The [historical changelog](./changelog/CHANGELOG.md) describes earlier deployments. Use the current IDL for account order, signer requirements, instruction arguments and event layouts.

## USDC presales

Use the Devnet USDC mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`. One USDC equals 1,000,000 raw units. Keep token amounts separate from SOL network fees and account rent, which use lamports.

1. Create the sale with a target and wallet limit. Read the sale and its admission terms to determine eligibility, minimum and remaining capacity. On Devnet, `expires_at = 0` means no deadline. Respect nonzero deadlines on existing sales.
2. Deposit USDC and track the resulting position. A refund reduces the position. A refundable setup deposit has its own release conditions. It is separate from principal and the network fee.
3. Read the launch terms before contributing. For a sale with cost recovery, the program enforces both a maximum launch cost and a minimum amount for the venue. A maximum is not a flat charge. The launch fee is separate.
4. After graduation, claim the launch token allocation. Trading rewards and referral credits are separate claims.

### Sponsored transactions

A fee payer can fund the whole transaction in SOL. A sponsored payment can include USDC reimbursement in the same signed transaction. No SOL swap is required for this payment. Check the fee payer, mint, source, destination, amount and expiry before signing. A fee quote can expire even if the sale has no deadline. If execution fails on chain, token transfers and account creation roll back, but the fee payer can still incur the network fee.

### USDC instruction guide

| Operation | Instructions |
| --- | --- |
| Create a sale and verify admission | `create_quote_presale`, `create_quote_presale_with_admission`, `verify_quote_presale_access` |
| Add or refund principal | `deposit_quote_presale`, `deposit_quote_presale_with_admission`, `refund_quote_presale`, `refund_quote_presale_with_admission` |
| Set terms and graduate | `set_quote_launch_terms`, `graduate_quote_presale`, `set_quote_launch_terms_with_cost_recovery`, `graduate_quote_presale_with_cost_recovery` |
| Claim launch tokens | `claim_quote_presale_allocation` |
| Verify account creation and rent | `assert_uninitialized_usdc_ata`, `assert_rent_reimbursement_pre`, `assert_rent_reimbursement_post`, `assert_quote_setup_deposit_cold`, `assert_quote_vault_buy_rent` |
| Lock or release a refundable deposit | `lock_quote_setup_deposit`, `release_quote_setup_deposit` |
| Trade and settle | `swap_quote_raydium`, `begin_quote_route`, `settle_quote_route` |
| Collect fees and manage rewards | `collect_quote_raydium_fees`, `freeze_quote_rewards`, `claim_quote_rewards`, `claim_quote_rewards_with_minimum` |
| Claim a cumulative referral entitlement | `claim_quote_referral`, `claim_quote_referral_with_minimum` |
| Open, approve, reject, withdraw or claim escrow | `begin_quote_escrow`, `approve_quote_escrow`, `reject_quote_escrow`, `withdraw_quote_escrow`, `claim_quote_escrow` |

The minimum-credit claim variants check the actual increase in the destination balance. When paying a fee from proceeds, the minimum must cover the reimbursement. An existing wallet balance is not proof of a successful claim.

### Team USDC vaults

Trading custody is separate from team rewards. Trade instructions check the expected revision. Reimbursed buys account for the full debit. Reimbursed sales credit net proceeds to the owners whose tokens were sold.

| Operation | Instructions |
| --- | --- |
| Initialize governance and custody | `initialize_team_governance_sponsored`, `initialize_team_roster_revision`, `initialize_quote_vault` |
| Manage permissions and limits | `set_quote_vault_admin`, `set_quote_vault_rule`, `set_quote_vault_trader`, `transfer_quote_vault_owner` |
| Move funds and withdraw tokens | `move_quote_vault_funds`, `withdraw_quote_vault_tokens` |
| Buy on Raydium | `open_quote_vault_trade`, `open_quote_vault_trade_with_reimbursement`, `open_quote_vault_trade_with_rent_reimbursement` |
| Sell on Raydium | `sell_quote_vault_trade`, `sell_quote_vault_trade_with_reimbursement` |
| Prepare or close an entry proof | `stage_quote_vault_entry_proof`, `close_quote_vault_entry_proof` |
| Enter a sale | `enter_quote_vault_presale`, `enter_quote_vault_presale_with_admission`, `enter_quote_vault_presale_with_proof` |
| Enter with rent reimbursement | `enter_quote_vault_presale_with_rent_reimbursement`, `enter_quote_vault_presale_with_admission_and_rent_reimbursement`, `enter_quote_vault_presale_with_proof_and_rent_reimbursement` |
| Settle a position | `settle_quote_vault_presale`, `settle_quote_vault_presale_with_rent_reimbursement` |

### Retired routes

New Pump and PumpSwap entries are rejected. The IDL retains `sell_quote_vault_pump_trade`, `sell_quote_vault_pump_trade_with_reimbursement` and `collect_quote_pump_fees` for existing positions. An instruction in the IDL does not guarantee a supported route.

## Shared and historical interfaces

The SOL instructions below apply to the older account model. Do not use SOL fields to calculate USDC positions or backer counts.

The IDL defines room types `Open`, `AccessCode`, `Riddle` and `Approval`. Open rooms verify access automatically; other types require a verified `RoomAccess`. Reward structures are `Equal`, `Creator`, `Custom` and `Team`. Equal rewards use contribution weights with the creator bonus; Creator and Custom rewards pay the designated recipient. Team rooms seal a reward snapshot from a persistent Team roster. Later membership changes do not alter that room's sealed reward owners.

`freeze_rewards` requires the Rooms authority and applies to contributors in finalized Equal rooms, with the creator exempt. It checks one token account against half the contributor's allocation, rounded down. Initialized accounts must belong to the contributor and match the room mint. A closed canonical Token-2022 associated address counts as zero when it is System-owned and has empty data, including when it holds native SOL. Previously earned rewards remain claimable after a freeze.

### Raydium CPMM interface

`RoomPlatform` is `PumpFun = 0`, `Raydium = 1`. Historical platform discriminants from retired programs must not be interpreted with this IDL. The former Meteora launch, swap, fee-collection and dynamic-fee-sharing instructions are absent.

| Devnet account | Address |
| --- | --- |
| Raydium CPMM program | `DRaycpLY18LhpbydsBWbVJtxpNv9oXPgjRSfpF2bWpYb` |
| CPMM config 6 | `8Pg5wr9H5i2GKbiH8315UiM1W9LJQT2tNiuqBeaoGKjz` |
| Pool creation-fee receiver | `3oE58BKVt8KuYkGxx8zBojugnymWmBiyafWgMrnb6eYy` |

## Shared and SOL instruction reference

Account order, signer/writable flags, arguments, discriminators, layouts and error numbers are defined by the JSON IDL. SOL values use integer lamports and token amounts use raw integer base units. Use integer arithmetic and preserve `u64`/`u128` precision when consuming the interface.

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
| `create_room` | Create a Raydium CPMM launch, including optional team association. |
| `increase_contribution` | Add SOL to an unfinalized room within its contribution limits. |
| `decrease_contribution` | Withdraw a specified amount before finalization, subject to contribution rules. |
| `migrate_pump_pool` | Migrate the finalized PumpFun launch to PumpSwap. |
| `finalize_raydium` | Create a CPMM pool, revoke mint authority and burn all issued LP tokens atomically. |
| `airdrop_tokens` | Distribute token allocations using a cumulative allocation target in basis points. |

### Swaps and fee rewards

| Instruction | Behavior |
| --- | --- |
| `swap_pump` | Sell an existing position through the Rooms PumpSwap route with a mandatory minimum output. |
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
| `vault_init_automatic` | The governance owner signs and funds the empty SOL vault. The Rooms authority cannot be the payer. Existing vaults cannot be reinitialized. |
| `vault_set_admin` | Update a team admin flag under owner authority. |
| `vault_transfer_owner` | Transfer ownership with signatures from both owners; balances and trader flags remain unchanged. |
| `vault_migrate_rules` | Initialize the vault rules and derive invested cost from the complete list of open trades, ordered by trade ID. A signer pays for the new account. |
| `vault_set_rule` | The owner sets the invested cap or maximum quote slippage. |
| `vault_set_trade_limit` | The owner sets the immediate vault-wide trade limit from 100 to 5000 basis points. |
| `vault_set_trader` | The owner enables a member or disables a trader with no open positions. A disabled trader can still withdraw their own free balance. |
| `vault_deposit` | Deposit the trader's own SOL into their free balance. |
| `vault_withdraw` | Withdraw the signer's own free balance to their recorded wallet. |
| `vault_buy` | Open a proportional position through Raydium using the expected vault revision. |
| `vault_sell` | Sell from the whole team lot or the signer’s own part using the expected vault revision. Credit net proceeds by tokens sold. |
| `vault_buy_jupiter`, `vault_sell_jupiter` | Jupiter ExactIn vault trade ABI. Execution is disabled on Devnet. |
| `vault_exit` | Remove a member with no open positions. Paying out a free balance requires that wallet's signature. Owners must transfer ownership before leaving. |
| `commit_rewards_to_vault` | Commit the signer's whole eligible claim for a room into their own free balance using shared claim accounting. |
| `vault_acknowledge_trade` | Acknowledge indexing of a closed trade under Rooms authority before account reclamation. |
| `vault_close_trade_account` | Reclaim an acknowledged, closed trade account's rent to its original payer. |
| `vault_close_lot_account` | Reclaim a fully sold lot account’s rent to its recorded payer. |
| `vault_enter_presale` | SOL vault presale entry is disabled. USDC vault entry uses the separate instructions above. |
| `vault_settle_presale` | Settlement requires an existing pending position. New SOL vault entries are disabled. |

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

## Events

CPI event instruction data is Anchor's event envelope: the eight bytes `e4 45 a5 2e 51 cb 9a 1d`, followed by the event's eight-byte discriminator and its Borsh fields. Decode these fields using the canonical IDL. Transaction instruction/inner-instruction metadata is sufficient for this payload; a log-only Anchor event subscription does not receive these Rooms events. An IDL update alone does not update an existing log subscription or add the required accounts to a previously built transaction.

Consumers must resolve account indexes against the transaction's full account list and authenticate each event: its target and immediate caller must both be Rooms, and its sole account must be the canonical event-authority PDA. Reconstruct immediate callers from instruction stack heights. A matching byte prefix or program address alone is insufficient; reject direct top-level event dispatch and foreign callers. Only accept events from committed Rooms invocations in successful transactions; failed or caught invocation traces do not establish committed state. Metadata-only consumption covers direct Rooms instructions and its own error-propagating self-CPI routes. Foreign ancestor programs can catch failed child CPIs; require complete successful ancestor-outcome proof for those paths and reject missing proof.

For CPI events, preserve execution order and identify distinct events by transaction signature plus their exact outer-instruction and inner-instruction positions. Do not deduplicate by payload: several instructions can emit identical values in one transaction. Historical log events retain their original identities; changing carrier must not re-credit an already processed transaction.

For USDC, read `QuotePresaleDeposited` and `QuotePresaleRefunded`. The `amount` is the change, `position_amount` is the resulting principal and `escrowed_amount` is the resulting sale balance. Count a contributor once while their principal is positive. Ignore any SOL contribution field when displaying that position.

For SOL, contribution events contain executed results. `ContributionIncreased.lamports_added` is the accepted amount, which may be below the requested instruction amount; `current_contribution`, `total_raised` and `users` are the resulting contribution, room total and contributor count. Use these event fields for accounting rather than the requested instruction argument.

## Compatibility details

- Clients use Solana V1 transactions with inline account addresses and explicit compute-unit and loaded-account-data limits. V0/address-lookup-table transactions and ComputeBudget instructions are not used for these protocol flows.

- The current `remove_team_member` account order is `team`, `trading_ledger`, `governance`, `rooms_authority`. Derive and supply the guard PDAs even before a trading vault exists. The ledger seed uses the trading-vault PDA; do not interpret Anchor's stringified Rust expression in its seed metadata as a literal Solana seed.
- For non-Team contribution/claim instructions, an Anchor TypeScript client should pass the optional `roomTeam` as `null` explicitly, avoiding an uninitialized derived account.
- Account seed annotations are convenience metadata; the program enforces the actual account relationships. Consult the argument/account definitions rather than constructing arbitrary signed route instructions.
- `vault_exit` performs payout and membership removal atomically. Closed trading positions require indexing acknowledgement before rent reclamation.
- The program remains upgradeable. Confirm the deployed network interface before submitting transactions.
