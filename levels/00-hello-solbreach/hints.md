# Hints

1. This level is not about breaking anything.
2. Derive the `UserStats` PDA from:
   - `["stats", user_pubkey]`
3. Derive the `Level0State` PDA from:
   - `["level_0", user_pubkey]`
4. The progression is:
   - init user stats
   - init level 0
   - verify and close

