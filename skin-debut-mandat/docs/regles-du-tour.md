# Règles du tour

Le skin **Début de mandat** se joue en une succession de tours structurés.  
Chaque tour représente une période politique durant laquelle le cabinet agit, réagit et subit les conséquences de ses choix.

Le rythme du tour est conçu pour :
- alterner décisions et contraintes
- faire émerger des dynamiques collectives
- produire une narration politique cohérente

---

## Vue d’ensemble d’un tour

Un tour se déroule selon les phases suivantes :

1. Initialisation du tour  
2. Événement mondial  
3. Phase programme  
4. Phase de vote  
5. Perturbations de vote (optionnelle)  
6. Résolution du programme  
7. Fin de tour (bilan et transitions)

Certaines phases peuvent être écourtées ou répétées selon les actions des joueurs.

---

## 1. Initialisation du tour

### Objectifs
- Réinitialiser les ressources des joueurs
- Préparer le tour à venir

### Effets
- L’attention de chaque joueur est remise à zéro
- Les joueurs défaussent leur main et piochent une nouvelle main
- Un message de début de tour est journalisé

Cette phase marque le retour à l’égalité formelle entre les joueurs.

---

## 2. Événement mondial

### Objectifs
- Introduire de l’imprévu
- Modifier le contexte politique global

### Effets
- Un ou plusieurs événements sont piochés
- Les événements peuvent :
  - modifier les axes
  - affecter l’économie
  - redistribuer le capital politique
- Une analyse automatique de l’état du pays est effectuée

Les événements rappellent que le cabinet ne contrôle pas entièrement son agenda.

---

## 3. Phase programme

### Objectifs
- Permettre aux joueurs de proposer des actions
- Construire un programme collectif

### Déroulement
- Chaque joueur peut engager une carte dans le programme
- Les cartes engagées constituent un projet commun
- La phase reste ouverte tant que les joueurs agissent

Il n’y a pas d’automatisation : l’initiative appartient aux joueurs.

---

## 4. Phase de vote

### Objectifs
- Décider de l’adoption ou non du programme

### Conditions
- Seuls les joueurs disposant de capital politique suffisant peuvent voter
- Chaque joueur habilité doit exprimer un vote

### Résultat
- Si le programme est rejeté :
  - il est annulé
  - retour à la phase programme
- S’il est accepté :
  - passage à la phase suivante

Le vote matérialise l’équilibre des forces au sein du cabinet.

---

## 5. Perturbations de vote (optionnelle)

### Objectifs
- Permettre des interventions de dernière minute
- Introduire des manœuvres politiques

### Déroulement
- Certains joueurs peuvent jouer des cartes spécifiques
- Ces cartes peuvent influencer l’issue finale du programme

Cette phase n’est pas toujours déclenchée et dépend des cartes jouées.

---

## 6. Résolution du programme

### Objectifs
- Appliquer concrètement les décisions adoptées

### Déroulement
1. Les cartes du programme sont exécutées dans l’ordre
2. Les effets sur :
   - axes
   - économie
   - capital politique  
   sont appliqués
3. Les auteurs des cartes gagnent du capital politique individuel
4. Le cabinet gagne du capital politique collectif
5. Le programme est vidé

Cette phase est le cœur mécanique du tour.

---

## 7. Fin de tour

### Objectifs
- Évaluer les conséquences globales
- Préparer le tour suivant ou la fin de partie

### Effets
- Calcul du budget :
  - recettes
  - dépenses
  - intérêts
  - solde
- Ajustement de la dette publique
- Analyse politique :
  - évolution des axes
  - missions de l’opposition
  - gains ou pertes de capital
- Vérification des conditions de fin de partie

Un bilan narratif est généré pour synthétiser la situation.

---

## Conditions de fin de partie

La partie peut se terminer si :
- le nombre maximal de tours est atteint
- des conditions politiques spécifiques sont remplies

La fin de partie s’appuie sur :
- les axes
- le capital politique
- la situation économique
- la position de l’opposition

---

## Philosophie du rythme

Le tour est pensé comme :
- une **séquence politique complète**
- un équilibre entre action et réaction
- un moteur de narration

Chaque tour doit laisser une trace lisible dans l’histoire de la partie.

---

## Référence technique

> Logique des phases et transitions :  
> `services/cabinet/skins/debut_mandat/regles.py`
