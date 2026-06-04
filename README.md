# CSA ServiceNow — Quiz Platform

Plateforme d'entraînement à la certification **ServiceNow Certified System Administrator (CSA)**.  
Application 100 % statique (HTML/CSS/JS), aucun serveur requis, fonctionne directement dans le navigateur.

---

## Contenu

- **692 questions** réparties sur **12 séries**
- Questions à choix unique et à choix multiples
- Historique des scores persistant (localStorage)
- Bibliothèque consultable de toutes les questions

---

## Démarrage rapide

Ouvre simplement `index.html` dans un navigateur — ou héberge les fichiers sur n'importe quel serveur statique.

---

## Fonctionnement pas à pas

### 1. Écran d'accueil — Configuration

C'est le premier écran que tu vois. Il te permet de configurer ta session avant de commencer.

#### Sélection des séries
Une rangée de chips cliquables liste toutes les séries disponibles :

| Série | Contenu |
|---|---|
| QUIZZ 1 | Questions fondamentales (navigation, forms, listes) |
| QUIZZ 2 | Modules ITSM, Incident, Change |
| QUIZZ 3 | Flow Designer, Workflow, notifications |
| QUIZZ CLAUDE 1 | Questions générées et vérifiées |
| QUIZZ IND 1–7 | Séries indépendantes thématiques |
| PRACTICE 1 | Questions style examen blanc |

Tu peux sélectionner **une ou plusieurs séries** en même temps. Le compteur de questions disponibles se met à jour automatiquement.

#### Nombre de questions
Entre le nombre de questions souhaitées (entre 1 et le total disponible dans les séries sélectionnées). Les questions sont **tirées aléatoirement** depuis le pool sélectionné à chaque nouvelle session.

#### Options

| Option | Description |
|---|---|
| **Feedback immédiat** | Activé par défaut. Affiche si ta réponse est correcte ou non dès que tu valides, avant de passer à la suivante. Si désactivé, tu avances question par question sans savoir le résultat avant la fin. |
| **Minuteur par question** | Désactivé par défaut. Active un compte à rebours de **30 secondes** par question. Si le temps expire, la question est comptée comme incorrecte. |

#### Boutons
- **Commencer →** — Lance le quiz avec la configuration choisie
- **Bibliothèque** — Accède à la bibliothèque de toutes les questions (sans jouer)

#### Historique des scores
En bas de l'écran, les **sessions précédentes** sont affichées avec :
- La date et l'heure
- Les séries jouées et le nombre de questions
- Le score en pourcentage (vert ≥ 80 %, orange ≥ 60 %, rouge < 60 %)
- En cliquant sur une entrée : le détail question par question (correctes en vert, incorrectes en rouge avec la bonne réponse)

Le bouton **Effacer** supprime tout l'historique.

---

### 2. Écran de quiz — Session en cours

#### Barre latérale (sidebar)
À gauche, une colonne liste toutes les questions de la session en cours. Elle indique :
- Le numéro de la question
- Un extrait du texte
- Son statut : **en attente** (gris), **correcte** (vert), **incorrecte** (rouge)

La question active est mise en évidence en bleu.

#### Barre supérieure
En haut de l'écran, en permanence :
- **Badge de mode** — affiche "Mode Entraînement"
- **Compteur** — ex. `5 / 20`
- **Barre de progression** — se remplit au fil des questions
- **Score en direct** — ex. `3 ✓` (nombre de bonnes réponses)
- **Minuteur** — visible en rouge si l'option est activée
- **Quitter ✕** — interrompt la session et revient à l'accueil

#### Carte de question
Chaque question affiche :
- Le **badge de série** (ex. "QUIZZ IND 3")
- Le **texte de la question**
- Une **indication** si la question attend plusieurs réponses, ex. *"Sélectionne 3 réponses"*
- La **liste des options** cliquables

**Questions à choix unique** — indicateur rond (radio), une seule sélection possible.  
**Questions à choix multiple** — indicateur carré (checkbox), tu dois sélectionner exactement le nombre indiqué.

#### Valider une réponse
Clique sur **Valider** après avoir sélectionné ta réponse.

