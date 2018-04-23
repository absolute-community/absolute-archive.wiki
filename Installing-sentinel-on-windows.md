# Absolute Sentinel

An all-powerful toolset for Absolute.

Sentinel is an autonomous agent for persisting, processing and automating Absolute V12.1 governance objects and tasks, and for expanded functions in the upcoming Absolute releases.

## Installation

### 1. Install Prerequisites
Download the sentinel: https://github.com/absolute-community/sentinel/releases/download/1.0/sentinel-win64.exe

### 2.Wallet configuration
In your wallet go to tools and then open wallet configuration file.

Add the following if missing :  
`rpcuser=someuser`  
`rpcpassword=somepass`  
`server=1`  
`rpcport=9918`  
`rpcallowip=127.0.0.1`  

**change someuser/somepass with whatever you want**

Save and close.

### 3.Sentinel Configuration
Place the executable in the same folder as your wallet.

Create a shortcut for it.

Go to the shortcut file Properties and add this on the end of Target line (it has to be separated by space):

**> “--config=C:\Users\yourwindowsusername-REPLACEIT\Appdata\Roaming\AbsoluteCore\absolute.conf”**

### 4.Run the sentinel.
Execute sentinel.
In addition, you can create a windows scheduled task to execute your shortcut every minutes.
