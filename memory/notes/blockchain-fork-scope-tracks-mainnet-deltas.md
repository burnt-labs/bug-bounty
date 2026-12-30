---
title: Blockchain fork scope tracks mainnet deltas
type: convention
scope: "{README.md,programs/blockchain.md}"
confidence: 1.0
sources: [9]
updated: 2026-12-30
---
Blockchain fork eligibility is limited to the delta from the upstream base for the currently deployed mainnet fork.
`programs/blockchain.md:26-45` defines the base as the upstream release tag without `-xion.N`, or an exact mapped commit when no corresponding tag exists.
The upstream-base mapping must be updated in the same change that replaces a mainnet fork tag.
The checked-in mapping is `burnt-labs/wasmd@v0.70.6-xion.1` → `CosmWasm/wasmd@v0.70.6`; README's program summary names that fork consistently.
When reviewing scope updates, check the asset table, fork explanation, base mapping, and README summary together rather than treating a historical fork as permanently eligible.
