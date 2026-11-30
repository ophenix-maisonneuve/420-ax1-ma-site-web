---
layout: default
title: Exercice SSH
nav_order: 2
published: false
---

# Exercice: La gencive zen, la suite!

## Mise en situation
Vous poursuivez votre stage en tant qu'administrateur de systèmes de la clinique dentaire **La gencive zen**. Depuis quelques semaines, une équipe de consultants externes travaille sur une refonte du site web de la clinique. Le nouveau site n'étant pas encore complètement prêt et testé, l'équipe aimerait pouvoir le déployer sur le serveur tout en s'assurant qu'il n'est pas accessible publiquement depuis l'Internet. Le port 22 (SSH) est déjà ouvert sur Internet à la clinique, car vous en avez besoin pour administrer les serveurs à distance.

Vous êtes donc mandaté pour leur fournir un accès distant au serveur de l'entreprise qui répondra à leurs besoins. Après une première analyse, vous décidez de procéder selon les étapes suivantes:

1. Fournir un accès SSH avec mot de passe pour valider la connectivité
1. Utiliser SCP ou SFTP pour transférer les fichiers du site web
1. Restreindre l'accès à l'utilisation de clés SSH
1. Utiliser une redirection de port local afin que les développeurs puissent accéder au site via leur navigateur
1. Démontrer l'utilisation d'une redirection de port distant pour permettre à un développeur de partager son serveur local

---

## Objectifs

- Se familiariser avec les principales options de configuration d'un serveur SSH
- Comprendre les divers mécanismes d'authentification du client avec SSH
- Utiliser les mécanismes de transfert de fichiers fournis par SSH
- Effectuer une redirection de port local et distant avec SSH

---

## Étapes de réalisation

Les étapes suivantes sont à réaliser dans votre [environnement principal](../notes/principal). Dans le cadre de cet exercice, cet environnement simulera le serveur auquel vous voulez donner accès.

## 1. Validation de l'accès SSH par mot de passe
Vous désirez d'abord vous assurer que la connectivité fonctionne. Ensuite, vous voulez vous assurer que personne ne se connectera au serveur SSH en tant que l'utilisateur `root`.
 
1. À l'aide d'un client SSH sur votre poste de travail (MobaXTerm, PuTTY, ligne de commande, etc), connectez-vous à votre VM.
  - **Question**: S'il s'agit de la première connexion, votre client SSH vous demandera d'accepter la clé publique du serveur. À quoi sert cette étape?

1. Empêchez la connexion SSH par l'utilisateur `root`
  - **Question**: Quelle option devez-vous modifier dans la configuration du serveur SSH?
  - **Question**: Faites varier ce paramètre pour permettre ou interdire la connexion de l'utilisateur `root` pour constater son effet.
    - *Vous devrez redémarrer le serveur ssh après chaque modification à l'aide de la commande `sudo systemctl restart sshd`*

    {: .astuce}
    >Sur votre VM, il y a deux endroits possibles où vous pouvez configurer les options du serveur SSH:
    >  - `/etc/ssh/sshd_config`
    >  - Ajouter un fichier sous `.conf` sous `/etc/ssh/sshd_config.d/`
    >
    > À votre avis, à quel endroit est-il préférable d'effectuer cette modification? Pourquoi?


## 2. Copie des fichiers du site web
Vous voulez maintenant copier les fichiers du site web qui vous ont été fournis par l'équipe de consultants sur le serveur. Ils sont disponibles [ici](../assets/files/seance2/index.html)

1. Sur votre poste de travail, à l'aide d'un client SFTP (MobaXTerm, FileZilla) sur votre poste de travail, transférez le fichier `index.html` sur la VM.
1. Sur votre poste de travail, tentez de copier le fichier `index.html` en utilisant l'outil en ligne de commande `scp` plutôt que par SFTP. 
    - **Question**: Pouvez-vous identifier des scénarios où SCP serait préférable à SFTP pour transférer des fichiers?
1. Sur votre VM, copiez le fichier `index.html` vers `/var/www/html/index.html`
1. Sur votre poste de travail, pointez votre navigateur vers l'adresse `http://<ip de votre VM>`
    - Vous devriez voir la page d'accueil du nouveau site web
    {: .highlight}
    > Le site est présentement accessible sur le réseau local. Cependant, l'équipe de consultants, qui travaille à distance, n'a pas cet accès. C'est pourquoi nous configurerons plus tard la redirection de ports SSH...


## 3. Authentification par clé publique
Afin d'augmenter la sécurité, vous désirez maintenant interdire la connexion par mot de passe au profit de l'utilisation d'une clé publique unique par utilisateur.

