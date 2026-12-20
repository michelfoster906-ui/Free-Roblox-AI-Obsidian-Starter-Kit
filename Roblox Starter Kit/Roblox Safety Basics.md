# Roblox safety basics

Common public-knowledge mistakes. Check your game against each one. Official documentation on create.roblox.com has the details.

## Saving player data
- Wrap DataStore calls in `pcall` and handle failure; never assume a save worked.
- Don't let a failed load overwrite good data with an empty profile.
- Save when the player leaves and on server shutdown.
- Test: change data, leave, rejoin, check it is still there.

## Purchases (Robux)
- Handle `MarketplaceService.ProcessReceipt` on the server.
- Only return "granted" after the reward is saved.
- Never grant a purchase because a client said so.

## Remotes (client to server messages)
- The server decides everything that matters (money, items, damage).
- Check every argument a client sends: type, range, and whether that player is allowed.
- Rate-limit anything that can be spammed.

## Randomness and odds
- Check Roblox's current policy on paid random items and odds disclosure before you launch.

## Before you publish
- Play it start to finish yourself.
- Test on phone size and on a low-end device if you can.
- Read the console for errors.
- Back up the place first.

Add your own lessons to a `Gotchas` note as you hit them: what broke, why, and how you fixed it.
