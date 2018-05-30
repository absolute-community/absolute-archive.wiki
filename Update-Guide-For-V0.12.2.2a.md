## Here we are ! First release after community Takeover

# /!\ If you are running a local wallet, backup it first /!\

You don't need to stop/start or anything with sentinel.

## Cold / Linux Masternode update
### Cold wallet masternode (VPS) 
From your shell (or putty).  
Go to your home folder or install folder  
`cd $HOME` hit ENTER  

Download the last release   
`wget https://github.com/absolute-community/absolute/releases/download/12.2.2/absolute_12.2.2_linux.tar.gz -O absolute_12.2.2_linux.tar.gz`  

Decompress  
`tar -zxvf absolute_12.2.2_linux.tar.gz`

Copy absolute-cli and absoluted to your Absolute folder  
`sudo cp absolute_12.2.2_linux/absolute-cli Absolute/absolute-cli`  
`sudo cp absolute_12.2.2_linux/absoluted Absolute/absoluted`  

Remove old reference  
`rm -rf /usr/local/bin/absolute-cli`  
`rm -rf /usr/local/bin/absoluted`  


Create symblink as it will be easier for next update  
`ln -s $PWD/Absolute/absolute-cli /usr/local/bin/absolute-cli`  
`ln -s $PWD/Absolute/absoluted /usr/local/bin/absoluted` 

Restart your MN  
`absolute-cli stop`  
`absoluted -daemon`

You do not need to reinstall or reconfigure Sentinel with it was working fine before the upgrade.

### Linux hot wallet 
If you are using absolute-qt, just replace the files with the new one, restart your wallet / daemon.

Restart cold nodes
'start alias'
 
## Windows update 

Just replace the files with the new ones, then restart wallet / daemon.

If your wallet logo does not update straight away:
From the start menu type:
`run`

Then run command:
`ie4uinit.exe -show` 


## Osx Update
Not yet available. Old wallet continue to work till we get a OSX wallet.

## Troubleshooting
Due to the install process being unstandardized before this point some old installs will be missing dependencies. You many receive an error such as: `error while loading shared libraries: libboost_system.so.1.58.0`   

Try to install dependencies:     
`sudo apt-get install libboost-all-dev`     
`sudo apt-get install software-properties-common`     
`sudo add-apt-repository ppa:bitcoin/bitcoin`     
`sudo apt-get update`     
`sudo apt-get install libdb4.8-dev libdb4.8++-dev`    
`sudo apt-get install libevent-dev`    

Try to restart the wallet, if it fails again then continue below:

Remove absolute files:     
`rm -r Absolute`    
`rm -r tempABS`    
`rm install.sh`    

Backup or rename absolute.conf in `.absolutecore`     

Then recompile using this guide: https://github.com/absolute-community/absolute/wiki/Cold-Node-Masternode-(linux-VPS)

Restore absolute.conf in `.absolutecore` folder

Then restart the node:
`cd Absolute`   
`absoluted -daemon`   

Check the the node has synced correctly:
`absolute-cli getinfo`

Block information can be found on explorer here:
https://explorer.absolutecoin.net/
