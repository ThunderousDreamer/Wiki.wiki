# Running 'repairwallet'

If your wallet has been resynced, but your balance does still not show up, you can run the 'repairwallet' command.

#### `datadir` location
  - Windows: `%appdata%\B3-CoinV2\`
  - Mac: `~/Library/Application Support/B3-CoinV2`
  - Linux: `~/.B3-CoinV2/`

1. Create a backup of your wallet. Make a copy of $datadir\wallet.dat and store it in a safe location
2. Unlock your wallet.
3. Nagivate to Help -> Debug -> Console
4. Type the command 'repairwallet' and hit the enter button