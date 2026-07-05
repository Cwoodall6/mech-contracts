# mech-contracts

Shared dependency root for the mechatronics split.

This repo contains manifest schemas, artifact path compatibility helpers,
project discovery, runner subprocess protocol helpers, board coordinate helpers,
outline helpers, and STL loading utilities used by the domain agents.

It is currently transitional: the `mech_contracts.*` package exposes stable
future imports while `shared.*` and `orchestrator.*` remain available for
compatibility with the existing monorepo code.

