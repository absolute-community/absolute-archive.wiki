# Troubleshooting Guide to Transaction Issues on Older Wallet Versions

If you have sent ABS over the network during the upgrade process and the recipient has not received the funds. You can follow this guide to cover your funds as long as there is no transaction hash record in the explorer: https://explorer.absolutecoin.net/. 

The transaction process is now no longer available to send coins on older version wallets. This is expected behaviour to protect the network. 

If you have sent funds using V12.2.1 or V12.2.2a and have issues with the transaction, please follow the following steps:

## Windows, Mac or Linux Wallets with GUI

1. Update your wallet to V12.2.3a. A guide to doing this is available here: https://github.com/absolute-community/absolute/wiki/Masternode-Update-Guide-For-V0.12.2.3a

2. Start the wallet

3. Add the node list to the absolute.conf from Tools > Open wallet Configuration File
Add in the node list to the bottom of the file, list can be found here: https://github.com/absolute-community/absolute/wiki/Node-List-for-V0.12.2.3a

4. Restart your wallet

5. Once updated, check that you are on the latest block using Tools > Information. You can check the latest block number on explorer here: https://explorer.absolutecoin.net/
6. Once complete, if your funds are not available. Go to Tools > Wallet repair > Recover Transactions 1
7. Allow the wallet to recheck the chain, you should then receive the funds. 

## For Linux / VPS - Terminal only 

1. Update your wallet to V12.2.3a. A guide to doing this is available here: https://github.com/absolute-community/absolute/wiki/Masternode-Update-Guide-For-V0.12.2.3a

2. Stop the Wallet: absolute-cli stop

3. Add the node from: https://github.com/absolute-community/absolute/wiki/Node-List-for-V0.12.2.3a to the absolute.conf file. This can be done using these commands: 

cd .aboslutecore
nano absolute.conf

Add the lines to the bottom of the file

Save and exit: Crtl + O, Crtl + X 

3. Start the wallet using these commands
cd Absolute
absoluted –daemon –reindex

4. Check that you are on the latest block: absolute-cli getinfo 
You can check explorer for the latest block number: https://explorer.absolutecoin.net/

5. Check your wallet address: absolute-cli getbalance, if the amount is still incorrect proceed to 6. 

6.  Stop the wallet: absolute-cli stop
7. restart the wallet with: absoluted –daemon –zapwallettxes=1

8. Check your balance again with: absolute-cli getbalance, your funds will be available to be resent on the correct version. 

If you are still having issues after these steps, please report the issues in the support channel on our Discord server: https://discord.gg/FhtgzY8
