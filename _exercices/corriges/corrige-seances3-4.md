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
    - Quelle est la différence principale entre ce certificat et le certificat du serveur généré à la question 3 ? ***Comme le certificat de l'exercice précédent, il s'agit aussi d'un certificat auto-signé. Cependant, la principale différence se situe au niveau des extensions : le certificat du CA possède des extensions qui lui permettent de signer d'autres certificats.***
1. Signez la demande de certificat avec l'autorité de certification et appelez le certificat résultant `gencivezen.crt`. **Accordez une période de validité très courte (1 journée) au certificat résultant**
    - Quelle commande OpenSSL avez-vous utilisée ?
        ```bash
        openssl x509 -req -in gencivezen.csr -CA ca_gencivezen.crt -CAkey ca_gencivezen.key -CAcreateserial -out gencivezen.crt -days 1 -sha256 -copy_extensions copyall
        ```
    - Pourquoi devez-vous fournir le certificat **et** la clé privée du CA pour effectuer cette opération ? ***Le certificat du CA permet de transférer les informations vers le champ `Issuer` du certificat à signer ainsi qu'à valider que le CA possède les bonnes extensions lui permettant de signer. La clé privée du CA sert, quant à elle, à effectuer l'opération de signature sur le certificat à signer. Cette signature sera ensuite validée avec la clé publique du CA, qui est connue de tous.***

    ---

## Partie 2 : Sécurisation du serveur web


