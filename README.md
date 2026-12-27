# Application de Gestion des Stages (PAE)

Application web d'entreprise permettant de gérer et suivre les démarches de recherche de stage des étudiants ainsi que les relations avec les entreprises partenaires.

Développée en équipe dans le cadre du cours de **Projet d'Application d'Entreprise (PAE)**, cette application met l'accent sur une architecture backend robuste, la sécurité, la gestion des transactions et la qualité du code.

---

## Fonctionnalités principales

* **Authentification & Sécurité :** Inscription, connexion sécurisée par jetons **JWT** et hashage des mots de passe avec **BCrypt**.
* **Gestion des rôles :** Accès différenciés selon le profil utilisateur (étudiant, professeur, administratif).
* **Suivi des contacts entreprises :** Création et mise à jour de l'état des démarches de stage (initié, pris, accepté, refusé, suspendu, non suivi).
* **Gestion des entreprises & stages :** Enregistrement des entreprises, des responsables de stage, des sujets et suivi global par année académique.
* **Tableau de bord & Statistiques :** Visualisation de l'avancement des étudiants dans leur recherche de stage.

---

## Stack Technique

### Backend
* **Langage :** Java 17
* **API REST :** Jersey 3.1.5 (JAX-RS) sur serveur embarqué Grizzly2 HTTP
* **Injection de dépendances :** HK2 (`jersey-hk2`)
* **Sérialisation JSON :** Jackson
* **Base de données :** PostgreSQL avec pool de connexions Apache Commons DBCP2
* **Sécurité :** Auth0 `java-jwt` & `jBCrypt`
* **Logging :** Log4j 2

### Qualité logicielle & Tests
* **Tests unitaires & Mocking :** JUnit 5 & Mockito
* **Couverture de code :** JaCoCo
* **Analyse statique :** Checkstyle (Google Style) & PMD
* **Gestion de projet :** Maven

### Frontend
* **Technologies :** JavaScript / HTML / CSS *(à adapter selon ta stack : React, Webpack, etc.)*

---

## Architecture

Le backend suit une architecture en couches découplées avec injection de dépendances :
* **API / Resources :** Exposition des endpoints REST et validation des requêtes HTTP.
* **Domain / UCC (Use Case Controllers) :** Logique métier et gestion des transactions.
* **DAL / DAO :** Accès aux données PostgreSQL via JDBC et pool de connexions DBCP2.

---

## Installation et lancement en local

### Prérequis
* **Java 17** (JDK)
* **Maven 3.8+**
* **PostgreSQL**
* **Node.js & npm** (pour le frontend)

### 1. Cloner le dépôt
```bash
git clone [https://github.com/RayaneB02/conception_application_entreprise.git](https://github.com/RayaneB02/conception_application_entreprise.git)
cd conception_application_entreprise
