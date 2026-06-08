# Application de Vote Électronique

Système de vote électronique pour l'élection d'un délégué de classe, avec base de données **MySQL** visible dans **phpMyAdmin**.

## Technologies

- **Frontend** : HTML5, CSS3, JavaScript Vanilla
- **Backend** : Node.js + Express.js
- **Base de données** : MySQL (phpMyAdmin)

## Prérequis

1. [Node.js](https://nodejs.org/) version 18 ou supérieure
2. [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + phpMyAdmin)

## Installation

### Étape 1 — Installer XAMPP

1. Téléchargez et installez XAMPP
2. Ouvrez le **XAMPP Control Panel**
3. Démarrez **Apache** et **MySQL**

### Étape 2 — Configurer phpMyAdmin

1. Ouvrez [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
2. Connectez-vous avec :
   - **Utilisateur** : `root`
   - **Mot de passe** : *(laisser vide par défaut sur XAMPP)*

La base `vote_electronique` sera créée **automatiquement** au premier lancement du serveur.

> **Option manuelle** : vous pouvez aussi importer le fichier `backend/database.sql` via phpMyAdmin → Importer.

### Étape 3 — Configurer le projet

```bash
# Installer les dépendances
npm install

# Copier la configuration (si pas déjà fait)
copy .env.example .env
```

Modifiez `.env` si vos identifiants MySQL sont différents :

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=vote_electronique
PORT=3000
```

### Étape 4 — Lancer l'application

```bash
npm start
```

- **Vote** : [http://localhost:3000](http://localhost:3000)
- **Résultats** : [http://localhost:3000/results.html](http://localhost:3000/results.html)
- **phpMyAdmin** : [http://localhost/phpmyadmin](http://localhost/phpmyadmin)

## Tables MySQL (phpMyAdmin)

| Table       | Colonnes                                      |
|-------------|-----------------------------------------------|
| `candidats` | id, nom, photo, programme                     |
| `votes`     | id, studentId, candidateId, created_at        |

Dans phpMyAdmin, sélectionnez la base `vote_electronique` pour voir :
- Les **4 candidats** insérés automatiquement
- Tous les **votes** enregistrés en temps réel

## API REST

| Méthode | Endpoint           | Description              |
|---------|--------------------|--------------------------|
| GET     | `/api/candidates`  | Liste des candidats      |
| POST    | `/api/vote`        | Enregistrer un vote      |
| GET     | `/api/results`     | Résultats de l'élection  |

## Dépannage

| Problème | Solution |
|----------|----------|
| `ECONNREFUSED` | Démarrez MySQL dans XAMPP |
| `Access denied` | Vérifiez `DB_USER` et `DB_PASSWORD` dans `.env` |
| Port 3000 occupé | Changez `PORT=3001` dans `.env` |