- **Avec feedback immédiat activé** : une bannière s'affiche en vert ("Correct !") ou en rouge ("Incorrect"), et les options se colorent pour montrer ce qui était juste et ce que tu avais sélectionné. Tu passes ensuite à la suivante.
- **Sans feedback** : la question suivante s'affiche directement, les résultats ne s'affichent qu'en fin de session.

#### Navigation
- **← Précédente** — revient à la question précédente (disponible à partir de la 2e)
- **Valider / Suivante →** — valide la réponse courante, puis avance

---

### 3. Écran de résultats

À la fin de la session, un récapitulatif complet s'affiche :

- **Cercle de score** coloré selon la performance :
  - Vert — score ≥ 80 %
  - Orange — score entre 60 % et 79 %
  - Rouge — score < 60 %
- **Statistiques** : nombre de bonnes réponses, mauvaises réponses, total
- **Message** adapté au score obtenu

Deux boutons :
- **Revoir les réponses** — affiche le détail de toutes les questions
- **Nouveau quiz** — retourne à l'écran de configuration

Le score est **automatiquement sauvegardé** dans l'historique.

---

### 4. Écran de révision

Accessible depuis les résultats, il liste toutes les questions de la session :
- Badge vert (✓) ou rouge (✗) pour chaque question
- Texte de la question
- Toutes les options, avec :
  - En **vert** : la bonne réponse
  - En **rouge** : ta mauvaise sélection (si applicable)

Bouton **← Retour aux résultats** pour revenir au récapitulatif.

---

### 5. Bibliothèque

Accessible depuis l'accueil, elle donne accès à **l'ensemble des 692 questions** sans jouer.

#### Recherche
Une barre de recherche filtre les questions en temps réel par mot-clé (dans le texte de la question ou dans les réponses).

#### Filtres
- **Série** — chips cliquables pour filtrer par quiz (QUIZZ 1, QUIZZ IND 3, etc.)
- **Thème** — filtre par domaine ServiceNow (ex. *Service Catalog*, *CMDB*, *Flow Designer*...)

Les filtres sont cumulables : tu peux sélectionner plusieurs séries et plusieurs thèmes simultanément.

#### Affichage des réponses
- Par défaut, les bonnes réponses sont **visibles** (surlignées en vert)
- Bouton **Masquer les réponses** pour les cacher et tester ta mémoire en mode lecture

#### Carte de question
Chaque question affiche :
- Le badge de série et le thème
- Le type (choix unique / choix multiple)
- Le texte de la question
- Toutes les options (la ou les correctes en vert si affichage activé)
- Un bouton **Révéler** individuel si les réponses sont masquées globalement

#### Modal de détail
Cliquer sur une carte ouvre une fenêtre modale avec la question en plein détail, les options et la possibilité de masquer/afficher les réponses indépendamment.

---

## Structure des fichiers

```
index.html              Application principale (quiz + bibliothèque)
practice.html           Version alternative (pratique libre)
pratice_interactive.html Version interactive
practice_1.json         Données quiz Practice 1
quizz_ind1.json         Données QUIZZ IND 1
quizz_ind2.json         Données QUIZZ IND 2
quizz_ind3.json         Données QUIZZ IND 3
quizz_ind4.json         Données QUIZZ IND 4
quizz_ind5.json         Données QUIZZ IND 5
quizz_ind6.json         Données QUIZZ IND 6
quizz_ind7.json         Données QUIZZ IND 7
quizz_claude_1.json     Données QUIZZ CLAUDE 1
quizz_examen_pdf.json   Données issues d'un examen PDF
quizz_examen_pdf_2.json Questions inédites extraites du PDF
```

> Les questions de toutes les séries sont embarquées directement dans `index.html` (tableau `ALL_QUESTIONS`). Les fichiers JSON sont des sources de référence.

---

## Données persistantes

Aucun compte, aucun serveur. Tout est stocké localement dans le **localStorage** du navigateur :
- Historique des sessions (scores, détail par question)

Vider le localStorage ou utiliser la navigation privée repart d'un état vierge.
