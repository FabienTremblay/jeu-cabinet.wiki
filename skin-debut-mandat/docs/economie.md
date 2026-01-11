# Économie et budget

Le skin **Début de mandat** intègre une économie volontairement simple mais structurante.  
Elle sert à produire des **contraintes crédibles**, sans noyer le joueur dans la micro-gestion.

L’économie influence :
- les axes politiques
- la dette et les intérêts
- la narration de fin de tour
- le capital politique du cabinet et de l’opposition

---

## Vue d’ensemble

Le modèle économique repose sur quatre composantes :
1. **Recettes**
2. **Dépenses**
3. **Dette publique**
4. **Intérêts de la dette**

Chaque tour se conclut par un **bilan budgétaire**.

---

## Recettes

Les recettes représentent les ressources de l’État.  
Elles sont regroupées par grands types de prélèvements.

### Principales recettes

| Source | Description | Effets politiques |
|------|------------|------------------|
| Impôt sur les particuliers | Fiscalité des ménages | Sensible socialement |
| Impôt sur les entreprises | Fiscalité économique | Sensible économiquement |
| Taxe carbone | Fiscalité environnementale | Tension écologie / économie |

### Caractéristiques
- Les recettes peuvent être modifiées par :
  - des mesures fiscales
  - des événements mondiaux
- Certaines recettes influencent directement les axes :
  - confiance institutionnelle
  - performance économique
  - transition écologique

---

## Dépenses

Les dépenses représentent l’action concrète de l’État.

### Principaux postes

| Poste | Description | Effets dominants |
|-----|------------|----------------|
| Santé | Système de soins, hôpitaux | Social |
| Éducation | Formation, recherche | Social / Économique |
| Défense | Sécurité, armée | Institutionnel |
| Infrastructures | Investissements publics | Économique |
| Administration | Fonctionnement de l’État | Institutionnel |

### Caractéristiques
- Augmenter une dépense :
  - améliore généralement un axe
  - augmente le déficit si non compensé
- Réduire une dépense :
  - améliore le solde
  - dégrade souvent un axe

---

## Efficience des dépenses

Certains postes disposent d’un **coefficient d’efficience**.

### Principe
- L’efficience représente la qualité d’exécution de la dépense
- Une dépense inefficiente coûte plus cher politiquement
- Une dépense efficiente produit de meilleurs effets à coût égal

L’efficience est **structurelle** :
- elle ne varie pas fréquemment
- elle représente l’état de l’appareil public en début de mandat

---

## Dette publique

La dette représente l’accumulation des déficits passés.

### Fonctionnement
- Un déficit augmente la dette
- Un excédent réduit la dette
- Certaines cartes modifient la dette directement

La dette n’est pas immédiatement punitive, mais :
- elle génère des intérêts
- elle ouvre des angles d’attaque à l’opposition
- elle limite les marges de manœuvre futures

---

## Intérêts de la dette

Chaque tour, la dette génère des **intérêts** calculés automatiquement.

### Effets
- Les intérêts sont une **dépense incompressible**
- Plus la dette est élevée, plus les intérêts pèsent
- Une part excessive d’intérêts :
  - fragilise le cabinet
  - alimente des missions spécifiques de l’opposition

---

## Solde budgétaire

À la fin de chaque tour, le jeu calcule :

```text
Solde = Recettes – Dépenses – Intérêts
```

## Interprétation

- Solde positif → excédent
- Solde négatif → déficit

Un changement de signe du solde (déficit → excédent ou inversement) a un **impact politique direct**.

---

## Lecture politique du budget

Le budget n’est pas jugé uniquement sur ses chiffres.

Exemples :

- Un excédent sans amélioration des axes peut être attaqué
- Un déficit assumé mais cohérent peut être politiquement défendable
- Une dette stable malgré un excédent soulève des questions

Le jeu privilégie une **lecture narrative et politique du budget**, plutôt qu’un simple score comptable.

---

## Rôle de l’opposition

L’opposition analyse :

- l’évolution de la dette
- le poids des intérêts
- la cohérence entre discours et chiffres

Certaines missions d’opposition sont déclenchées par :

- une charge d’intérêts excessive
- un excédent jugé mal utilisé
- une dégradation continue du solde

---

## Philosophie du modèle

L’économie du skin **Début de mandat** est conçue pour :

- forcer des arbitrages visibles
- rendre chaque mesure coûteuse
- éviter les stratégies dominantes simples

Il n’existe pas de “bonne” politique économique universelle :
chaque choix crée des gagnants, des perdants… et des angles d’attaque.

## Référence technique

Implémentation économique :
services/cabinet/skins/debut_mandat/config.py
services/cabinet/skins/debut_mandat/regles.py