### 1. Diagnostic du problème
1. Accédez au portail dans un navigateur.
    - [https://www.gencivezen.test](https://www.gencivezen.test)

1. Récupérez le certificat qui est fourni par le portail.
    - Comment avez-vous réussi à récupérer le certificat ? ***Le certificat peut être récupéré directement à partir du navigateur, généralement en cliquant à la gauche de la barre d'adresse puis en choisissant de voir les détails de sécurité. Avec OpenSSL, on peut également utiliser la commande suivante pour récupérer un certificat: `openssl s_client -connect www.gencivezen.test:443 -servername www.gencivezen.test </dev/null 2>/dev/null | openssl x509 -outform PEM > certificat.crt`***

1. Inspectez le certificat récupéré...
    - à l'aide du navigateur ou de l'explorateur système ***cela se fait généralement en cliquant deux fois sur le certificat***
    - à l'aide d'une commande OpenSSL
      - Quelle est la commande qui a été utilisée ? `openssl x509 -in certificat.crt -text -noout`


1. Pourquoi, selon vous, le certificat est-il jugé invalide par votre navigateur (il peut y avoir plus d'une raison) ?
    - Pour chacune des raisons identifiées, proposez une solution.
        1. ***Le certificat est signé par une autorité de certification qui n'est pas reconnue. On pourrait soit payer pour faire signer notre CSR par une autorité reconnue, ou alors installer manuellement notre CA fictif dans le navigateur (voir étapes dans les directives de préparation du [TP1](../travaux/tp1)***
        1. ***Le certificat est expiré, car sa date de fin est passée. Il faudrait alors signer à nouveau notre CSR, mais cette fois-ci avec une période plus longue (généralement entre 3 mois et 1 an)***

### 2. Amélioration de la configuration du site web
Au lieu d'utiliser la configuration par défaut, nous allons plutôt créer un nouveau site web (aussi appelé hôte virtuel) dans nginx. Dans votre environnement principal :

1. Créez un nouveau répertoire `/var/www/www.gencivezen.test/`
1. Copiez le fichier [index.html](../assets/files/seance4/index.html) vers `/var/www/www.gencivezen.test/`
1. Copiez le fichier [www.gencivezen.test.conf](../assets/files/seance4/www.gencivezen.test.conf) vers `/etc/nginx/sites-available/www.gencivezen.test.conf`
1. Activez le nouveau site web
    ```bash
    sudo ln -s /etc/nginx/sites-available/www.gencivezen.test.conf /etc/nginx/sites-enabled/www.gencivezen.test.conf
    ```
    - À votre avis, que fait cette commande ? ***Nginx sert uniquement les sites web qui sont trouvés dans le répertoire `/etc/nginx/sites-enabled/`. Ainsi, en créant un lien symbolique de `sites-available` vers `sites-enabled`, nous prenons une configuration existante et nous l'activons, de façon à ce que le site correspondant soit servi par Nginx. Sans cette étape, la configuration reste dormante et le site web associé n'est jamais affiché.***
1. En vous basant sur l'étape précédente, désactivez le site web par défault (`/etc/nginx/sites-enabled/default`)
    - Quelle commande avez-vous utilisée ? `sudo rm /etc/nginx/sites-enabled/default`

    {: .astuce}
    > N'oubliez pas de redémarrer nginx après ces étapes
    >
    >```bash
    > sudo systemctl restart nginx
    >```

### 3. Sécurisation de la configuration NGINX

1. Ajoutez des options de sécurité dans la configuration du portail
    ```bash
    sudo nano /etc/etc/nginx/sites-available/www.gencivezen.test.conf
    ```

    - Activez **HSTS** (*HTTP String Transport Security*) pour forcer l’usage de HTTPS
    - Activez uniquement les versions sécuritaires de TLS (TLSv1.2 et TLSv1.3)
    - Forcez explicitement la redirection de HTTP vers HTTPS

    Voici à quoi devrait ressembler le fichier résultant : 
    
        ```
        server {
            listen 443 ssl;
            http2 on;
            server_name www.gencivezen.test;

            ssl_certificate /etc/nginx/certs/gencivezen.crt;
            ssl_certificate_key /etc/nginx/keys/gencivezen.key;

            ssl_protocols TLSv1.2 TLSv1.3;

            add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
            

            root /var/www/html;
            index index.html;
        }

        # Redirection HTTP vers HTTPS 
        server {
            listen 80;
            server_name www.gencivezen.test;
            return 301 https://$host$request_uri;
        }
        ```

1. À l'aide de l'outil **Wireshark**, confirmez que toutes les communications avec le portail sont bien sécurisées avec TLS.


### 4. BONUS : Création d'une autorité de certification
1. Générez une nouvelle clé privée nommée `ca_interne.key` utilisant l'un des algorithmes suivants : RSA ou EC
    - Quelle est la commande OpenSSL utilisée ?
        ```bash
        openssl genpkey -algorithm rsa -out ca_interne.key -pkeyopt rsa_keygen_bits:4096
        openssl req -x509 -new -nodes -key ca_rsa.key -sha256 -days 365 -out ca_interne.crt -addext basicConstraints=CA:TRUE -addext keyUsage=digitalSignature,cRLSign,keyCertSign
        ```
1. Générez un certificat auto-signé pour une nouvelle autorité de certification interne nommé `ca_interne.crt`...
    - en y ajoutant les extensions suivantes :
      - basicConstraints=CA:TRUE
      - keyUsage=digitalSignature,cRLSign,keyCertSign
    - et en précisant le **Autorite de certifiation interne** lorsque l'on vous demande le **Common Name**
            ```bash
            openssl req -x509 -new -nodes -key ca_rsa.key -sha256 -days 365 -out ca_interne.crt -addext basicConstraints=CA:TRUE -addext keyUsage=digitalSignature,cRLSign,keyCertSign
            ```
1. Inspectez votre nouveau certificat
    - Quelle commande OpenSSL avez-vous utilisée ?
        ```bash
        openssl x509 -in ca_interne.crt -text -noout
        ```
    - Quelle est la différence principale entre ce certificat et le certificat du serveur généré précédemment ? ***Notre nouveau certificat de CA est auto-signé, ce qui est généralement le cas pour toutes les CA racine. Les extensions `basicConstraints=CA:TRUE` et `keyUsage=digitalSignature,cRLSign,keyCertSign` sont nécessaires afin que le certificat soit valide comme signataire d'autres certificats.***
1. Signez la demande de certificat `gencivezen.csr` générée à la partie 1 avec votre nouvelle autorité de certification et appelez le certificat résultant `gencivezen.crt`. Cette fois-ci, utilisez une période de validité plus normale, par exemple 6 mois ou 1 an.git
    - Quelle commande OpenSSL avez-vous utilisée ?
        ```bash
        openssl x509 -req -in gencivezen.csr -CA ca_interne.crt -CAkey ca_interne.key -CAcreateserial -out gencivezen.crt -days 365 -sha256 -copy_extensions copyall
        ```
    - Pourquoi devez-vous fournir le certificat et la clé privée du CA pour effectuer cette opération ? ***Le certificat du CA permet de transférer les informations vers le champ `Issuer` du certificat à signer ainsi qu'à valider que le CA possède les bonnes extensions lui permettant de signer. La clé privée du CA sert, quant à elle, à effectuer l'opération de signature sur le certificat à signer. Cette signature sera ensuite validée avec la clé publique du CA, qui est connue de tous.***
1. Remplacez le certificat sur le serveur et redémarrer nginx
        ```bash
        sudo cp gencivezen.crt /etc/nginx/certs/
        sudo systemctl restart nginx
        ```

1. Simulez que votre CA est une autorité de certification reconnue en installant manuellement le certifiat `ca_interne.crt` dans votre navigateur. ***Voir étapes dans les directives de préparation du [TP1](../travaux/tp1)***

1. Accédez au portail dans un navigateur.
    - [https://www.gencivezen.test](https://www.gencivezen.test)
    - Est-ce qu'une communication sécurisée est établie ? ***Normalement, oui!***