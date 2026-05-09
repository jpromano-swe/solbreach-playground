# Level 2 — Identity Thief

The profile PDA is global because its seed set is static.

That means anyone can write to the same profile account.

## Vulnerability

The program derives the profile PDA from:

```text
[b"profile"]
```

instead of:

```text
[b"profile", user.key().as_ref()]
```

## Objective

Overwrite the global commander with your own wallet.

## Commands

```bash
npx tsx levels/02-identity-thief/exploit.template.ts setup
npx tsx levels/02-identity-thief/exploit.template.ts exploit
npx tsx levels/02-identity-thief/exploit.template.ts verify
npx tsx levels/02-identity-thief/exploit.template.ts status
```

## Win condition

The level is complete when:

- `profile.commander == your_wallet`
- `completed_levels[2] == true`
- the Level 2 PDA is closed

