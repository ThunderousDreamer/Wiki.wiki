# Resyncing your wallet

If the block your wallet is on does not match the block the blockchain explorer is on, your wallet is most likely on the wrong chain. To remediate this issue you will need to re-sync your wallet. Follow the steps below to do so:


#### `datadir` location
  - Windows: `%appdata%\B3-CoinV2\`
  - Mac: `~/Library/Application Support/B3-CoinV2`
  - Linux: `~/.B3-CoinV2/`


1. Create a backup of your wallet. Make a copy of $datadir\wallet.dat and store it in a safe location
2. Close your wallet
3. Navigate to $datadir
4. Delete the following directories: **textleveldb**, **databases**
5. Delete the following file: **blk001.dat**
6. Run your wallet application
7. Wait for the wallet to completely sync
