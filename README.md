# Rooms Protocol V1

Rooms supports community-funded token launches, trading, rewards, team vaults and escrow on Solana. New Rooms presales use USDC and launch on Raydium CPMM.

## Current interface

The [JSON IDL](./idl/rooms.json) defines 105 instructions, 27 account types and 63 events. Use the [generated TypeScript type](./idl/rooms.ts) with that same JSON. Both use program version `1.0.0` and Anchor IDL specification `0.1.0`. The version alone does not identify the release.

| Network | Status as of 28 December 2026 |
| --- | --- |
| Devnet | [Rooms program](https://explorer.solana.com/address/TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms?cluster=devnet) at `TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms`, upgraded at slot 538095278. The published IDL matches the deployed interface. |
| Mainnet | This release is Devnet only. |

The [historical changelog](./changelog/CHANGELOG.md) describes earlier deployments. Use the current IDL for account order, signer requirements, instruction arguments and event layouts.

## USDC presales

Use the Devnet USDC mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`. 1.00 USDC equals 1,000,000 raw units. Keep token amounts separate from SOL network fees and account rent, which use lamports.

1. Create the sale with a target and wallet limit. Read the sale and its admission terms to determine eligibility, minimum and remaining capacity. On Devnet, `expires_at = 0` means no deadline. Respect nonzero deadlines on existing sales.
2. Check the presale status before signing. New Devnet sales use `OpenWithTransferFees` (7) or `OpenWithRulesAndTransferFees` (8). Each deposit adds 3% to the wallet debit. Each withdrawal subtracts 3% from the payout. The fee is rounded down separately for each operation in raw USDC units. Only principal counts toward the goal and token allocation.
3. For example, contributing 10.00 USDC costs 10.30 USDC. Withdrawing that principal returns 9.70 USDC. Network reimbursement and refundable account deposits are separate.
4. The goal stays fixed. At graduation, the sponsor receives USDC for measured SOL costs using the signed conversion rate. The remaining USDC funds the Raydium pool. There is no second percentage fee or percentage limit on launch costs. Pool initialization must succeed for reimbursement to settle.
5. After graduation, claim the launch token allocation. Trading rewards and referral credits are separate claims.

### Signing presale transactions

For statuses 7 and 8, append the read-only launch terms PDA and the writable associated USDC account of the treasury recorded in those terms. Deposits append the cost consent PDA last, after that pair. Withdrawals omit cost consent. Team vault entries follow the same order after any admission grants. In a vault refund, the fee accounts follow the inner refund accounts.

New fixed-goal sales use `set_quote_launch_terms_with_cost_recovery` with zero `launch_fee_bps` and zero expiry. In the existing wire format, `max_cost_raw` equals the target minus one raw unit and `min_venue_quote_raw` is one raw unit. These values prevent a zero balance. Raydium also verifies that the pool can be initialized. The signed quote and measured expenses determine the actual charge.

Earlier sales retain their original fee, expiry and cost terms. Statuses 5 and 6 still require the original cost consent on deposit. Do not add transfer fee accounts to those sales.

### Sponsored transactions

A fee payer can fund the whole transaction in SOL. A sponsored payment can include USDC reimbursement in the same signed transaction. Check the fee payer, mint, source, destination, amount and expiry before signing. A fee quote can expire even if the sale has no deadline. If execution fails on chain, token transfers and account creation roll back, but the fee payer can still incur the network fee.

### Instruction guide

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

### Team vaults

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

## Teams and authority

Use `create_team`, `add_team_member` and `remove_team_member` for the persistent roster. Keep the roster separate from a sale’s recorded reward beneficiaries. Changes to the roster do not rewrite earned rewards. The trading ledger and governance accounts protect existing balances when removing a member.

`initialize_global_config` sets the protocol configuration. Both `rotate_rooms_authority` and `migrate_team_authority` require the upgrade authority, the new authority and a matching prior authority. Team authority migration preserves membership, governance and balances.

## Events

CPI event instruction data is Anchor's event envelope: the eight bytes `e4 45 a5 2e 51 cb 9a 1d`, followed by the event's eight-byte discriminator and its Borsh fields. Decode these fields using the canonical IDL. Transaction instruction/inner-instruction metadata is sufficient for this payload; a log-only Anchor event subscription does not receive these Rooms events. An IDL update alone does not update an existing log subscription or add the required accounts to a previously built transaction.

Consumers must resolve account indexes against the transaction's full account list and authenticate each event: its target and immediate caller must both be Rooms, and its sole account must be the canonical event-authority PDA. Reconstruct immediate callers from instruction stack heights. A matching byte prefix or program address alone is insufficient; reject direct top-level event dispatch and foreign callers. Only accept events from committed Rooms invocations in successful transactions; failed or caught invocation traces do not establish committed state. Metadata-only consumption covers direct Rooms instructions and its own error-propagating self-CPI routes. Foreign ancestor programs can catch failed child CPIs; require complete successful ancestor-outcome proof for those paths and reject missing proof.

For CPI events, preserve execution order and identify distinct events by transaction signature plus their exact outer-instruction and inner-instruction positions. Do not deduplicate by payload: several instructions can emit identical values in one transaction. Historical log events retain their original identities; changing carrier must not re-credit an already processed transaction.

Read `QuotePresaleDeposited` and `QuotePresaleRefunded` in execution order. The `amount` field records the change, `position_amount` gives the resulting principal and `escrowed_amount` gives the sale balance. Count a wallet once while its principal is positive. A partial refund keeps the wallet in the count. A full refund removes it.

## Existing positions

Use the USDC instructions above for new activity. The following historical instructions remain in the IDL but reject new activity on Devnet. They are not aliases for the USDC instructions.

- Room funding is disabled through `create_room` and `increase_contribution`.
- Escrow funding is disabled through `begin_escrow`.
- Vault setup, deposits and purchases are disabled through `vault_init`, `vault_init_automatic`, `vault_deposit`, `vault_buy`, `vault_buy_jupiter` and `vault_enter_presale`.
- `swap_raydium` accepts sales only. Jupiter vault execution is disabled. Reserved enum values preserve historical account layouts and cannot select a launch venue.

| Existing account | Settlement |
| --- | --- |
| Room | Use `decrease_contribution` for eligible refunds. For finalized rooms use `airdrop_tokens` for allocations and `claim_rewards` for earned rewards. |
| Trade | Use Raydium and a signed minimum output. Existing team positions use `vault_sell`, `vault_withdraw` and `vault_exit`. |
| Escrow | Keep the original sender, recipient and status. Use `approve_escrow`, `reject_escrow`, `withdraw_escrow` or `claim_escrow` as appropriate. |
| Referral | Redeem the original entitlement with `claim_referral`. |

Decode historical contribution amounts in lamports. Use `ContributionIncreased.lamports_added` for the accepted amount and the event’s resulting balances for reconciliation. Never add these amounts to USDC principal.

## Compatibility details

- Clients use Solana V1 transactions with inline account addresses and explicit compute-unit and loaded-account-data limits. V0/address-lookup-table transactions and ComputeBudget instructions are not used for these protocol flows.

- The current `remove_team_member` account order is `team`, `trading_ledger`, `governance`, `rooms_authority`. Derive and supply the guard PDAs even before a trading vault exists. The ledger seed uses the trading-vault PDA; do not interpret Anchor's stringified Rust expression in its seed metadata as a literal Solana seed.
- For non-Team contribution/claim instructions, an Anchor TypeScript client should pass the optional `roomTeam` as `null` explicitly, avoiding an uninitialized derived account.
- Account seed annotations are convenience metadata; the program enforces the actual account relationships. Consult the argument/account definitions rather than constructing arbitrary signed route instructions.
- `vault_exit` performs payout and membership removal atomically. Closed trading positions require indexing acknowledgement before rent reclamation.
- The program remains upgradeable. Confirm the deployed network interface before submitting transactions.
