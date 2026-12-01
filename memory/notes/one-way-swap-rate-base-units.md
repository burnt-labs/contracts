---
title: One-way swap rates are output base units per input base unit
type: module
scope: contracts/one_way_swap/**
confidence: 1.0
sources: [148]
updated: 2026-12-01
---
`rate` is output base units per input base unit, not automatically whole tokens per whole token.
`src/contract.rs::out_amount` computes `checked_mul_floor(rate)` directly on the input `Uint128`; Swap and Simulate share this helper.
`scripts/update_rate.py::rate_from_price` converts a price per whole output token using `10^(OUT_DECIMALS - IN_DECIMALS) / price`, floored to 18 decimal places.
The reciprocal-price shortcut in the deployment record is valid because both configured assets have six decimals; it is not a general contract invariant.
When reviewing new pairs or rate tooling, check the decimal scaling at the caller: the contract does not query bank metadata or normalize denominations.
