---
layout: default
title: "Exercice certificats X.509 et HTTPS - Corrigé"
parent: Exercice certificats X.509 et HTTPS
nav_order: 1
has_toc: false
published: true
---

# Exercice : La gencive zen, la fin!

## Corrigé

## Partie 1 : Cryptographie et certificats X.509

### 1. Génération d'une paire de clés
1. Générez une nouvelle clé privée appelée `gencivezen.key` utilisant l'un des algorithmes suivants : RSA ou EC
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl genpkey -algorithm rsa -out gencivezen.key -pkeyopt rsa_keygen_bits:4096
        ```
1. Générez la clé publique appelée `gencivezen.pub` à partir de la clé privée `gencivezen.key`
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl rsa -pubout -in gencivezen.key -out gencivezen.pub
        ```
    - Pourquoi est-il toujours possible de récupérer la clé publique à partir de la clé privée, mais pas l'inverse ? ***Parce que le fichier de clé privée contient aussi toute l'information de la clé publique. C'est normal, car la clé publique n'a pas à être gardée secrète. Par contre, il est impossible de dériver la clé privée à partir de la clé publique, car cela compromettrait complètement la sécurité du modèle asymétrique, la clé privée devant absolument être connue uniquement par son propriétaire.***

### 2. Création d'une signature numérique
1. Téléchargez le fichier [index.html](../assets/files/seance3/index.html)
1. À l'aide de la clé privée `gencivezen.key`, effectuez une signature numérique sur le fichier `index.html`
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl dgst -sha256 -sign gencivezen.key -out gencivezen.sha index.html
        ```
    - Dans une situation réelle, à quoi aurait pu servir cette étape ? ***La signature du fichier `index.html` permettrait ensuite d'envoyer le fichier ainsi que sa signature à un destinataire, qui pourrait ensuite utiliser la signature pour authentifier l'expéditeur.***
1. À l'aide de la clé publique `gencivezen.pub`, validez la signature numérique du fichier `index.html`
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl dgst -sha256 -verify gencivezen.pub -signature gencivezen.sha index.html 
        ```
    - Si la signature est valide, qu'est-ce que cela vous garantit ? ***Cela garantit deux choses: l'identité de l'émetteur ainsi que l'intégrité des données (c'est-à-dire que les données n'ont pas été modifiées depuis leur envoi)***

### 3. Génération d’un certificat auto-signé
1. En utilisant la clé privée `gencivezen.key`, générez une requête de signature de certificat (*CSR*) appelée `gencivezen.csr`
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl req -new -key gencivezen.key -out gencivezen.csr -addext "subjectAltName = DNS:www.gencivezen.test"
        ```
1. Inspectez votre requête de signature de certificat
    - Le fichier est-il lisible en texte clair ? ***Il est en texte clair, mais encodé en Base64, donc très difficile à interpréter pour un humain.***
    - Existe-t-il une commande OpenSSL permettant de l'afficher de façon plus lisible ? Laquelle ?
        ```bash
        openssl req -in gencivezen.csr -text -noout
        ```
1. Signez la demande de certificat avec la même clé privée `gencivezen.key` et appelez le certificat résultant `gencivezen.crt`
    - Quelle commande OpenSSL avez-vous utilisée ?
        ```bash
        openssl x509 -req -in gencivezen.csr -signkey gencivezen.key -out gencivezen.crt -days 365 -copy_extensions copyall
        ```

### 4. Signature avec une autorité de certification
1. Récupérez les fichiers suivants :
    - [Certificat de l'autorité de certification](../assets/files/seance3/ca_gencivezen.crt)
    - [Clé privée de l'autorité de certification](../assets/files/seance3/ca_gencivezen.key)
1. Inspectez le certificat récupéré
    - Quelle est la différence principale entre ce certificat et le certificat du serveur généré à la question 3 ? ***Comme le certificat de l'exercice précédent, il s'agit aussi d'un certificat auto-signé. Cependant, la principale différence se situe au niveau des extensions : le certificat du CA possède des extensions qui lui permettent de signer d'autres certificats. ***
1. Signez la demande de certificat avec l'autorité de certification et appelez le certificat résultant `gencivezen.crt`. **Accordez une période de validité très courte (1 journée) au certificat résultant**
    - Quelle commande OpenSSL avez-vous utilisée ?
        ```bash
        openssl x509 -req -in gencivezen.csr -CA ca_gencivezen.crt -CAkey ca_gencivezen.key -CAcreateserial -out gencivezen.crt -days 1 -sha256 -copy_extensions copyall
        ```
    - Pourquoi devez-vous fournir le certificat **et** la clé privée du CA pour effectuer cette opération ? ***Le certificat du CA permet de transférer les informations vers le champ `Issuer` du certificat à signer ainsi qu'à valider que le CA possède les bonnes extensions lui permettant de signer. La clé privée du CA sert, quant à elle, à effectuer l'opération de signature sur le certificat à signer. Cette signature sera ensuite validée avec la clé publique du CA, qui est connue de tous.***