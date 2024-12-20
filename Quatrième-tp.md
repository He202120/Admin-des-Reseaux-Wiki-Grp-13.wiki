# Active Directory - FSMO   

Labo réalisé par Charlier Martin et Zanmo Wilfried   

## Avant propos   

Ce quatrième laboratoire se concentre sur le service Active Directory et, plus particulièrement, sur les rôles **FSMO** (Flexible Single Master Operations). Il vise à approfondir votre compréhension des rôles critiques dans une infrastructure Active Directory en explorant leurs fonctions, leurs impacts en cas de panne et les étapes nécessaires pour effectuer un transfert sécurisé de ces rôles entre différents contrôleurs de domaine.

Ce laboratoire vous permettra de renforcer vos compétences en gestion d'Active Directory et en résolution de problèmes liés aux rôles FSMO. Vous découvrirez également des stratégies pour minimiser les impacts de la perte de ces rôles dans un environnement organisationnel.

Bonne exploration et apprentissage !     

## 1- Notions clés sur les rôles FSMO
- **Rappel théorique** :
  - Définition des rôles FSMO.  
est une fonction critique assignée à un contrôleur de domaine spécifique dans une infrastructure Active Directory. Ce rôle permet exclusivement à ce contrôleur d’effectuer les modifications nécessaires au schéma master.  
### Contrôleur de schéma
Le **contrôleur de schéma** est responsable des mises à jour du schéma Active Directory. Une fois une modification effectuée, elle est répliquée vers tous les autres contrôleurs de domaine de la forêt. Il n’y a qu’un seul contrôleur de schéma par forêt.

**Exigences** :
- Le rôle est actif uniquement après une réplication entrante correcte du contexte de nommage du schéma.
- Les mises à jour du schéma ne sont effectuées qu’à partir de ce contrôleur.

---

### Maître d’opérations des noms de domaine
Le **maître d’opérations des noms de domaine** gère les modifications de l’espace de noms de domaine, telles que l’ajout ou la suppression de domaines dans la forêt.

**Exigences** :
- Le rôle est actif après une réplication entrante correcte du contexte de nommage de la configuration.
- Les modifications de l’espace de noms ou des références croisées sont effectuées uniquement par ce contrôleur.

---

### Maître RID
Le **maître RID** gère l’attribution des identificateurs relatifs (*Relative IDs* ou RID), nécessaires pour créer des objets de sécurité (comme des utilisateurs ou des groupes) dans le domaine.

**Exigences** :
- Le rôle est actif après une réplication entrante correcte du contexte de nommage du domaine.
- Les contrôleurs de domaine contactent le maître RID pour demander des blocs de RID.

---

### Émulateur PDC
L’**émulateur PDC** remplit plusieurs fonctions critiques :
- Gestion des changements de mot de passe et des verrouillages de comptes.
- Traitement préférentiel des échecs d’authentification.
- Synchronisation de l’heure dans l’entreprise.

Ce rôle garantit la compatibilité avec les anciens systèmes (Windows NT 4.0 ou antérieur).

**Exigences** :
- Le rôle est toujours actif si l’attribut `fSMORoleOwner` pointe vers lui.
- Aucune exigence de réplication entrante n’est nécessaire.

---

### Maître d’infrastructure
Le **maître d’infrastructure** met à jour les références inter-domaines lorsque des objets sont déplacés, renommés ou supprimés dans la forêt.

**Notes importantes** :
- Le maître d’infrastructure ne doit pas être un serveur de catalogue global, sauf si tous les contrôleurs de domaine de la forêt le sont.
- Si la corbeille Active Directory est activée, ce rôle devient inactif, car les mises à jour sont automatiquement gérées par chaque contrôleur de domaine.

**Exigences** :
- Le rôle est actif après une réplication entrante correcte du contexte de nommage du domaine.

---

## 2. Scénarios pratiques : Impact des pannes FSMO
### 2.1. Schema Master
- **Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur de domaine détenant le rôle de Schema Master.
  - Tenter d'ajouter un nouvel attribut au schéma avec ADSI Edit.
