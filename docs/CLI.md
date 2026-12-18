# Stellar CLI cheat sheet

Common `stellar contract invoke` commands for the `donation-vault` and
`ngo-registry` on Stellar testnet. These examples submit transactions; the CLI
simulates them first, then sends them unless you pass `--send=no`.

## Set up your shell

Install the [Stellar CLI](https://developers.stellar.org/docs/tools/cli) and
create or import funded testnet identities. Replace the contract IDs with
those for your deployment (the deploy script records them in
[`deployments.json`](../deployments.json)).

```sh
export NETWORK=testnet
export ADMIN=admin-testnet
export DONOR=donor-testnet
export NGO=ngo-testnet
export TREASURY=treasury-testnet
export VAULT_ID="REPLACE_WITH_DONATION_VAULT_CONTRACT_ID"
export REGISTRY_ID="REPLACE_WITH_NGO_REGISTRY_CONTRACT_ID"
export TOKEN_ID="REPLACE_WITH_TOKEN_CONTRACT_ID"

export ADMIN_ADDRESS="$(stellar keys address "$ADMIN")"
export DONOR_ADDRESS="$(stellar keys address "$DONOR")"
export NGO_ADDRESS="$(stellar keys address "$NGO")"
export TREASURY_ADDRESS="$(stellar keys address "$TREASURY")"
```

`--source` names a local Stellar CLI identity that can sign the required
authorization. Address arguments such as `--admin`, `--donor`, and `--ngo`
should be explicit `G...` addresses. Contract arguments such as `--registry`
and `--token` use `C...` contract IDs. Replace the `REPLACE_WITH_...` values
above with the contract IDs from your testnet deployment before running the
commands.

## Initialize

Normally the deploy script initializes both contracts atomically during
deployment with `__constructor`. Use `init` only for a contract deployed
without a constructor and not yet initialized. The address passed as `--admin`
must match the signing identity:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- init --admin "$ADMIN_ADDRESS"

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- init --admin "$ADMIN_ADDRESS"
```

## Approve a registered NGO

The NGO must already be registered. The admin or an authorized registry
approver signs the request; set `--source` to that approver's identity and
`--approver` to its address:

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- approve_ngo --approver "$ADMIN_ADDRESS" --ngo_owner "$NGO_ADDRESS"
```

## Pause or resume NGO registrations

Only the registry admin signs these calls. Pausing blocks new `register` calls
while all other registry operations continue to work. Registrations must be
paused before `resume_registrations` is called; resuming reopens new
applications.

```sh
stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- pause_registrations

stellar contract invoke --id "$REGISTRY_ID" --source "$ADMIN" --network "$NETWORK" \
  -- resume_registrations
```

## Create a stream

The donor identity signs and funds the stream. `deposit` is in the token's
smallest units; `rate` is smallest units per second. Use a testnet token
contract ID for `TOKEN_ID`.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" \
  -- create_stream --donor "$DONOR_ADDRESS" --ngo "$NGO_ADDRESS" \
     --token "$TOKEN_ID" --deposit 100000000 --rate 1000
```

The call returns the new stream ID. Use that ID to withdraw from the stream.

## Read stream state

`get_stream` returns the full stream record, `pending_accrual` returns the gross
amount accrued so far, and `depletion_time` returns the ledger timestamp when
the balance reaches zero, or no timestamp if the stream will never deplete.
Replace `0` with the stream ID returned by `create_stream`.

These are read-only views: none requires authorization, so no account must
sign. The `--source` identity only provides the transaction source for
simulation, and `--send=no` prevents the CLI from submitting a transaction.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- get_stream --stream_id 0

stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- pending_accrual --stream_id 0

stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- depletion_time --stream_id 0
```

## Withdraw accrued funds

The NGO identity associated with the stream must sign:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$NGO" --network "$NETWORK" \
  -- withdraw --stream_id 0
```

## Pause or resume the vault

Only the vault admin can pause or unpause it:

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- pause

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- unpause
```

## Change vault configuration

Configuration changes require the vault admin. Set a treasury before setting a
non-zero fee; fees are in basis points (100 bps = 1% and the maximum is
1,000 bps).

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_treasury --treasury "$TREASURY_ADDRESS"

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_fee_bps --fee_bps 100

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_min_deposit --min_deposit 1000000
```

`set_min_deposit` is in the token's smallest units. To check a function's
argument names for your installed CLI version, append `--help` after its name,
for example `-- set_fee_bps --help`. For simulation without submitting, add
`--send=no` before `--`.

## Set per-token fees

Only the vault admin signs `set_token_fee_bps` and `clear_token_fee_bps`. The
override is in basis points, capped at 1,000, and a non-zero value requires a
configured treasury. Clearing it makes `$TOKEN_ID` fall back to the global
fee. `token_fee_bps` is a read-only view of the effective fee and requires no
signature; `--send=no` simulates it without submitting a transaction.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_token_fee_bps --token "$TOKEN_ID" --fee_bps 100

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- clear_token_fee_bps --token "$TOKEN_ID"

stellar contract invoke --id "$VAULT_ID" --source "$DONOR" --network "$NETWORK" --send=no \
  -- token_fee_bps --token "$TOKEN_ID"
```

## Set stream limits

Only the vault admin can set these limits. They are off until configured:
`set_max_rate` caps the per-second rate used by `create_stream` and
`modify_rate`, `set_min_duration` sets the shortest allowed time to depletion
in seconds (`0` disables the check), and `set_max_deposit_per_stream` caps a
stream's initial deposit and post-top-up balance. Rate and deposit caps must be
positive.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_max_rate --max_rate 1000

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_min_duration --min_duration 60

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_max_deposit_per_stream --max_deposit 100000000
```

## Link or unlink the NGO registry

Only the vault admin can set or clear the registry. `set_registry` checks that
the address responds like an `ngo-registry` contract and keeps the previous
registry if the check fails. Clearing the registry disables NGO verification
for subsequent streams.

```sh
stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- set_registry --registry "$REGISTRY_ID"

stellar contract invoke --id "$VAULT_ID" --source "$ADMIN" --network "$NETWORK" \
  -- clear_registry
```
