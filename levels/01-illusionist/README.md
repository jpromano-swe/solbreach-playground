# Level 1 — The Illusionist

The vault claims to accept only a specific stable token.

It validates that the accounts are valid SPL token accounts, but it does **not**
validate that the `vault` account belongs to the expected mint.

## Vulnerability

Missing mint constraint.

The program should constrain the vault token account to the bank’s configured
mint. It does not.

## Objective

Credit the internal ledger with:

```text
1000000
```

without depositing the legitimate asset.

## Commands

```bash
npx tsx levels/01-illusionist/exploit.template.ts setup
npx tsx levels/01-illusionist/exploit.template.ts exploit
npx tsx levels/01-illusionist/exploit.template.ts verify
npx tsx levels/01-illusionist/exploit.template.ts status
```

## Expected flow

1. Create or reuse the bank PDA
2. Open your Level 1 PDA
3. Create a fake mint
4. Create a fake vault token account
5. Create a fake user token account
6. Mint yourself fake tokens
7. Call the vulnerable deposit instruction
8. Verify once the ledger reaches the target

## Win condition

The level is complete when:

- `deposited_amount >= 1000000`
- `completed_levels[1] == true`
- the Level 1 PDA is closed

