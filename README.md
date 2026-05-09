# SolBreach Playground

This repository is the **player workspace** for SolBreach.

It is meant to live outside the main product repo and give players a clean place
to read level instructions, edit exploit scripts, and run transactions against
the live challenge programs.

## What this repo is for

Use this repo when you want to:

- solve SolBreach levels from your terminal
- write or modify exploit scripts locally
- interact with the deployed `vault` program directly
- keep your player workflow separate from the authoring repo

## What this repo is not

This repo is **not** the challenge source.

Players should not need to edit the vulnerable contracts to solve the game.

The real challenge source lives in the main SolBreach repo, inside:

- `anchor/programs/vault/src/instructions/`
- `anchor/programs/vault/src/state.rs`

## Current devnet program ids

- `vault`: `aVf7hEpHmn7L5ZPBhtu13apZREM7VdwFKzSJ9yNovf2`
- `mercenary`: `EYUQDYesXVQon3tfQavDu5gErk4oGnNmVXnQHDnCHzzv`

## Install

```bash
npm install
```

## Wallet setup

Create a player keypair:

```bash
mkdir -p .keys
solana-keygen new -o .keys/player.json
```

Point Solana CLI at devnet:

```bash
solana config set --keypair .keys/player.json --url devnet
```

Fund the wallet:

```bash
solana airdrop 2
```

Check the active wallet:

```bash
solana address
solana balance
```

## Recommended flow

1. Clear Level 0
2. Solve Level 1
3. Solve Level 2
4. Solve Level 3

## Levels

### `levels/00-hello-solbreach`

Warmup. Creates your player registry and clears the first checkpoint.

### `levels/01-illusionist`

Missing mint constraint. Credit the internal ledger with fake tokens.

### `levels/02-identity-thief`

Static PDA profile hijack. Replace the global commander with your wallet.

### `levels/03-trojan-horse`

Arbitrary CPI. Delegate into an attacker-controlled program and drain the guild bounty.

## How to use the level scripts

Each level directory contains:

- `README.md`
- `exploit.template.ts`
- `hints.md`

The templates are starter scripts. They intentionally show the shape of the
exploit without hiding the important moving pieces.

Run them with `tsx`:

```bash
npx tsx levels/00-hello-solbreach/exploit.template.ts status
npx tsx levels/01-illusionist/exploit.template.ts exploit
npx tsx levels/02-identity-thief/exploit.template.ts verify
npx tsx levels/03-trojan-horse/exploit.template.ts exploit
```

## Environment

The templates use these defaults:

- RPC: `https://api.devnet.solana.com`
- keypair: `~/.config/solana/id.json`
- vault program id: `aVf7hEpHmn7L5ZPBhtu13apZREM7VdwFKzSJ9yNovf2`

You can override them with environment variables:

```bash
RPC_URL=https://api.devnet.solana.com
KEYPAIR_PATH=~/.config/solana/id.json
VAULT_PROGRAM_ID=aVf7hEpHmn7L5ZPBhtu13apZREM7VdwFKzSJ9yNovf2
MERCENARY_PROGRAM_ID=EYUQDYesXVQon3tfQavDu5gErk4oGnNmVXnQHDnCHzzv
```

## Notes

- Level 0 is not a real exploit. It is the progression bootstrap.
- Levels 1 and 2 are client-transaction exploits.
- Level 3 requires an attacker program as well as a client transaction.
- The browser UI is useful as a board and verifier surface, but this repo is
  the real player workspace.

