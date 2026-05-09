# Level 0 — Hello SolBreach

Level 0 is the warmup.

It proves that your wallet can interact with the `vault` program, derive the
correct PDAs, and complete the basic initialize/verify/close loop.

## Challenge goal

Mark:

```text
completed_levels[0] = true
```

for your wallet.

## What you are testing

- `UserStats` creation
- `Level0State` creation
- verify-and-close flow
- PDA lifecycle correctness

## Commands

```bash
npx tsx levels/00-hello-solbreach/exploit.template.ts setup
npx tsx levels/00-hello-solbreach/exploit.template.ts verify
npx tsx levels/00-hello-solbreach/exploit.template.ts status
```

## Win condition

The level is complete when:

- `completed_levels[0]` becomes `true`
- the temporary Level 0 PDA is closed

## Why this level exists

This is not an adversarial exploit level.

It is the progression gate that ensures your wallet is registered and that the
rest of the levels can bind state to your player account.

