# Projet Æquo — Application Décentralisée de Finance Solidaire

***

## 1. Objectifs du projet

### 1.1 Objectif général

Le projet Æquo a pour objectif de concevoir une application décentralisée permettant à des utilisateurs de déposer des actifs numériques dans un système de liquidité, tout en redistribuant automatiquement une partie des gains générés à des associations préalablement enregistrées.

L’application doit permettre d’associer un mécanisme DeFi à un impact social tangible.

### 1.2 Objectifs spécifiques
	•	Permettre à un utilisateur de déposer un actif numérique dans un environnement transparent et traçable.
	•	Associer chaque dépôt à une association choisie parmi une liste prédéfinie.
	•	Automatiser la redistribution d’une part des rendements générés.
	•	Permettre à l’utilisateur de retirer son capital librement.
	•	Mettre à disposition une interface claire permettant de suivre l’ensemble des opérations liées au dépôt, au rendement et au retrait.

***

## 2. Modalités de réalisation

### 2.1 Approche générale

Le développement de l’application s’appuie sur une organisation modulaire avec une séparation claire des rôles :
	•	Un module dédié à la gestion des associations.
	•	Un module dédié aux dépôts, à l’allocation du rendement et aux reversements.
	•	Un module dédié à l’interface utilisateur permettant l’interaction avec la DApp.

L’ensemble sera réalisé de manière incrémentale afin de valider chaque bloc fonctionnel avant de passer au suivant.

### 2.2 Principes directeurs
	•	Transparence : les opérations importantes doivent être consultables.
	•	Traçabilité : chaque dépôt, reversement et retrait doit laisser une preuve consultable.
	•	Simplicité : le parcours utilisateur doit être fluide et compréhensible.
	•	Cohérence : chaque étape fonctionnelle doit s’inscrire dans une logique globale claire.

### 2.3 Étapes de réalisation
	1.	Définition du cadre fonctionnel.
	2.	Mise en place du module de gestion des associations.
	3.	Mise en place du module de dépôt.
	4.	Mise en place du module de génération et de redistribution du rendement.
	5.	Mise en place du module de retrait.
	6.	Conception et réalisation du tableau de bord utilisateur.
	7.	Intégration et cohérence de l’ensemble du flux.
	8.	Préparation des supports de démonstration.

***

## 3. Fonctionnalités attendues

### 3.1 Gestion des associations
	•	Enregistrement d’une association (via un rôle administrateur).
	•	Consultation de la liste des associations enregistrées.
	•	Sélection d’une association au moment du dépôt.

### 3.2 Dépôt d’actifs
	•	Dépôt d’un actif numérique par l’utilisateur.
	•	Vérification du montant déposé.
	•	Association du dépôt à l’association choisie.
	•	Enregistrement du montant et du contexte du dépôt.
	•	Notification de réussite ou d’échec du dépôt.

### 3.3 Rendement et redistribution
	•	Définition d’une méthode pour déterminer la part du rendement généré.
	•	Calcul de la portion destinée à l’association.
	•	Reversement automatique de cette portion.
	•	Conservation d’un historique des reversements.

### 3.4 Retrait du capital
	•	Affichage du solde disponible pour l’utilisateur.
	•	Retrait total ou partiel du capital déposé.
	•	Vérification du montant retiré.
	•	Notification du succès ou échec du retrait.

### 3.5 Interface utilisateur
	•	Connexion d’un portefeuille numérique.
	•	Accès à des pages dédiées : accueil, dépôt, associations, retrait, tableau de bord.
	•	Affichage des dépôts, reversements et retraits réalisés.
	•	Indication claire des états de réussite, d’échec ou d’erreur.