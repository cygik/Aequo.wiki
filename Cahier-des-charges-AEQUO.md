# Projet **AEQUO** — MVP de Finance Solidaire Décentralisée

***

## 1. Présentation générale
### 1.1 Contexte

Æquo est une application décentralisée dont la finalité est d’associer finance décentralisée (DeFi) et engagement social.
Le projet explore un modèle où un utilisateur peut déposer des actifs numériques, générer un rendement, et en redistribuer automatiquement une part à une association bénéficiaire.

Ce cahier des charges définit le périmètre fonctionnel du MVP, conçu pour répondre strictement aux exigences de la compétence C1 de la certification RS6515.

### 1.2 Objectif général

Mettre en place une application décentralisée simple et transparente permettant :

* le dépôt d’un actif numérique,
* l’affectation du dépôt à une association préenregistrée,
* la génération d’un rendement simulé,
* la redistribution automatique d’une part de ce rendement,
* la possibilité de retrait du capital à tout moment.

### 1.3 Objectifs spécifiques

* Proposer un parcours utilisateur clair et minimal.
* Assurer une transparence totale des opérations.
* Garantir la traçabilité des dépôts, reversements et retraits.
* Limiter volontairement le périmètre pour respecter un délai réaliste de 30 jours.

## 2. Périmètre fonctionnel
### 2.1 Fonctions incluses dans le MVP

Les fonctionnalités ci-dessous constituent le périmètre strict du MVP soutenable.

**A. Gestion des associations**

* Chargement d’une liste d’associations depuis un fichier JSON.
* Consultation d’une fiche synthétique par association.
* Sélection d’une association lors d’un dépôt.

**B. Dépôt d’actifs**

* Dépôt d’un token ERC-20 unique.
* Vérification du montant.
* Association du dépôt à une association choisie.
* Historisation via évènements on-chain.

**C. Rendement (simulation MVP)**

Contrairement au document DEFI initial, aucun rendement réel complexe n’est intégré.
Le MVP simule :
* un taux fixe configuré dans `config.json`,
* une génération régulière de rendements,
* une redistribution automatique de la part destinée à l’association.

**D. Reversement automatique**

* Calcul proportionnel simple.
* Reversement simulé vers l’association.
* Historique consultable.

**E. Retrait**

* Consultation du solde utilisateur.
* Retrait total ou partiel.
* Historisation on-chain.

**F. Interface utilisateur**

* Connexion via portefeuille compatible.
* Parcours minimal : Accueil → Dépôt → Associations → Retrait → Dashboard.
* Visualisation des opérations passées et de l’impact généré.

### 2.2 Fonctions volontairement exclues

* Certaines fonctionnalités présentes dans le document Notes Projet DEFI sont exclues du MVP car :
* non nécessaires à la validation RS6515,
* trop complexes pour un délai de 30 jours,
* non compatibles avec les contraintes pédagogiques.
* Ces éléments ne doivent pas être développés dans le cadre du MVP :

_**Éléments hors périmètre**_ :

* KYC / KY
* IBAN, on-ramp, off-ramp
* Rendement réel (Aave, Compound, etc.)
* Panier multi-stratégies
* Gouvernance / votes
* Système de campagne ou liste d’attente projet
* NFT fiscal
* Audit cryptographique ou transmission de justificatifs
* Slippage, délai de carence, performance réelle
* Reporting avancé des associations
* Multi-chain
* Segmentation fiscale ou GDPR avancée

## 3. Modalités de réalisation
### 3.1 Approche méthodologique

La réalisation suivra une démarche incrémentale :

* Conception fonctionnelle : périmètre, données, interactions.
* Développement du smart contract : dépôts, reversements, retraits.
* Développement du frontend : parcours minimal et dashboard.
* Intégration des fichiers de données (config.json, associations.json).
* Tests fonctionnels et scénarios utilisateur.
* Préparation de la démonstration finale.

### 3.2 Principes directeurs

* Transparence : toutes les opérations doivent être consultables.
* Traçabilité : utilisation systématique d’événements on-chain.
* Simplicité : aucune fonctionnalité superflue.
* Cohérence : logique claire, flux stabilisés.
* Neutralité technique (C1) : aucune discussion sur la technologie ou l’implémentation.

### 3.3 Données nécessaires

* `associations.json`
* Liste minimale d’associations disponibles.
* Informations descriptives.
* `config.json`
* Taux de rendement simulé.
* Fraction attribuée à l’association.

**Paramètres utilisés par le MVP.**

## 4. Fonctionnalités détaillées
### 4.1 Gestion des associations

* Liste statique, maintenue dans un fichier JSON.
* Sélection obligatoire au dépôt.
* Affichage dans le dashboard de l’utilisateur.

### 4.2 Dépôt

* Saisie du montant.
* Validation métier.
* Appel au smart contract.
* Traçabilité via un événement Deposit.

### 4.3 Rendement simplifié

* Simulation d’un rendement fixe.
* Attribution d’une fraction à l’association.
* Historique lisible (ex. liste d’événements RewardDistributed).

### 4.4 Reversement automatique

* Calcul simple, automatique.
* Enregistrement d’un reversement.
* Historique consultable dans l’interface.

### 4.5 Retrait

* Consultation du solde disponible.
* Retrait partiel ou total.
* Trace via événement Withdraw.

### 4.6 Interface utilisateur

* Connexion wallet → État du compte.
* Page Dépôt (montant + association).
* Page Associations.
* Page Retrait.
* Dashboard regroupant :
* dépôt total,
* reversements cumulés,
* historique horodaté.