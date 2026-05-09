# Hints

1. The bank PDA is global.
2. The player Level 1 PDA is per-wallet.
3. The real exploit is not in the SPL transfer itself.
4. The mistake is that the program trusts the token account wrapper but not the mint inside it.
5. Ask:
   - does the contract ever compare `vault.mint` against the bank’s expected mint?

