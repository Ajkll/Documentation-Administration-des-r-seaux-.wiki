# Étude Active Directory - FSMO

## Réalisé par Jacobs Alexis et Abraham Louis

---

## Introduction
Ce laboratoire explore les rôles FSMO (Flexible Single Master Operations) dans une infrastructure Active Directory. Vous approfondirez votre compréhension des rôles critiques, découvrirez leur fonctionnement, leur impact en cas de défaillance, et les étapes nécessaires pour effectuer un transfert sécurisé entre contrôleurs de domaine.

Ce module vise à renforcer vos compétences en gestion d'Active Directory et résolution de problèmes FSMO, tout en explorant des stratégies pour réduire les impacts organisationnels d'une perte de rôle.

Bonne exploration et apprentissage !

---

## 1. Rôles FSMO : Concepts clés

### Définitions
**Rôles FSMO** : Responsabilités attribuées à des contrôleurs de domaine spécifiques dans Active Directory pour garantir certaines fonctions critiques.

### Contrôleur de schéma
- **Rôle** : Responsable des modifications du schéma Active Directory, répliquées à tous les contrôleurs de la forêt.
- **Conditions** :
  - Réplication entrante correcte du contexte de nommage du schéma.
  - Mises à jour effectuées uniquement depuis ce contrôleur.

### Maître d'opérations des noms de domaine
- **Rôle** : Gère les modifications de l'espace de noms de domaine (ajout/suppression de domaines).
- **Conditions** :
  - Réplication entrante correcte du contexte de nommage de la configuration.
  - Modifications de l'espace de noms effectuées uniquement par ce contrôleur.

### Maître RID
- **Rôle** : Gère l'attribution des Relative IDs (RID) nécessaires pour créer des objets de sécurité.
- **Conditions** :
  - Réplication entrante correcte du contexte de nommage du domaine.
  - Attribution de blocs de RID aux contrôleurs de domaine.

### Émulateur PDC
- **Rôle** :
  - Gère les changements de mot de passe et les verrouillages de comptes.
  - Traite les échecs d'authentification et synchronise l'heure.
- **Conditions** :
  - Toujours actif si l'attribut `fSMORoleOwner` pointe vers lui.

### Maître d'infrastructure
- **Rôle** : Met à jour les références inter-domaines lors de déplacements, renommages ou suppressions d'objets.
- **Notes importantes** :
  - Ne doit pas être un serveur de catalogue global, sauf si tous les contrôleurs le sont.
  - Devient inactif si la corbeille Active Directory est activée.
- **Conditions** :
  - Réplication entrante correcte du contexte de nommage du domaine.

---

## 2. Scénarios pratiques : Impact des pannes FSMO

### 2.1. Schema Master
**Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur détenant ce rôle.
  - Tenter d'ajouter un attribut au schéma via ADSI Edit.
- **Questions** :
  - **Constat** : Échec de l'opération, message d'erreur indiquant une impossibilité de modification.
  - **Raison** : Le rôle de Schema Master est requis pour toutes les mises à jour du schéma.
  - **Observations** : Modifications bloquées tant que le rôle n'est pas restauré ou transféré.

### 2.2. Domain Naming Master
**Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur détenant ce rôle.
  - Tenter d'ajouter un nouveau domaine.
- **Questions** :
  - **Constat** : Échec, erreur indiquant l'indisponibilité du contrôleur de domaine.
  - **Raison** : Ce rôle garantit l'unicité et la cohérence de l'espace de noms.
  - **Observations** : Aucun ajout ou modification possible.

### 2.3. RID Master
**Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur détenant ce rôle.
  - Tenter de créer dix utilisateurs.
- **Questions** :
  - **Constat** : Échec après épuisement du pool de RID.
  - **Raison** : Les contrôleurs sans pool RID ne peuvent plus créer de nouveaux objets de sécurité.

### 2.4. PDC Emulator
**Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur détenant ce rôle.
  - Changer un mot de passe utilisateur et vérifier sa propagation.
- **Questions** :
  - **Constat** : Propagation retardée ou échec.
  - **Raison** : Ce rôle gère les changements de mot de passe.

### 2.5. Infrastructure Master
**Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur détenant ce rôle.
  - Déplacer un objet entre deux domaines et vérifier les références.
- **Questions** :
  - **Constat** : Mises à jour des références non effectuées.
  - **Raison** : Ce rôle met à jour les références inter-domaines.

---

## 3. Transfert et gestion des rôles FSMO

### Procédures
1. **Via les outils Active Directory**.
2. **Via PowerShell**.

### Exercices pratiques
- Sélectionnez deux rôles FSMO et documentez les étapes pour effectuer leur transfert.

---

## 4. Analyse et synthèse des observations

- **Impacts de la panne de chaque rôle FSMO** : Résumé des échecs et de leurs raisons.
- **Dépendances critiques** : Importance des relations entre rôles et composants.

---

## 5. Stratégies de continuité et de résilience

### Bonnes pratiques
- Réplication et sauvegarde régulières des contrôleurs de domaine.
- Surveillance proactive des rôles FSMO.
- Mise en œuvre de stratégies de haute disponibilité.

---

## 6. Délivrables
- Documentation détaillée sur GitHub :
  - Étapes pour chaque exercice.
  - Observations et réponses aux questions.
  - Procédure de transfert des rôles FSMO.
  - Synthèse des stratégies de résilience et recommandations.
