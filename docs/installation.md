### 1.2. Création du dépôt GitHub

Le dépôt GitHub a été créé avec les paramètres suivants :

- **Nom** : linux-enterprise-server
- **Visibilité** : Public
- **Initialisation** : dépôt vide (sans README, .gitignore ni licence)

L'URL du dépôt est : https://github.com/<TON_USER>/linux-enterprise-server.git

Le dépôt est public pour permettre sa consultation comme portfolio technique.

### 1.3. Installation et configuration de Git

Git est installé sur la machine hôte. La configuration globale définit l'identité 
utilisée pour les commits :

# Vérifie que Git est installé
$ git --version

# Configure ton identité
$ git config --global user.name "Ton Nom"
$ git config --global user.email "ton.email@exemple.com"

# Vérifie la configuration
$ git config --list

### 1.4. Création de l'arborescence du projet

L'arborescence du projet est organisée de manière à séparer clairement :

- **docs/** : documentation du projet (installation, sécurité, procédures)
- **scripts/** : scripts Bash d'automatisation (backup, monitoring)
- **config/** : fichiers de configuration exportés (SSH, UFW, Fail2ban, Nginx)
- **cron/** : tâches planifiées
- **tests/** : scripts de vérification

Structure complète :

linux-enterprise-server/
├── README.md
├── docs/
│   ├── screenshots/
│   ├── installation.md
│   ├── security.md
│   ├── backup-restore.md
│   └── users-permissions.md
├── scripts/
├── config/
│   ├── ssh/
│   ├── ufw/
│   ├── fail2ban/
│   └── nginx/
├── cron/
└── tests/

### 1.5. Initialisation du dépôt et premier commit

Le dépôt Git local est initialisé avec la commande `git init`.

Tous les fichiers sont ajoutés à l'index avec `git add .`, puis le premier commit 
est créé :

$ git commit -m "structure du dépôt et documentation"

### 1.6. Vérification et publication du projet

Le dépôt local est lié au dépôt distant GitHub :

$ git remote add origin https://github.com/<TON_USER>/linux-enterprise-server.git

### 2.1. Mise à jour du système

Avant toute configuration, le système est mis à jour pour appliquer les derniers 
correctifs de sécurité et les mises à jour de stabilité.

```bash
$ sudo apt update
$ sudo apt upgrade -y

### 2.2. Installation des outils de base

Plusieurs utilitaires sont installés pour faciliter l'administration et le diagnostic :

- **git** : gestion de versions
- **curl, wget** : téléchargement de fichiers et tests HTTP
- **htop** : surveillance des processus en temps réel
- **net-tools** : utilitaires réseau (ifconfig, netstat)
- **vim** : éditeur de texte en ligne de commande
- **bash-completion** : autocomplétion des commandes
- **acl** : gestion des listes de contrôle d'accès
- **tree** : affichage de l'arborescence des dossiers

```bash
$ sudo apt install -y git curl wget htop net-tools vim bash-completion acl tree

### 2.3. Configuration du hostname

Le serveur reçoit un nom d'hôte explicite pour faciliter son identification dans 
les journaux et les connexions SSH.

```bash
$ sudo hostnamectl set-hostname prod-server
$ hostname
prod-server

### 2.4. Vérification de l'état du serveur

Les commandes suivantes permettent de valider l'environnement technique et les 
ressources allouées à la machine virtuelle.

```bash
$ uname -r
5.15.0-xx-generic

$ lsb_release -a
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.x LTS
Release:        20.04
Codename:       focal

$ df -h
$ free -h

$ git add docs/
$ git commit -m "docs: Partie II - Installation et configuration initiale du serveur"
$ git push


## Création des groupes utilisateurs

Afin d'organiser les comptes utilisateurs et de faciliter la gestion des permissions, trois groupes ont été créés sur le serveur Linux.

Les commandes utilisées sont :

```bash
sudo groupadd admins
sudo groupadd developers
sudo groupadd auditors
```

Les groupes correspondent aux catégories suivantes :

- **admins** : administrateurs du serveur.
- **developers** : utilisateurs chargés du développement des applications.
- **auditors** : utilisateurs chargés de l'audit et de la consultation des informations.

La création des groupes a été vérifiée avec la commande :

```bash
getent group admins developers auditors
```

Cette organisation servira de base à la définition des permissions et des droits d'accès aux ressources du serveur.


### 3.1. Création des groupes

La gestion des accès repose sur une séparation des rôles. Trois groupes sont créés pour isoler les responsabilités :

- `admins` : accès complet à la configuration système.
- `developers` : accès aux fichiers applicatifs.
- `auditors` : accès en lecture seule aux journaux.

La commande `getent` vérifie la création effective des groupes dans le système.

3.2. Création des utilisateurs

### 3.2. Création des utilisateurs

Les utilisateurs sont créés avec un répertoire personnel (`-m`) et un shell par défaut (`-s /bin/bash`). Le groupe principal définit leur rôle par défaut, les groupes secondaires étendent leurs permissions.

| Utilisateur | Groupe principal | Groupe secondaire | Rôle |
|-------------|------------------|-------------------|------|
| karim       | developers       | admins            | Administrateur |
| bacar         | developers       | -                 | Développeur |
| chaher     | developers       | -                 | Développeur |
| djana       | auditors         | -                 | Auditeur |


### 3.3. Configuration des droits sudo

Les droits d'administration sont délégués via le groupe `admins`. 
La configuration est placée dans `/etc/sudoers.d/admins` pour éviter de modifier le fichier `sudoers` principal. 
Cette méthode réduit les risques d'erreur de syntaxe qui pourraient bloquer l'accès root.

Les permissions du fichier sont fixées à 440, comme l'exige la commande `sudo`.

### 3.4. Vérification et tests

Les commandes `id` vérifient l'appartenance aux groupes. 
Les tests `sudo` valident la politique de sécurité : `karim` peut exécuter des commandes root, 
tandis que `bacar` reçoit un message d'erreur indiquant qu'il ne figure pas dans le fichier sudoers.


$ git add docs/
$ git commit -m "docs: Partie III - Gestion des utilisateurs et des groupes"
$ git push

