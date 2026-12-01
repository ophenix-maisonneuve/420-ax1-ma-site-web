---
layout: default
title: Exercice SSH - Corrigé
parent: Exercice SSH
nav_order: 1
published: false
---

# Exercice: La gencive zen, la suite!

## Corrigé

## 1. Validation de l'accès SSH par mot de passe
Vous désirez d'abord vous assurer que la connectivité fonctionne. Ensuite, vous voulez vous assurer que personne ne se connectera au serveur SSH en tant que l'utilisateur `root`.
 
1. À l'aide d'un client SSH sur votre poste de travail (MobaXTerm, PuTTY, ligne de commande, etc), connectez-vous à votre VM.
  - **Question**: S'il s'agit de la première connexion, votre client SSH vous demandera d'accepter la clé publique du serveur. À quoi sert cette étape?
  - **Réponse**: Cette étape permet au client de valider que le serveur auquel il se connecte est le même que lors des sessions précédentes. Ainsi, si la clé change, le client saura qu'il n'interagit plus avec le serveur auquel il faisait confiance; il pourrait donc s'agir d'une tentative d'interception des données avec une attaque *man-in-the-middle*.

1. Empêchez la connexion SSH par l'utilisateur `root`
  - **Question**: Quelle option devez-vous modifier dans la configuration du serveur SSH?
  - **Réponse**: On doit ajouter l'option `PermitRootLogin no`, soit dans le fichier `/etc/ssh/sshd_config` ou, préférablement, dans un fichier avec l'extension `.conf` sous `/etc/ssh/sshd_config.d`
  - **Question**: Faites varier ce paramètre pour permettre ou interdire la connexion de l'utilisateur `root` pour constater son effet.
  - **Réponse**: Lorsque l'on utilise `PermitRootLogin no`, l'utilisateur `root` ne peut pas se connecter. Lorsqu'on utilise l'option `PermitRootLogin yes`, il devient possible de se connecter en SSH avec l'utilisateur `root`
    - *Vous devrez redémarrer le serveur ssh après chaque modification à l'aide de la commande `sudo systemctl restart sshd`*

    {: .astuce}
    >Sur votre VM, il y a deux endroits possibles où vous pouvez configurer les options du serveur SSH:
    >  - `/etc/ssh/sshd_config`
    >  - Ajouter un fichier sous `.conf` sous `/etc/ssh/sshd_config.d/`
    >
    > À votre avis, à quel endroit est-il préférable d'effectuer cette modification? Pourquoi?


## 2. Copie des fichiers du site web
Vous voulez maintenant copier le fichier HTML du site web qui vous a été fourni par l'équipe de consultants sur le serveur. Il est disponible [ici](../assets/files/seance2/index.html).

1. Sur votre poste de travail, à l'aide d'un client SFTP (ex.: MobaXTerm, FileZilla), transférez le fichier `index.html` sur la VM.
1. Sur votre poste de travail, tentez maintenant de copier le fichier `index.html` en utilisant l'outil en ligne de commande `scp` plutôt que par SFTP.
    ```bash
    scp index.html tux@<ip de votre vm>:/home/tux/index.html
    ```
    - **Question**: Pouvez-vous identifier des scénarios où SCP serait préférable à SFTP pour transférer des fichiers?
    - **Réponse**: SFTP est généralement plus facile d'utilisation pour des humains, alors que SCP est généralement mieux adapté pour des scripts (même s'il peut aussi être utilisé par des humains, bien sûr)
1. Sur votre VM, copiez le fichier `index.html` vers `/var/www/html/index.html`
    ```bash
    sudo cp /home/tux/index.html /var/www/html/index.html
    ```
1. Sur votre poste de travail, pointez votre navigateur vers l'adresse `http://<ip de votre VM>`
    - Vous devriez voir la page d'accueil du nouveau site web
    
    {: .highlight}
    > Le site est présentement accessible sur le réseau local. Cependant, l'équipe de consultants, qui travaille à distance, n'a pas cet accès. C'est pourquoi nous configurerons plus tard la redirection de ports SSH...


## 3. Authentification par clé publique
Afin d'augmenter la sécurité, vous désirez maintenant interdire la connexion par mot de passe au profit de l'utilisation d'une clé publique unique par utilisateur.

1. Sur votre poste de travail, générez une paire de clés SSH
  - Avec **MobaXTerm**, sélectionnez **Tools -> MobaKeyGen (SSH key generator)**, puis cliquez sur **Generate**
  ![SSH Keygen](../assets/images/seance2/moba-ssh-keygen.png)

