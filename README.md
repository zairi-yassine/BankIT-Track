# BankIT-Track

Application web de gestion des incidents IT, développée pendant un stage à la **Banque Centrale Populaire (BCP)** à Casablanca (juillet – août 2025).

BankIT-Track centralise la création, l'assignation et le suivi des incidents IT (appelés *dossiers*) pour quatre profils d'utilisateurs, avec des tableaux de bord adaptés à chaque rôle et des alertes automatiques pour anticiper les échéances.

> Ce dépôt présente le projet (rapport et captures d'écran). Le rapport complet est disponible ici : **[BankITpfa.pdf](BankITpfa.pdf)**.

## Contexte

Dans un environnement bancaire, les incidents IT doivent être tracés, assignés aux bons techniciens et résolus avant leurs échéances. BankIT-Track répond à ce besoin avec un système de tickets structuré par rôle, plutôt qu'un suivi informel par e-mail ou tableur.

## Fonctionnalités

- **Quatre espaces par rôle**
  - **Employé** : déclarer un incident et suivre l'avancement de ses demandes
  - **Manager** : superviser l'activité et assigner les dossiers
  - **Technicien** : traiter les dossiers assignés et mettre à jour leur statut
  - **Admin** : administrer les entités via Django Admin
- **Cycle de vie des dossiers** : création, assignation, statuts (ouvert, en cours, résolu, clôturé), historique et recherche
- **Tableaux de bord par rôle** : vue d'ensemble adaptée à chaque profil
- **Alertes automatiques (J-30)** : notifications en amont des échéances pour éviter les retards
- **Reporting** : suivi des incidents et de leurs délais de traitement
- **Authentification** : accès sécurisé par compte utilisateur

## Stack technique

| Couche | Technologies |
| :--- | :--- |
| Backend | Django (architecture MVT), logique métier et gestion des utilisateurs |
| Base de données | MySQL, via l'ORM Django |
| Frontend | Interface web Django (dashboards et formulaires par rôle) |
| Administration | Django Admin |

## Captures d'écran

### Connexion
![Login](Screenshots/login.png)

### Création d'un dossier / incident
![Créer un dossier](Screenshots/create_folder.png)
![Créer un incident](Screenshots/create_incident.png)

### Dashboards
#### Employé
![Dashboard employé](Screenshots/dashboard_employe.png)

#### Manager
![Dashboard manager](Screenshots/dashboard_manager.png)
![Dashboard manager (2)](Screenshots/dashboard_manager2.png)
![Dashboard manager (3)](Screenshots/dashboard_manager3.png)
![Dashboard manager (4)](Screenshots/dashboard_manager4.png)

#### Technicien
![Dashboard technicien](Screenshots/dashboard_technicien.png)

#### Admin
![Dashboard admin](Screenshots/dashboard_admin.png)

## Auteur

**Yassine Zairi** — Master Data & IA, EMSI Casablanca
[GitHub](https://github.com/zairi-yassine) · [yassinezairi242@gmail.com](mailto:yassinezairi242@gmail.com)