- **Questions** :
  - Que constatez-vous ?   
l’opération échoue. Un message d’erreur apparaît, indiquant que le schéma ne peut pas être modifié ou que le contrôleur de domaine requis est inaccessible.
  - Pourquoi les modifications au schéma ne peuvent-elles pas être effectuées ?  
Le rôle de Schema Master est requis pour traiter toutes les mises à jour du schéma dans Active Directory.   
  - Notez les étapes et les résultats observés.   
Les modifications sont bloquées et ne peuvent pas être validées tant que le contrôleur de domaine détenant le rôle de Schema Master n’est pas en ligne ou que le rôle n’est pas transféré.  

### 2.2. Domain Naming Master
- **Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur de domaine détenant le rôle de Domain Naming Master.
  - Tenter d'ajouter un nouveau domaine via "Active Directory Domains and Trusts".
- **Questions** :
  - Que constatez-vous ?  
l’opération échoue. Vous recevez une erreur indiquant que le contrôleur de domaine responsable de la gestion des modifications de l'espace de noms est inaccessible.   
  - Pourquoi la création d’un nouveau domaine échoue ?  
Sans le rôle, il est impossible de vérifier l’unicité et la cohérence de l’espace de noms au sein de la forêt, une étape essentielle avant la création d’un nouveau domaine.
  - Notez les étapes et les résultats observés.   
Aucune modification ou ajout ne peut être effectué.  

### 2.3. RID Master
- **Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur de domaine détenant le rôle de RID Master.
  - Tenter de créer dix nouveaux utilisateurs via "Active Directory Users and Computers".
- **Questions** :
  - Que constatez-vous ?  

  - Pourquoi la création des nouveaux utilisateurs peut-elle échouer ?  
Si le RID Master est indisponible et qu’un contrôleur de domaine a épuisé son pool de RID, il ne peut plus créer de nouveaux objets nécessitant un SID, comme les utilisateurs.   
  - Notez les étapes et les résultats observés.    
Une fois que le pool de RID du contrôleur de domaine s’épuise, la création des utilisateurs échoue.

### 2.4. PDC Emulator
- **Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur de domaine détenant le rôle de PDC Emulator.
  - Essayer de changer le mot de passe d’un utilisateur et vérifier la propagation.
- **Questions** :
  - Que constatez-vous ?
  - Pourquoi les changements de mot de passe peuvent-ils échouer ?
  - Notez les étapes et les résultats observés.

### 2.5. Infrastructure Master
- **Scénario** : Simulation de panne.
- **Actions** :
  - Éteindre le contrôleur de domaine détenant le rôle d'Infrastructure Master.
  - Déplacer un objet (utilisateur) entre deux domaines différents.
  - Vérifier les références avec ADSI Edit.
- **Questions** :
  - Que constatez-vous ?
  - Pourquoi les références aux objets déplacés peuvent-elles ne pas être mises à jour ?
  - Notez les étapes et les résultats observés.

---

## 3. Transfert et gestion des rôles FSMO
- **Procédure de basculement** d’un rôle FSMO :
  - Méthode via les outils Active Directory.
  - Méthode via PowerShell.
- **Exercices pratiques** :
  - Sélection de deux rôles FSMO à basculer.
  - Documentation des étapes nécessaires.

---

## 4. Analyse et synthèse des observations
- Synthèse des impacts de la panne de chaque rôle FSMO.
- Explication des raisons des échecs observés lors des simulations.
- Importance des dépendances entre rôles et composants.

---

## 5. Stratégies de continuité et de résilience
- **Pratiques recommandées** :
  - Réplication et sauvegarde des contrôleurs de domaine.
  - Surveillance proactive des rôles FSMO.
- **Stratégies de haute disponibilité** pour les rôles FSMO.

---

## 6. Délivrables
- **Documentation sur le wiki GitHub** :
  - Étapes détaillées pour chaque exercice.
  - Observations et réponses aux questions.
- **Procédure standardisée** pour le transfert des rôles FSMO.
- **Synthèse** des stratégies de résilience et recommandations.

---
