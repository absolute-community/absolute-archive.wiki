## Here we are ! First release after community Takeover

# /!\ If you are running a local wallet, backup it first /!\

You don't need to stop/start or anything with sentinel.

## Cold / Linux Masternode update
### Cold wallet masternode (VPS) 
From your shell (or putty).  
Go to your home folder   
`cd $HOME` hit ENTER  

Download the last release   
`wget https://github.com/absolute-community/absolute/releases/download/12.2.2/absolute_12.2.2_linux.tar.gz -O absolute_12.2.2_linux.tar.gz`  

Decompress  
`tar -zxvf absolute_12.2.2_linux.tar.gz`

Copy absolute-cli and absoluted to your Absolute folder  
`sudo cp absolute_12.2.1_linux/absolute-cli Absolute/absolute-cli`  
`sudo cp absolute_12.2.1_linux/absoluted Absolute/absoluted`  

Remove old reference  
`rm -r /usr/local/bin/absolute-cli`  
`rm -r /usr/local/bin/absoluted`  
This part can throw error if file doesn't exist.  

Create symblink as it will be easier for next update  
`ln -s $PWD/Absolute/absolute-cli /usr/local/bin/absolute-cli`  
`ln -s $PWD/Absolute/absoluted /usr/local/bin/absoluted` 

Restart your MN 
`absolute-cli stop`  
`absoluted -daemon`

### Linux hot wallet 
If you are using absolute-qt, just replace the files with the new one, restart your wallet / daemon.
 
## Windows update 

Just replace the files with the new ones, then restart wallet / daemon.

## Osx Update
Not yet available. Old wallet continue to work till we get a OSX wallet.