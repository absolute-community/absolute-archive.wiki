## Here we are! Collateral increase to 2500 ABS

# /!\ If you are running a local wallet, backup it up first /!\

### Pre-configurationn to V0.12.2.3a.
1000 ABS masternode will be disabled on 25 July. After this date no rewards will be issued to these nodes. 
You can not upgrade your masternode with the same Masternode Private key. 

You must edit your MN lines within the masternode.conf file. The masternode private keys and transaction hashes from the new 2500 ABS transaction must be added for each masternode.

Before creating you MN, be sure to have the latest version of all the binaries.

### Update Sentinel to v1.2
You don't need to stop/start or anything with sentinel.
Go to your sentinel folder  
Execute command: `git pull`. This command should get changed files only. 

That's it, sentinel update is done.  

## Update your wallet
### Cold wallet masternode (VPS) 
From your shell (or putty).  
Go to your home folder or install folder  
`cd $HOME` hit ENTER  

Download the last release   
`wget https://github.com/absolute-community/absolute/releases/download/12.2.3/absolute_12.2.3_linux.tar.gz -O absolute_12.2.3_linux.tar.gz`  

Decompress  
`tar -zxvf absolute_12.2.3_linux.tar.gz`

Copy absolute-cli and absoluted to your Absolute folder  
`sudo cp absolute_12.2.3_linux/absolute-cli Absolute/absolute-cli`  
`sudo cp absolute_12.2.3_linux/absoluted Absolute/absoluted`  

Remove old reference  
`rm -rf /usr/local/bin/absolute-cli`  
`rm -rf /usr/local/bin/absoluted`  


Create symblink as it will be easier for next update  
`ln -s $PWD/Absolute/absolute-cli /usr/local/bin/absolute-cli`  
`ln -s $PWD/Absolute/absoluted /usr/local/bin/absoluted` 

Restart your MN  
`absolute-cli stop`  
`absoluted -daemon`


## Linux hot wallet 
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


Block information can be found on explorer here:
https://explorer.absolutecoin.net/ or https://mninfo.absolutecoin.net