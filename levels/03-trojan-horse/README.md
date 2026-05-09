# Level 3 — Trojan Horse

The guild delegates work to an unchecked external program.

That external program receives privileges it should never have.

## Vulnerability

Unchecked arbitrary CPI.

The contract allows the player to choose the external program and forwards the
guild signer path into it.

## Objective

Drain the bounty vault into your own reward account by delegating into an
attacker-controlled program.

## Commands

```bash
npx tsx levels/03-trojan-horse/exploit.template.ts setup
npx tsx levels/03-trojan-horse/exploit.template.ts exploit
npx tsx levels/03-trojan-horse/exploit.template.ts verify
npx tsx levels/03-trojan-horse/exploit.template.ts status
```

## Required extra input

Level 3 needs an attacker program id.

You can use:

- the sample `mercenary` program deployed on devnet
- or your own malicious program

## Win condition

The level is complete when:

- your reward account receives the bounty amount
- `completed_levels[3] == true`
- the Level 3 PDA is closed

