# Rooms Protocol V1

Rooms supports community-funded token launches, trading, rewards, team vaults and escrow on Solana. New Rooms presales use USDC and launch on Raydium CPMM.

## Current interface

The [JSON IDL](./idl/rooms.json) defines 110 instructions, 27 account types and 65 events. Use the [generated TypeScript type](./idl/rooms.ts) with that same JSON. Both use program version `1.0.0` and Anchor IDL specification `0.1.0`. The version alone does not identify the release.

| Network | Status as of 31 December 2026 |
| --- | --- |
| Devnet | [Rooms program](https://explorer.solana.com/address/TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms?cluster=devnet) at `TWexqA2EZiSZEvu2vVdvmHnpew3Xx9wkjgLToBrooms`, [upgraded at slot 539081885](https://explorer.solana.com/tx/5VyPF4tKPTASYPhi97a3HTnk5n8YkT5C7k6Mbgk3TpiWd6vPWRR9qP5xYWeGhCd1mvHrK4VEPfAWmnjpmc29auHF?cluster=devnet). The published IDL matches the deployed interface. |
| Mainnet | This release is Devnet only. |

The [historical changelog](./changelog/CHANGELOG.md) describes earlier deployments. Use the current IDL for account order, signer requirements, instruction arguments and event layouts.

## USDC presales

Each wallet or team vault can hold **at most one whole ticket per sale**. Everyone pays the same ticket price. At graduation, each ticket entitles its holder to 1% of the total token supply. A vault shares its one ticket among participating members.

### Choose a price and a supply split

The creator chooses one of four prices and one of seven ticket counts. The table shows the funding goal for each of the 28 combinations. Fees are separate. The pool receives the remaining share of the token supply.

Devnet also sells a $10.00 test ticket at the same 50–80 counts, for 35 combinations and goals from $500.00 to $800.00. It exists to test the whole path with little money, is available only on Devnet, and is removed before mainnet opens.

| Tickets | Backer share | Pool share | $100.00 ticket | $250.00 ticket | $1,000.00 ticket | $2,500.00 ticket |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 50 | 50% | 50% | $5,000.00 | $12,500.00 | $50,000.00 | $125,000.00 |
| 55 | 55% | 45% | $5,500.00 | $13,750.00 | $55,000.00 | $137,500.00 |
| 60 | 60% | 40% | $6,000.00 | $15,000.00 | $60,000.00 | $150,000.00 |
| 65 | 65% | 35% | $6,500.00 | $16,250.00 | $65,000.00 | $162,500.00 |
| 70 | 70% | 30% | $7,000.00 | $17,500.00 | $70,000.00 | $175,000.00 |
| 75 | 75% | 25% | $7,500.00 | $18,750.00 | $75,000.00 | $187,500.00 |
| 80 | 80% | 20% | $8,000.00 | $20,000.00 | $80,000.00 | $200,000.00 |

Use the Devnet USDC mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`. The quote mint uses six decimals. Multiply the ticket price in whole dollars by 1,000,000 to get its raw amount. Use integer arithmetic for all amounts. SOL network fees and account rent use lamports.

For example, 70 tickets at $100.00 set a $7,000.00 goal. Backers receive 70% of the supply and the pool receives 30%. At creation, the program requires `target_amount` to be an exact multiple of `max_contribution`. Their quotient is the ticket count. When setting launch terms, the program checks that the pool allocation matches that count.

| Instruction field | Calculation | Example raw value |
| --- | --- | ---: |
| `max_contribution` | Ticket price in raw quote units | `100000000` |
| `target_amount` | `max_contribution × ticket_count` | `7000000000` |
| `pool_token_amount` | `(100 − ticket_count) × 10000000000000` in raw launch tokens | `300000000000000` |
| `expires_at` | Zero for a new Rooms sale with no deadline | `0` |

For a gated sale, Rooms sets `minimum_contribution` to one raw unit in `create_quote_presale_with_admission`. The buyer must still pass the admission checks and pay the full ticket price.

### Buy, refund and claim

1. Check the sale status, admission rules, remaining capacity and the buyer’s current position. A deposit requires an empty position and room for a full ticket. Set `amount` to `max_contribution` for both deposits and refunds. The program rejects partial payments, top-ups, second tickets and partial refunds.
2. For `OpenWithTransferFees` (7) and `OpenWithRulesAndTransferFees` (8), add 3% to the deposit debit and subtract 3% from the refund payout. Round each fee down in raw quote units. A $100.00 ticket costs $103.00 to buy and returns $97.00 on refund, before separate network reimbursements or account deposits. Only the $100.00 principal counts toward the goal.
3. Reaching the goal triggers graduation. Under the transfer fee schedule, measured SOL costs are reimbursed from the raise at the signed conversion rate. The remaining funds seed the Raydium pool. There is no second percentage fee. Pool initialization and reimbursement settle atomically.
4. After graduation, claim the launch tokens. Each whole ticket receives 10,000,000 tokens out of a supply of 1,000,000,000. Trading rewards and referral credits are separate claims.

### Identify older sales

Before graduation, a nonzero `QuotePresale.contributor_token_amount` identifies a whole-ticket sale. It records the **total** backer allocation in raw launch tokens, equal to `ticket_count × 10000000000000`. A zero value identifies an earlier sale, even when its goal and wallet limit match a row above. After graduation both versions store the final allocation, so check the status first.

Preserve earlier sales’ signed terms and any positive expiry. Older positions may hold partial balances. On a pre-upgrade sale with ticket pricing, a holder can complete a partial position up to the remaining capacity or refund the outstanding principal in full. The last buyer can fill a smaller remainder. These exceptions apply only to older sales.

### Signing presale transactions

For statuses 7 and 8, append the read-only launch terms PDA and the writable associated USDC account of the treasury recorded in those terms. Deposits append the cost consent PDA last, after that pair. Withdrawals omit cost consent. Team vault entries follow the same order after any admission grants. In a vault refund, the fee accounts follow the inner refund accounts.

New Rooms sales with transfer fees use `set_quote_launch_terms_with_cost_recovery` with zero `launch_fee_bps` and zero expiry. In the existing wire format, `max_cost_raw` equals the target minus one raw unit and `min_venue_quote_raw` is one raw unit. These values prevent a zero balance. Raydium also verifies that the pool can be initialized. The signed quote and measured expenses determine the actual charge.

Read the fee schedule independently of the ticket rules. Statuses 5 and 6 still require the original cost consent on deposit. Do not add transfer fee accounts to those sales.

### Sponsored transactions

A fee payer can fund the whole transaction in SOL. A sponsored payment can include USDC reimbursement in the same signed transaction. Check the fee payer, mint, source, destination, amount and expiry before signing. A fee quote can expire even if the sale has no deadline. If execution fails on chain, token transfers and account creation roll back, but the fee payer can still incur the network fee.

### Instruction guide

| Operation | Instructions |
| --- | --- |
| Create a sale and verify admission | `create_quote_presale`, `create_quote_presale_with_admission`, `verify_quote_presale_access` |
| Buy or refund a ticket | `deposit_quote_presale`, `deposit_quote_presale_with_admission`, `refund_quote_presale`, `refund_quote_presale_with_admission` |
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
| Manage permissions and limits | `set_quote_vault_admin`, `set_quote_vault_rule`, `set_quote_vault_trader`, `set_quote_vault_trader_sponsored`, `transfer_quote_vault_owner` |
| Move funds and withdraw tokens | `move_quote_vault_funds`, `withdraw_quote_vault_tokens` |
| Buy on Raydium | `open_quote_vault_trade`, `open_quote_vault_trade_with_reimbursement`, `open_quote_vault_trade_with_rent_reimbursement` |
| Sell on Raydium | `sell_quote_vault_trade`, `sell_quote_vault_trade_with_reimbursement` |
| Prepare or close an entry proof | `stage_quote_vault_entry_proof`, `close_quote_vault_entry_proof` |
| Enter a sale | `enter_quote_vault_presale`, `enter_quote_vault_presale_with_admission`, `enter_quote_vault_presale_with_proof` |
| Enter with rent reimbursement | `enter_quote_vault_presale_with_rent_reimbursement`, `enter_quote_vault_presale_with_admission_and_rent_reimbursement`, `enter_quote_vault_presale_with_proof_and_rent_reimbursement` |
| Refund a pending position | `decrease_quote_vault_presale` |
| Top up an eligible older position | `increase_quote_vault_presale`, `stage_quote_vault_presale_top_up_proof` |
| Settle a position | `settle_quote_vault_presale`, `settle_quote_vault_presale_with_rent_reimbursement` |

For a whole-ticket refund through `decrease_quote_vault_presale`, pass the full principal, the expected vault revision and a positive `min_net`. The vault must receive at least that minimum after the platform fee and reimbursement. Both top-ups and staging a top-up proof are disabled for whole-ticket positions.

Use `set_quote_vault_trader_sponsored` when a separate payer funds ledger growth. The vault owner still authorizes the change and the expected revision must match.

## Teams and authority

Use `create_team`, `add_team_member` and `remove_team_member` for the persistent roster. Keep the roster separate from a sale’s recorded reward beneficiaries. Changes to the roster do not rewrite earned rewards. The trading ledger and governance accounts protect existing balances when removing a member.

`initialize_global_config` sets the protocol configuration. Both `rotate_rooms_authority` and `migrate_team_authority` require the upgrade authority, the new authority and a matching prior authority. Team authority migration preserves membership, governance and balances.

## Events

CPI event instruction data is Anchor's event envelope: the eight bytes `e4 45 a5 2e 51 cb 9a 1d`, followed by the event's eight-byte discriminator and its Borsh fields. Decode these fields using the canonical IDL. Transaction instruction/inner-instruction metadata is sufficient for this payload; a log-only Anchor event subscription does not receive these Rooms events. An IDL update alone does not update an existing log subscription or add the required accounts to a previously built transaction.

Consumers must resolve account indexes against the transaction's full account list and authenticate each event: its target and immediate caller must both be Rooms, and its sole account must be the canonical event-authority PDA. Reconstruct immediate callers from instruction stack heights. A matching byte prefix or program address alone is insufficient; reject direct top-level event dispatch and foreign callers. Only accept events from committed Rooms invocations in successful transactions; failed or caught invocation traces do not establish committed state. Metadata-only consumption covers direct Rooms instructions and its own error-propagating self-CPI routes. Foreign ancestor programs can catch failed child CPIs; require complete successful ancestor-outcome proof for those paths and reject missing proof.

For CPI events, preserve execution order and identify distinct events by transaction signature plus their exact outer-instruction and inner-instruction positions. Do not deduplicate by payload: several instructions can emit identical values in one transaction. Historical log events retain their original identities; changing carrier must not re-credit an already processed transaction.

Read `QuotePresaleDeposited` and `QuotePresaleRefunded` in execution order. The `amount` field records the change, `position_amount` gives the resulting principal and `escrowed_amount` gives the sale balance. Count a wallet once while its principal is positive. A full refund removes the wallet from the count. An eligible partial refund on an older sale leaves it in the count.

For a vault adjustment, `QuoteVaultPresalePositionAdjusted` reports the resulting `principal_after`, the platform fee, reimbursement and net `credited_to_vault`. Reconcile it with the deposit or refund event from the same instruction to avoid counting the principal twice.

## Existing positions

For a finalized legacy Raydium room, `swap_legacy_raydium_usdc` supports buys and sells in a single transaction through wrapped SOL. Supply a positive `amount_in` in raw input units and sign a positive `min_out` in raw units of the final output mint. The program checks the actual increase in the destination balance. `QuoteSwapExecuted` records the room address in `presale` and the fee in wrapped SOL. The subsequent `LegacyCashSwapIntermediate` event records `gross_wsol` before that fee. Both events describe one trade.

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
