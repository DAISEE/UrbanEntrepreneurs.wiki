# Installation

Installation de Go

    $ mkdir Ethereum
    $ cd Ethereum
    $ wget https://storage.googleapis.com/golang/go1.6.2.linux-armv6l.tar.gz
    $ sudo tar -C /usr/local -xzf go1.6.2.linux-armv6l.tar.gz
    $ export PATH=$PATH:/usr/local/go/bin

    $ sudo apt-get install -y build-essential libgmp3-dev golang


Installation de geth. 

    $ git clone https://github.com/ethereum/go-ethereum
    $ cd go-ethereum
    $ make geth
    $ export PATH=$PATH:/home/debian/Ethereum/go-ethereum/build/bin


# Paramétrage de la blockchain privée. 

Création du fichier genesis.json  

    {
        "nonce": "0x0000000000000042",
        "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "difficulty": "0x4000",
        "alloc": {},
        "coinbase": "0x0000000000000000000000000000000000000000",
        "timestamp": "0x00",
        "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
        "extraData": "Custom Ethereum Genesis Block",
        "gasLimit": "0xffffffff"
    }


Initialisation du premier bloc

    $ geth init genesis.json


Création du compte qui va récupérer les ethers générés lors du minage

    $ geth account new


Lancement du noeud

    $ geth --networkid 69 --nodiscover console


Lancement du minage

     > miner.start(1)

# Transactions


# Smart-contracts


# Decentralised applications (DApps)