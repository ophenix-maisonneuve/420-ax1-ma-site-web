---
layout: default
title: "Exercice certificats X.509 et HTTPS"
nav_order: 2
has_toc: false
published: true
---

# Exercice : La gencive zen, la fin!

## Mise en situation
Votre stage en tant qu'administrateur de systèmes de la clinique dentaire **La gencive zen** tire bientôt à sa fin. L'équipe de consultants externe qui travaillait sur la refonte du site web de la clinique a terminé son travail, notamment grâce à l'accès que vous leur aviez configuré avec SSH. Le site web est maintenant prêt à être déployé, mais la direction de la clinique veut s'assurer que cela sera fait selon les meilleures pratiques de sécurité, notamment quant à l'utilisation de HTTPS pour sécuriser l'accès.

Comme la firme externe n'a pas vraiment d'expertise en sécurité, on vous confie cette tâche comme dernier mandat avant de retourner à vos études. 

Saurez-vous relever le défi ?

---

## Objectifs

- générer une paire de clés
- utiliser la paire de clés pour effectuer une signature numérique et sa validation
- analyser la relation entre une clé privée et un certificat X.509
- générer une requête de signature de certificat (CSR)
- signer ce CSR à l’aide d’une CA racine
- diagnostiquer une erreur HTTPS réelle
- installer proprement un certificat sur un serveur Nginx
- appliquer une configuration HTTPS sécuritaire

---



## Partie 1 : Cryptographie et certificats X.509

### Préparation

Les étapes suivantes sont **optionnelles**. Elles sont utiles seulement si vous désirez générer le matériel cryptographique (clés, certificats, etc) directement sur **votre poste de travail** (Windows pour la plupart des étudiants). Sinon, il est toujours possible de générer ce matériel directement dans votre [environnement principal](../notes/principal).