1. Sauvegardez la clé privée à l'endroit désiré en cliquant sur **Save private key**
1. Copiez le contenu de la clé **publique** (affichée dans l'encadré **Public key for pasting into OpenSSH server) à la suite du fichier `~/.ssh/authorized_keys` sur votre VM
1. Fermez la fenêtre
1. Dans la barre de gauche, faites un clic droit sur votre session courante, puis **Edit session**
  ![SSH Key](../assets/images/seance2/moba-ssh-key.png)
1. Dans l'onglet **Advanced SSH settings**, choisissez la clé privée sauvegardée aux étapes précédentes dans la boîte **Use private key** 
1. Sur votre VM, dans le même fichier où vous avez fait les modifications à la **question 1**, ajoutez des paramètres de configuration pour activer la connexion par clé publique
    ```bash
    sudo nano /etc/ssh/sshd_config.d/<votre fichier>.conf
    ```
    ```bash
    PubkeyAuthentication yes
    ```
  
    {: .highlight}
    > Vous devrez redémarrer le serveur ssh après chaque modification à l'aide de la commande `sudo systemctl restart sshd`
1. Testez la connexion.
    - **Question**: Pourquoi le serveur SSH ne vous demande-t-il plus le mot de passe?
    - **Réponse**: Parce que lorsque le client est configuré pour utiliser une clé pour s'authentifier, cette méthode est, par défaut, préférée à la méthode par mot de passe. Donc, le serveur accepte d'abord la clé comme méthode d'authentification et ne demande pas de mot de passe.
1. Une fois la connexion par clé publique validée, modifiez une nouvelle fois le fichier de configuration du serveur SSH pour interdire la connexion par mot de passe
    ```bash
    sudo nano /etc/ssh/sshd_config.d/<votre fichier>.conf
    ```
    ```bash
    PubkeyAuthentication yes
    PasswordAuthentication no
    ```


## 4. Redirection de port local (tunnel local)
La prochaine étape consiste à valider que les développeurs de l'équipe externe pourront accéder au serveur web même s'il n'est pas exposé publiquement sur Internet.

1. Sur votre poste de travail, redirigez votre port ***8888*** en local vers le port ***80*** de votre VM.
    - Avec **MobaXTerm**, sélectionnez **Tools -> MobaSSHTunnel (port forwarding) -> New SSH Tunnel -> Local port forwarding**. La configuration à utiliser est la suivante:
    ![](../assets/images/seance2/ssh-local-tunnel.png)
1. Sur votre poste de travail, utilisez un navigateur web pour naviguer vers l'adresse `http://localhost:8888`. La page d'accueil du site web de la gencive zen devrait s'afficher.
    - **Question**: Expliquez le chemin emprunté par les paquets IP qui explique que cette étape fonctionne.
    - **Réponse**:
      1. La requête provenant du navigateur est envoyée vers http://localhost:8888
      1. Les paquets de la requête passent dans le tunnel établi avec la connexion SSH, car le port 8888 en local est redirigé vers le serveur SSH
      1. Une fois rendus sur le serveur SSH, les paquets de la requête sont redirigés vers localhost:80, qui est l'adresse sur laquelle écoute le serveur web
      1. La réponse du serveur web emprunte ensuite le chemin inverse, permettant d'afficher la page web dans votre navigateur


## 5. Redirection de port distant (tunnel distant)
Les développeurs de l'équipe aimeraient avoir la possibilité de démontrer leur progrès à leurs collègues directement à partir de leur poste de travail sans avoir à déployer le code sur le serveur web. Comme tous les membres de l'équipe ont accès au serveur en SSH, vous leur proposez de faire une redirection de port distant. Cette dernière étape consiste à valider cette approche. 

1. Avec **MobaXTerm**, allez sous **Tools -> Network services** et démarrez le **HTTP Server**.
    ![HTTP server](../assets/images/seance2/moba-http-server)
1. Déposez le fichier `index.html` utilisé à la question 3 dans le répertoire de votre serveur HTTP.
1. Modifiez le fichier `index.html` à votre guise. Ceci vous permet de simuler les actions d'un développeur de la firme externe qui travaille sur le site directement sur son poste de travail.
1. Sur votre poste de travail, effectuez une redirection distante du port ***8888*** sur le serveur vers votre port ***80***.
    - Avec **MobaXTerm**, sélectionnez **Tools -> MobaSSHTunnel (port forwarding) -> New SSH Tunnel -> Remote port forwarding**. La configuration à utiliser est la suivante:
    ![](../assets/images/seance2/ssh-remote-tunnel.png)
1. Sur votre poste de travail, utilisez un navigateur web pour naviguer vers l'adresse `http://<ip de votre vm>:8888`. La page d'accueil modifiée que vous hébergez sur votre poste de travail devrait s'afficher.

      {: .warning}
      > Il se peut que vous ayez à ajouter la configuration suivante à votre serveur SSH pour permettre la connexion de votre poste de travail au port exposé (8888):
      > 
      > ```bash
      > nano /etc/ssh/sshd_config.d/<votre fichier>.conf
      >```
      >```bash
      >GatewayPorts yes
      >```

    - **Question**: Expliquez le chemin emprunté par les paquets IP qui explique que cette étape fonctionne.
    - **Réponse**
      1. La requête provenant de votre navigateur se rend au port 8888 de votre VM
      1. Le port 8888 de la VM étant redirigé vers localhost:80 sur votre poste de travail, la requête se rend à ce port (c'est le port sur lequel écoute votre serveur HTTP local)
      1. Votre serveur HTTP répond, et la réponse revient vers votre VM, qui fait suivre la réponse à votre navigateur. Cela lui permet d'afficher la page web
