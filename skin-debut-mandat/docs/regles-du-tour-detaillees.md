# Détail des sous-phases d’un tour

Cette section décrit précisément le fonctionnement de chaque sous-phase du tour,
tel qu’implémenté dans le moteur du skin **Début de mandat**.

Elle vise à expliquer :
- ce que fait le moteur
- ce que peuvent faire les joueurs
- quand et pourquoi on change de sous-phase

---

## 1. Initialisation du tour (`init_tour`)

### Rôle
Préparer un nouveau tour sur des bases communes.

### Ce que fait le moteur
- Réinitialise l’**attention** de tous les joueurs
- Défausse la main de chaque joueur
- Distribue une **nouvelle main** (taille définie par la configuration)
- Journalise le début du tour

### Ce que font les joueurs
👉 Rien.  
C’est une phase **entièrement automatique**.

### Transition
À la fin de cette sous-phase, le moteur enchaîne immédiatement vers :
**Événement mondial**.

---

## 2. Événement mondial (`EVENEMENT_MONDIAL`)

### Rôle
Introduire un contexte extérieur avant toute décision politique.

### Ce que fait le moteur
- Pioche **2 événements mondiaux**
- Fait piocher des cartes à chaque joueur
- Analyse l’état global du pays :
  - axes
  - budget
  - dette
  - situation politique
- Met à jour :
  - les missions de l’opposition
  - le capital politique (cabinet / opposition)
- Réinitialise le programme législatif

### Ce que font les joueurs
👉 Rien directement.  
Ils **subissent** le contexte et prennent connaissance de la situation.

### Transition
Le moteur passe automatiquement à la **phase programme**.

---

## 3. Phase programme (`PHASE_PROGRAMME`)

### Rôle
Construire collectivement un programme politique pour le tour.

### Ce que fait le moteur
- Ouvre une attente de type **ENGAGER_CARTE**
- Autorise chaque joueur à :
  - engager une carte dans le programme
  - retirer une carte déjà engagée
- Ne déclenche aucune automatisation

### Ce que font les joueurs
- Engagent des cartes de leur main (principalement des **mesures**)
- Consomment :
  - de l’attention
  - parfois du capital politique
- Peuvent s’arrêter quand ils le souhaitent

Chaque joueur termine explicitement sa participation.

### Point clé
👉 **Aucune limite stricte** au nombre de cartes engagées,  
seules les ressources limitent l’action.

### Transition
Quand tous les joueurs ont confirmé :
→ ouverture de la **phase de vote**.

---

## 4. Phase de vote (`PHASE_VOTE`)

### Rôle
Décider si le programme est adopté ou rejeté.

### Ce que fait le moteur
- Vérifie quels joueurs ont le **droit de vote**
  - seuls ceux avec du capital politique > 0 peuvent voter
- Ouvre une attente de type **VOTE**
- Enregistre les votes :
  - pour
  - contre
  - abstention

### Ce que font les joueurs
- Chaque joueur habilité **doit voter**
- Le vote est obligatoire pour clore la phase

### Verdict
- Si le programme est **rejeté** :
  - il est annulé
  - retour à la phase programme
- Si le programme est **adopté** :
  - passage à la phase suivante

> Cas particulier :  
> en cas de blocage, le premier ministre peut forcer l’adoption.

---

## 5. Perturbations de vote (`PHASE_PERTURBATION_VOTE`)

### Rôle
Permettre des interventions politiques de dernière minute.

### Ce que fait le moteur
- Ouvre une attente **PERTURBATION_VOTE**
- Aucune automatisation par défaut

### Ce que font les joueurs
- Peuvent jouer des cartes spéciales (si disponibles)
- Ou simplement confirmer qu’ils n’agissent pas

👉 Dans la version actuelle du skin,  
cette phase sert surtout de **point d’extension futur**.

### Transition
Après confirmation de tous :
→ résolution du programme.

---

## 6. Résolution du programme (`PHASE_RESOLUTION`)

### Rôle
Appliquer concrètement les décisions adoptées.

### Ce que fait le moteur
1. Exécute chaque carte du programme dans l’ordre
2. Applique leurs effets :
   - axes
   - économie
   - capital politique
3. Attribue le capital politique individuel :
   - +1 par carte jouée par un joueur
4. Attribue le capital politique collectif :
   - +1 par carte au total
5. Vide le programme
6. Journalise une synthèse

### Ce que font les joueurs
👉 Rien.  
C’est la **phase d’impact**.

### Transition
Une fois la résolution terminée :
→ fin de tour.

---

## 7. Fin de tour (`FIN_TOUR`)

### Rôle
Clôturer le tour et évaluer ses conséquences.

### Ce que fait le moteur
- Calcule le budget :
  - recettes
  - dépenses
  - intérêts
  - solde
- Applique la variation de dette
- Génère un bilan budgétaire détaillé
- Produit :
  - une lecture neutre (institut)
  - une lecture politique (opposition)
- Vérifie les conditions de fin de partie

### Ce que font les joueurs
👉 Rien directement.  
Ils **analysent** la situation en vue du tour suivant.

### Transition
- Si la partie continue :
  → nouveau tour (`init_tour`)
- Sinon :
  → fin de mandat

---

## Lecture d’ensemble

Un tour complet suit toujours cette logique :

> **Contexte → Décision → Légitimation → Impact → Bilan**

Le cœur du jeu ne réside pas dans la rapidité,
mais dans la **compréhension des enchaînements** et de leurs conséquences politiques.