1. Sur votre poste de travail, générez une paire de clés SSH
  - Avec **MobaXTerm**, cela se fait à partir du menu **Tools -> MobaKeyGen (SSH key generator)**
  - Avec **PuTTY**, cela se fait avec l'outil **PuTTYGen (PuTTY Key Generator)**
  - Sous Linux, cela se fait à l'aide de la commande `ssh-keygen`
1. Copiez le contenu de la clé **publique** à la suite du fichier `~/.ssh/authorized_keys` sur votre VM
1. Sur votre VM, dans le même fichier où vous avez fait les modifications à la **question 1**, ajoutez des paramètres de configuration pour...
  - Activer la connexion par clé publique
    {: .highlight}
    > Vous devrez redémarrer le serveur ssh après chaque modification à l'aide de la commande `sudo systemctl restart sshd`
1. Testez la connexion.
  - **Question**: Pourquoi le serveur SSH ne vous demande-t-il plus le mot de passe?
1. Une fois la connexion par clé publique validée, modifiez une nouvelle fois le fichier de configuration du serveur SSH pour...
  - Interdire la connexion par mot de passe


## 4. Redirection de port local (tunnel local)
La prochaine étape consiste à valider que les développeurs de l'équipe externe pourront accéder au serveur web même s'il n'est pas exposé publiquement sur Internet.

1. Sur votre poste de travail, redirigez votre port ***8888*** en local vers le port ***80*** de votre VM.
    - Avec **MobaXTerm**, cela se fait à partir du menu **Tools -> MobaSSHTunnel (port forwarding) -> New SSH Tunnel -> Local port forwarding**. Il s'agit ensuite d'entrer les informations pour se connecter au serveur SSH et l'adresse IP et le port du serveur distant (ici, ***localhost*** et port **80**)
    - Avec **PuTTY**, cela se fait en choisissant **Connexion -> SSH -> Tunnels**. Il faut ensuite choisir entrer le port local dans **Source port** et l'adresse IP et le port de destination sous **Destination** (ici, ***localhost*** et port **80**). Il faut ensuite choisir l'option **Local**
    - Sous Linux, cela se fait à l'aide de la commande `ssh` avec l'option `-L` (voir [notes de cours](../notes/client-ssh)).
1. Sur votre poste de travail, utilisez un navigateur web pour naviguer vers l'adresse `http://localhost:8888`. La page d'accueil du site web de la gencive zen devrait s'afficher.
    - **Question**: Expliquez le chemin emprunté par les paquets IP qui explique que cette étape fonctionne.


## 5. Redirection de port distant (tunnel distant)
Les développeurs de l'équipe aimeraient avoir la possibilité de démontrer leur progrès à leurs collègues directement à partir de leur poste de travail sans avoir à déployer le code sur le serveur web. Comme tous les membres de l'équipe ont accès au serveur en SSH, vous leur proposez de faire une redirection de port distant. Cette dernière étape consiste à valider cette approche. 

1. Avec **MobaXTerm**, allez sous **Tools -> Network services** et démarrez le **HTTP Server**.
    - Dans les paramètres, vous pouvez ajuster le répertoire contenant les fichiers servis par votre serveur web.
1. Déposez le fichier `index.html` utilisé à la question 3 dans le répertoire de votre serveur HTTP.
1. Modifiez le fichier `index.html` à votre guise. Ceci vous permet de simuler les actions d'un développeur de la firme externe qui travaille sur le site directement sur son poste de travail.
1. Sur votre poste de travail, effectuez une redirection distante du port ***8888*** sur le serveur vers votre port ***80***.
    - Avec **MobaXTerm**, cela se fait à partir du menu **Tools -> MobaSSHTunnel (port forwarding) -> New SSH Tunnel -> Remote port forwarding**. Il s'agit ensuite d'entrer les informations pour se connecter au serveur SSH et l'adresse IP et le port du serveur local (ici, ***localhost*** et port **80**)
    - Avec **PuTTY**, cela se fait en choisissant **Connexion -> SSH -> Tunnels**. Il faut ensuite choisir entrer le port local dans **Source port** et l'adresse IP et le port de destination sous **Destination** (ici, ***localhost*** et port **80**). Il faut ensuite choisir l'option **Remote**.
    - Sous Linux, cela se fait à l'aide de la commande `ssh` avec l'option `-R` (voir [notes de cours](../notes/client-ssh)).
1. Sur votre poste de travail, utilisez un navigateur web pour naviguer vers l'adresse `http://<ip de votre vm>:8888`. La page d'accueil modifiée que vous hébergez sur votre poste de travail devrait s'afficher.
    - **Question**: Expliquez le chemin emprunté par les paquets IP qui explique que cette étape fonctionne.