1. Téléchargez la version la plus récente de OpenSSL pour Windows : [https://github.com/openssl/installer/releases](https://github.com/openssl/installer/releases)
1. À partir de l'installateur téléchargé, installez OpenSSL sur votre poste de travail

---

### 1. Génération d'une paire de clés
1. Générez une nouvelle clé privée appelée `gencivezen.key` utilisant l'un des algorithmes suivants : RSA ou EC
    - Quelle est la commande OpenSSL utilisée ?
1. Générez la clé publique appelée `gencivezen.pub` à partir de la clé privée `gencivezen.key`
    - Quelle est la commande OpenSSL utilisée ?
    - Pourquoi est-il toujours possible de récupérer la clé publique à partir de la clé privée, mais pas l'inverse ?

### 2. Création d'une signature numérique
1. Téléchargez le fichier [index.html](../assets/files/seance3/index.html)
1. À l'aide de la clé privée `gencivezen.key`, effectuez une signature numérique sur le fichier `index.html`
    - Quelle est la commande OpenSSL utilisée ?
    - Dans une situation réelle, à quoi aurait pu servir cette étape ?
1. À l'aide de la clé publique `gencivezen.pub`, validez la signature numérique du fichier `index.html`
    - Quelle est la commande OpenSSL utilisée ?
    - Si la signature est valide, qu'est-ce que cela vous garantit ?

### 3. Génération d’un certificat auto-signé
1. En utilisant la clé privée `gencivezen.key`, générez une requête de signature de certificat (*CSR*) appelée `gencivezen.csr`
    - Quelle est la commande OpenSSL utilisée ?
    
    {: .astuce}
    > N'oubliez pas le *Subject Alternate Name (SAN)*, qui doit correspondre au nom de domaine **www.gencivezen.test** et être ajouté avec l'option `-addExt "SubjectAltName=DNS:<nom du domaine>"`
1. Inspectez votre requête de signature de certificat
    - Le fichier est-il lisible en texte clair ?
    - Existe-t-il une commande OpenSSL permettant de l'afficher de façon plus lisible ? Laquelle ?
1. Signez la demande de certificat avec la même clé privée `gencivezen.key` et appelez le certificat résultant `gencivezen.crt`
    - Quelle commande OpenSSL avez-vous utilisée ?

### 4. Signature avec une autorité de certification
1. Récupérez les fichiers suivants :
    - [Certificat de l'autorité de certification](../assets/files/seance3/ca_gencivezen.crt)
    - [Clé privée de l'autorité de certification](../assets/files/seance3/ca_gencivezen.key)
1. Inspectez le certificat récupéré
    - Quelle est la différence principale entre ce certificat et le certificat du serveur généré à la question 3 ?
1. Signez la demande de certificat avec l'autorité de certification et appelez le certificat résultant `gencivezen.crt`. **Accordez une période de validité très courte (1 journée) au certificat résultant**
    - Quelle commande OpenSSL avez-vous utilisée ?
    - Pourquoi devez-vous fournir le certificat **et** la clé privée du CA pour effectuer cette opération ?

---

## Partie 2 : Sécurisation du serveur web

### Préparation

Les étapes préparatoires suivantes sont à réaliser dans votre [environnement principal](../notes/principal).

1. Copiez le fichier [index.html](../assets/files/seance4/index.html) vers `/var/www/html/index.html` sur votre environnement principal.


1. Copiez le fichier [www.gencivezen.test.conf](../assets/files/seance4/www.gencivezen.test.conf) vers `/etc/nginx/sites-available/default` (il faudra écraser le fichier existant)


1. Copiez le certificat généré à l'étape 4 de la partie 1 (`gencivezen.crt`) dans `/etc/nginx/certs`

    ```bash
    sudo mkdir /etc/nginx/certs
    sudo cp gencivezen.crt /etc/nginx/certs/
    ```

    {: .highlight}
    > Si vous n'avez pas eu le temps de compléter l'étape 4, vous pouvez utiliser ce certificat : [Certificat](../assets/files/seance4/gencivezen.crt)

1. Copiez la clé privée générée dans la partie 1 (`gencivezen.key`) dans `/etc/nginx/keys`

    ```bash
    sudo mkdir /etc/nginx/keys
    sudo cp gencivezen.key /etc/nginx/keys/
    ```

    {: .highlight}
    > Si vous n'avez pas eu le temps de compléter l'étape 4, vous pouvez utiliser cette clé : [Clé privée](../assets/files/seance4/gencivezen.key)

1. Redémarrez le serveur web

    ```bash
    sudo systemctl restart nginx
    ```

1. Finalement, simulez la résolution DNS pour le domaine `www.gencivezen.test` en modifiant le fichier d'hôtes comme suit :

    <details markdown="1">
    <summary markdown="span">**Windows**</summary>

    Sous Windows, le fichier *hosts* se trouve dans `C:\Windows\System32\drivers\etc\hosts`

    1. Ouvrir **Bloc‑notes** en tant qu’administrateur :
        - Menu Démarrer → taper *Bloc‑notes* → clic droit → *Exécuter en tant qu’administrateur*
    2. Ouvrir le fichier :

        ```
        C:\Windows\System32\drivers\etc\hosts
        ```

    3. Ajouter la ligne suivante :

        ```
        192.168.50.10   www.gencivezen.test  //remplacez par l'IP de votre VM
        ```

    4. Enregistrer.
    </details>

    <details markdown="1">
    <summary markdown="span">**Linux**</summary>
    Sous Linux, le fichier *hosts* se trouve dans `/etc/hosts`

    1. Ouvrir un terminal.
    2. Éditer le fichier avec `sudo` (utiliser l’éditeur de votre choix, ici *nano*) :

        ```bash
        sudo nano /etc/hosts
        ```

    3. Ajouter une ligne au bas du fichier :

        ```
        192.168.50.10   www.gencivezen.test  //remplacez par l'IP de votre VM
        ```

    4. Sauvegarder et fermer l’éditeur.
    </details>


### 1. Diagnostic du problème
1. Accédez au portail dans un navigateur.
    - [https://www.gencivezen.test](https://www.gencivezen.test)

1. Récupérez le certificat qui est fourni par le portail.
    - Comment avez-vous réussi à récupérer le certificat ?

1. Inspectez le certificat récupéré...
    - à l'aide du navigateur ou de l'explorateur système
    - à l'aide d'une commande OpenSSL
      - Quelle est la commande qui a été utilisée ?


1. Pourquoi, selon vous, le certificat est-il jugé invalide par votre navigateur (il peut y avoir plus d'une raison) ?
    - Pour chacune des raisons identifiées, proposez une solution.

### 2. Amélioration de la configuration du site web
Au lieu d'utiliser la configuration par défaut, nous allons plutôt créer un nouveau site web (aussi appelé hôte virtuel) dans nginx. Dans votre environnement principal :

1. Créez un nouveau répertoire `/var/www/www.gencivezen.test/`
1. Copiez le fichier [index.html](../assets/files/seance4/index.html) vers `/var/www/www.gencivezen.test/`
1. Copiez le fichier [www.gencivezen.test.conf](../assets/files/seance4/www.gencivezen.test.conf) vers `/etc/nginx/sites-available/www.gencivezen.test.conf`
1. Activez le nouveau site web
    ```bash
    sudo ln -s /etc/nginx/sites-available/www.gencivezen.test.conf /etc/nginx/sites-enabled/www.gencivezen.test.conf
    ```
    - À votre avis, que fait cette commande ?
1. En vous basant sur l'étape précédente, désactivez le site web par défault (`/etc/nginx/sites-enabled/default`)
    - Quelle commande avez-vous utilisée ?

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

1. À l'aide de l'outil **Wireshark**, confirmez que toutes les communications avec le portail sont bien sécurisées avec TLS.


### 4. BONUS : Création d'une autorité de certification
1. Générez une nouvelle clé privée nommée `ca_interne.key` utilisant l'un des algorithmes suivants : RSA ou EC
    - Quelle est la commande OpenSSL utilisée ?
1. Générez un certificat auto-signé pour une nouvelle autorité de certification interne nommé `ca_interne.crt`...
    - en y ajoutant les extensions suivantes :
      - basicConstraints=CA:TRUE
      - keyUsage=digitalSignature,cRLSign,keyCertSign
    - et en précisant le **Autorite de certifiation interne** lorsque l'on vous demande le **Common Name**
1. Inspectez votre nouveau certificat
    - Quelle commande OpenSSL avez-vous utilisée ?
    - Quelle est la différence principale entre ce certificat et le certificat du serveur généré précédemment ?
1. Signez la demande de certificat `gencivezen.csr` générée à la partie 1 avec votre nouvelle autorité de certification et appelez le certificat résultant `gencivezen.crt`. Cette fois-ci, utilisez une période de validité plus normale, par exemple 6 mois ou 1 an.git
    - Quelle commande OpenSSL avez-vous utilisée ?
    - Pourquoi devez-vous fournir le certificat et la clé privée du CA pour effectuer cette opération ?
1. Remplacez le certificat sur le serveur et redémarrer nginx
    ```bash
    sudo cp gencivezen.crt /etc/nginx/certs/
    sudo systemctl restart nginx
    ```

1. Simulez que votre CA est une autorité de certification reconnue en installant manuellement le certifiat `ca_interne.crt` dans votre navigateur

1. Accédez au portail dans un navigateur.
    - [https://www.gencivezen.test](https://www.gencivezen.test)
    - Est-ce qu'une communication sécurisée est établie ?

