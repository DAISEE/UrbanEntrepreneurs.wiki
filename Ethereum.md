Cette page décrit l'installation du client Geth ainsi que la mise en place d'une bloc chaine privée avec Proof-Of-Work et d'une application décentralisée.


# Installation du client geth

Installation de **Go**

    $ mkdir Ethereum
    $ cd Ethereum
    $ wget https://storage.googleapis.com/golang/go1.6.2.linux-armv6l.tar.gz
    $ sudo tar -C /usr/local -xzf go1.6.2.linux-armv6l.tar.gz
    $ export PATH=$PATH:/usr/local/go/bin

    $ sudo apt-get install -y build-essential libgmp3-dev golang


Installation de **geth** 

    $ git clone https://github.com/ethereum/go-ethereum
    $ cd go-ethereum
    $ make geth
    $ export PATH=$PATH:/home/debian/Ethereum/go-ethereum/build/bin


# Paramétrage de la blockchain privée

Création du fichier **genesis.json**  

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

Dans ce cas, il s'agit du premier noeud de la blockchain privée.

Pour récupérer les informations du noeud, nécessaire pour connecter un second noeud, il fautexécuter la commande suivante : 

    > admin.nodeInfo.enode
    "enode://265f30d9925bc0c704f6dbd776a86437093e941788d710a068cba63b7bff991ad4361fb93fb5fef4dfac79b5a7852395f3ad572977feab9b1f7026eba0f7970d@[::]:30303?discport=0"


## Ajout d'un second noeud 
En plus des étapes précédentes, il faut également ajouter le fichier **static-nodes.json**

    $ nano static-nodes.json
    $ cp static-nodes.json ~/.ethereum/

Contenu du fichier (avec l'IP du premier noeud)

    [
    "enode://265f30d9925bc0c704f6dbd776a86437093e941788d710a068cba63b7bff991ad4361fb93fb5fef4dfac79b5a7852395f3ad572977feab9b1f7026eba0f7970d@192.168.0.47:30303?discport=0"
    ]


# Transactions


# Smart-contracts


# Decentralised applications (DApps)