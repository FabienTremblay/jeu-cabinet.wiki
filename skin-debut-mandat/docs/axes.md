# Axes de gouvernance

Le skin **Début de mandat** repose sur quatre axes structurants.  
Ils représentent les grandes dimensions politiques sur lesquelles les décisions du cabinet ont un impact.

Chaque axe est suivi par un indicateur numérique, positif ou négatif, et influence :
- la perception publique du gouvernement
- les missions de l’opposition
- les conditions de fin de partie

---

## Vue d’ensemble

| Axe | Nom | Rôle principal |
|----|----|----------------|
| social | Cohésion sociale | Stabilité sociale, climat intérieur |
| economique | Performance économique | Activité, croissance, finances |
| environnement | Transition écologique | Écologie, durabilité |
| institutionnel | Confiance institutionnelle | Légitimité, crédibilité des institutions |

---

## Fonctionnement général des axes

- Chaque axe démarre à une **valeur initiale de 0**
- Les valeurs évoluent via :
  - cartes *mesure*
  - événements mondiaux
  - certaines cartes d’influence ou de contre-coup
- Les axes peuvent être **positifs ou négatifs**
- Des seuils définissent des zones critiques ou favorables

### Seuils par défaut

| Zone | Valeur |
|----|-------|
| Zone de crise | ≤ -5 |
| Zone neutre | -4 à +4 |
| Zone d’excellence | ≥ +5 |

Ces seuils sont communs aux quatre axes dans ce skin.

---

## Axe : Cohésion sociale (`social`)

### Description
Mesure l’état du climat social :
- niveau de tension ou de conflictualité
- sentiment d’équité
- acceptation des décisions publiques

### Effets politiques
- Un axe social négatif favorise :
  - mouvements sociaux
  - missions d’opposition axées sur la fracture sociale
- Un axe social positif :
  - stabilise le jeu
  - facilite l’adoption de mesures sensibles

---

## Axe : Performance économique (`economique`)

### Description
Représente la santé économique globale :
- croissance
- emploi
- efficacité de l’action économique

### Effets politiques
- Influence directement :
  - les recettes fiscales
  - la dette et les intérêts
- Un axe économique négatif :
  - renforce l’opposition
  - rend certaines mesures plus risquées
- Un axe économique positif :
  - permet des arbitrages plus ambitieux
  - améliore la perception de compétence

---

## Axe : Transition écologique (`environnement`)

### Description
Traduit l’engagement écologique du gouvernement :
- politiques environnementales
- anticipation des crises climatiques
- cohérence entre économie et écologie

### Effets politiques
- Axe souvent en tension avec l’axe économique
- Un axe environnemental faible :
  - ouvre des missions écologiques à l’opposition
  - aggrave certains événements mondiaux
- Un axe élevé :
  - protège partiellement contre certaines crises
  - renforce la crédibilité à long terme

---

## Axe : Confiance institutionnelle (`institutionnel`)

### Description
Mesure la confiance accordée aux institutions :
- gouvernement
- administration
- processus démocratiques

### Effets politiques
- Axe clé pour :
  - les votes
  - la stabilité du cabinet
- Un axe institutionnel bas :
  - favorise les crises politiques
  - renforce les attaques de l’opposition
- Un axe élevé :
  - fluidifie les procédures
  - améliore la capacité d’action collective

---

## Lecture transversale

Les axes ne sont **pas indépendants** :
- une bonne performance économique peut masquer un déficit social
- une transition écologique brutale peut dégrader le social ou l’économique
- une perte de confiance institutionnelle amplifie tous les autres problèmes

Le jeu repose sur ces **arbitrages permanents**, particulièrement critiques en début de mandat.

---

## Référence technique

> Définition des axes :  
> `services/cabinet/skins/debut_mandat/config.py`
