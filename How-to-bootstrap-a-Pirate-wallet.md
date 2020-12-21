1. Make sure that no Pirate wallet or Pirate daemon is active.
2. Locate your _Data Directory_. Depending on your OS, the location is as follows:  

     **Linux:**    ~/.komodo/PIRATE  
     **macOS:**      ~/Library/Application Support/Komodo/PIRATE  
     **Windows:**  %APPDATA%/Komodo/PIRATE  

3. Safely backup the “wallet.dat” file from the _Data Directory_. It contains all of your private keys. Losing it is the same as losing all your coins!

4. Delete the following directories and files from your _Data Directory_ (if they exist):

     **blocks/**  
     **chainstate/**  
     **notarisations/**  
     **komodostate**  
     **komodostate.ind**  
     **peers.dat**  

5. Download the bootstrap file. You can find it here: [ARRR-bootstrap.tar.gz](https://eu.bootstrap.dexstats.info/ARRR-bootstrap.tar.gz)

6. Extract the bootstrap file and transfer the extracted contents to the _Data Directory_

7. Start the wallet as usual. The wallet might need to download a small number of blocks before you can send a transaction.
