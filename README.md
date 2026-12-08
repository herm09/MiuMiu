# MiuMiu – Mini réseau social en PHP

MiuMiu est un petit réseau social inspiré de Twitter, développé en PHP avec une base de données MySQL. On peut créer un compte, se connecter, publier des messages (avec image et tags) et voir le fil des publications.

## Fonctionnalités

- **Inscription** (`inscription.php`) : création d'un compte (nom, prénom, pseudo, e-mail, mot de passe) enregistré dans la table `compte`.
- **Connexion / déconnexion** (`connexion.php`, `deconnexion.php`) : connexion avec le pseudo et le mot de passe, la session PHP garde l'utilisateur connecté.
- **Fil d'actualité** (`home.php`) : affichage des publications de la table `articles`, de la plus récente à la plus ancienne.
- **Publier** : fenêtre (modale) pour écrire un message, ajouter des tags et une image (envoyée dans le dossier `upload/`).
- **Supprimer** une publication.
- **Interface** (`main.js`, `popup.js`) : menu de suggestions qui s'ouvre au clic sur le logo, modale de nouveau message, pop-up qui apparaît en descendant dans le fil.

## Technologies

- PHP 8 (PDO, sessions)
- MySQL / MariaDB
- HTML, CSS (un fichier par composant dans `components/`)
- JavaScript natif

## Structure

```
MiuMiu/
├── database.php                # connexion PDO à la base + démarrage de session
├── home.php / home.template.php                # fil d'actualité, ajout et suppression de posts
├── inscription.php / inscription.template.php  # inscription
├── connexion.php / connexion.template.php      # connexion
├── deconnexion.php
├── header.php, header.template.php, menu.template.php
├── main.js, popup.js           # interactions côté navigateur
├── components/                 # feuilles de style par composant
├── SQL/                        # scripts de création de la base (miumiu.sql, compte.sql)
└── Rendu_Hermione_Tetard_IOT/  # rendu d'un autre cours (IoT MicroPython), sans lien avec le site
```

## Installation

1. Avoir un serveur local PHP + MySQL (MAMP, WAMP, XAMPP…).
2. Cloner le dépôt dans le dossier web du serveur :
   ```bash
   git clone https://github.com/herm09/MiuMiu.git
   ```
3. Créer la base `miumiu` et importer les tables :
   ```bash
   mysql -u root -p -e "CREATE DATABASE miumiu"
   mysql -u root -p miumiu < SQL/miumiu.sql
   mysql -u root -p miumiu < SQL/compte.sql
   ```
4. Le code enregistre des tags avec chaque publication : ajouter la colonne si elle n'existe pas encore :
   ```sql
   ALTER TABLE articles ADD COLUMN Tags VARCHAR(255) NULL;
   ```
5. Créer le dossier qui reçoit les images :
   ```bash
   mkdir upload
   ```
6. Si besoin, adapter les identifiants de connexion dans `database.php` (`$host`, `$db`, `$user`, `$pass`).

## Lancement

Avec MAMP/WAMP/XAMPP, ouvrir http://localhost/MiuMiu/inscription.php pour créer un compte, puis `home.php`.

Ou avec le serveur intégré de PHP, depuis le dossier du projet :

```bash
php -S localhost:8000
```

puis ouvrir http://localhost:8000/inscription.php.

> Projet pédagogique : les mots de passe sont stockés en clair. Pour un vrai site, il faudrait les hacher avec `password_hash()` et les vérifier avec `password_verify()`.
