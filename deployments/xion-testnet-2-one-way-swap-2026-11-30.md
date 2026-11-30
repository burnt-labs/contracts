# XION Testnet one_way_swap Deployment

USDC.noble -> VERONA (`uxion`) at an admin-set rate, from
[contracts#146](https://github.com/burnt-labs/contracts/pull/146).

## Deployment

- Network: `xion-testnet-2`
- RPC: `https://rpc.xion-testnet-2.burnt.com:443`
- Contract: `one_way_swap`
- Code ID: `2332`
- Upload transaction: `31431D13C7791932AC27C61811370D7DD6F73686EA446F62C37F801CB1AA5391`
  (height `20934607`, `2026-11-30T21:11:55Z`)
- Deployer / contract admin: `xion10fzugxhgzzpgchwlll7ygh2ks8p7e8whalp3sc`
- Instantiate permission: `Everybody`

## Artifact

- Source commit: `fa0a8256db1ea6e6137d157c9116c21d2380e336`
- Artifact: `artifacts/one_way_swap.wasm`
- Artifact size: `281929` bytes
- SHA-256: `e6e3e10f2149686763a3b2643a4def44dc1731bb8746922943f057bb6e201df4`
- Optimizer: `cosmwasm/optimizer:0.17.0` (`linux/amd64`)

The checksum reported by `xiond query wasm code-info 2332` matches the local
artifact.

## Instance

- Contract: `xion1d92yn4wrqkfpsympux9pycyrjecdeevkur68d8gpl424uarfdvqsl2euuh`
- Label: `one-way-swap-usdc-verona`
- Instantiate transaction: `0577AB7356B74A5F9C00285A0E6BF025853E91ED4539C3F9FEDB6ED3BCBCB9FD`
  (height `20934616`)
- Chain-level contract admin: `xion10fzugxhgzzpgchwlll7ygh2ks8p7e8whalp3sc`
- `in_denom`: `ibc/6490A7EAB61059BFC1CDDEB05917DD70BDF3A611654162A1A47DB930D40D8AF4`
  (Noble testnet USDC: `transfer/channel-3/uusdc`, channel-3 is `grand-1`)
- `out_denom`: `uxion` (6 decimals; both denoms use 6)
- `rate`: `11.257458065968704266` (VERONA per USDC at $0.08883 per VERONA,
  CoinGecko `ids=verona`). Set once at instantiation; no rate bot is running.
- Funding: 100 XION by bank send (`122ED548BF3E2199FD41C99CFF948E2B1DAC6B1E6E495655AF2F09F0A31F6C8D`)

`ibc/2DD421...` (Noble USDC routed through Osmosis) is a different denom on
this chain and cannot be swapped.

## Verification

- `Config` query returned the values above, `pending_admin: null`.
- `Simulate { amount: "1000000" }` returned `11257458`.
- Failing swap: 1 USDC with `min_out` `99000000` reverted with
  `output 11257458 is below min_out 99000000`
  (`BBC9311DEC4283D3D57BFDCEEEB6CB12D51EF77B2203C67CB62820141198A9CD`,
  code 5); the sender's USDC balance was unchanged.
- Swap: 1 USDC with `min_out` `11000000` succeeded
  (`09F6CD83AE0EB4BF48CAB16F593F13593E37409E8A7008DD6E99422A8BFC9D21`).
  The contract's `uxion` balance fell from `100000000` to `88742542`
  (exactly `11257458`) and it now holds `1000000` of the USDC denom.
