# Workflow d'apprentissage hybride IA

Methode pour progresser en tant que developpeur tout en exploitant la puissance de l'IA.

**Profil** : Python / FastAPI, niveau debutant+ visant intermediaire.
**Outils** : Zed (editeur principal, autocompletion IA) + OpenCode (agent IA, mode mentor).

---

## Principe fondamental

> L'IA accelere l'execution, jamais la reflexion.
> Si je ne comprends pas ce que je code, je ne progresse pas.
> Si je ne fais aucun effort cognitif, mon cerveau ne retient rien.

---

## Les 3 modes de travail

### Mode 1 -- Architecte (reflexion + mentor IA)

**Quand** : chaque nouvelle feature, bug non trivial, decision d'architecture.

**Etapes** :

1. **Reflechir SEUL d'abord** (5-15 min, AVANT de parler a l'IA)
    - Ouvrir un fichier `plan.md` ou un papier
    - Repondre a ces questions :
        - Quel est le probleme exact / la feature attendue ?
        - Quels fichiers vont etre touches ? Pourquoi ?
        - Quelles sont les dependances entre les changements ?
        - Quels edge cases j'anticipe ?
        - Comment je testerais que ca marche ?
    - Ecrire un plan d'action numerote, meme approximatif

2. **Soumettre le plan a OpenCode pour feedback**
    - Formuler clairement : "Voici mon plan pour [X]. Challenge-le."
    - L'IA joue le role de mentor senior :
        - Questionne les choix
        - Pointe les angles morts
        - Suggere des alternatives
    - **Ne pas demander a l'IA de faire le plan a ta place**

3. **Ajuster le plan** selon le feedback, puis passer en Mode 2

**Template de prompt pour le feedback** :

```
Je dois implementer [FEATURE/FIX].

Mon analyse :
- Fichiers concernes : [liste]
- Plan d'action :
  1. [etape 1]
  2. [etape 2]
  ...
- Edge cases identifies : [liste]
- Tests prevus : [liste]

Challenge ce plan comme un senior le ferait.
Quels angles morts ? Quelles alternatives ? Qu'est-ce que j'ai oublie ?
```

---

### Mode 2 -- Artisan (coder soi-meme, booste par autocompletion)

**Quand** : implementation de features, ecriture de tests, logique metier, tout ce qui necessite de la reflexion.

**Regles** :

- **Je suis le pilote.** L'autocompletion est mon copilote.
- **Regle de l'explication** : si j'accepte une suggestion d'autocompletion, je dois pouvoir expliquer pourquoi c'est correct. Sinon, je refuse et j'ecris moi-meme.
- **Pas de copier-coller aveugle.** Si je cherche un pattern (ex: comment structurer un endpoint FastAPI), je lis la doc ou je demande a l'IA de m'expliquer, puis j'ecris moi-meme.
- **Quand je bloque** (> 10 min sans avancer) :
    1. D'abord formuler precisement ou je bloque
    2. Chercher dans la doc / les sources existantes du projet
    3. Ensuite seulement, demander a l'IA une **explication**, pas une solution toute faite
    4. Implementer moi-meme a partir de l'explication

**Ce qui se code en Mode 2** :

- Endpoints FastAPI (routes, validation, logique)
- Modeles de donnees (Pydantic, SQLAlchemy/SQLModel)
- Logique metier et services
- Tests unitaires et d'integration (?)
- Gestion d'erreurs
- Tout ce que je ne maitrise pas encore parfaitement

---

### Mode 3 -- Delegateur (agentique pur)

**Quand** : taches mecaniques sans valeur d'apprentissage.

**Ce qui se delegue** :

- Setup de projet (configuration, boilerplate initial)
- Refactoring mecanique (renommages, restructuration de fichiers, reformattage)
- Scripts utilitaires jetables (visualisation, migration de donnees one-shot)
- Generation de fixtures / donnees de test
- Configuration CI/CD, Docker, pre-commit
- Modifications repetitives sur de nombreux fichiers

**Regle de decision** : si le faire moi-meme m'apprendrait quelque chose --> **ne pas deleguer**.

**Obligation post-delegation** : relire le code produit ligne par ligne.
Se poser la question : "aurais-je pu ecrire ca ?"
Si non --> c'est un signal d'apprentissage, creuser et comprendre.

---

## Diagramme de decision

```
Une tache arrive
      |
      v
Est-ce que je sais deja faire ca les yeux fermes ?
      |
   OUI --> Est-ce mecanique / repetitif ?
   |            |
   |         OUI --> Mode 3 (deleguer) + relire
   |         NON --> Mode 2 (coder soi-meme)
   |
   NON --> Mode 1 (reflechir + mentor) puis Mode 2 (coder)
```

---

## Rituels quotidiens

### Avant de coder (5 min)

- Relire les notes de la veille dans le journal
- Identifier la tache prioritaire
- Definir un objectif clair pour la session

### Pendant la session

- Appliquer les 3 modes selon le diagramme de decision
- Quand un concept nouveau apparait : le noter pour plus tard
- Faire des pauses (Pomodoro 25/5 ou 50/10)

### Apres la session -- Journal d'apprentissage (5 min)

Ouvrir `LEARNING.md` et noter ce qui a été appris durant la session.

---

## Exercices sans filet (1-2x par semaine)

Coder quelque chose **sans aucune IA** : pas d'autocompletion, pas d'agent.

**Idees d'exercices adaptes au niveau debutant+ Python/FastAPI** :

- Ecrire un endpoint CRUD complet de memoire
- Implementer un middleware custom (logging, auth)
- Ecrire un decorator Python utile
- Creer un schema Pydantic avec validation custom
- Ecrire un test d'integration complet avec TestClient
- Implementer un pattern (repository, service layer) sans aide
- Resoudre un exercice sur Exercism (track Python)

**Objectif** : mesurer ou j'en suis vraiment, identifier les trous.

---

## Anti-patterns a eviter

| Piege                                            | Pourquoi c'est nocif                                            | Alternative                                                 |
| ------------------------------------------------ | --------------------------------------------------------------- | ----------------------------------------------------------- |
| Prompter puis attendre                           | Zero engagement cognitif, zero apprentissage                    | Profiter du temps pour relire du code, lire de la doc       |
| Accepter l'autocompletion sans lire              | Cree une illusion de competence                                 | Appliquer la regle de l'explication                         |
| Demander a l'IA "fais-moi X" pour du code metier | Pas de construction de schema mental                            | Demander "explique-moi comment faire X" puis coder soi-meme |
| Ne jamais coder sans IA                          | Dependance, incapacite a debugger seul                          | Exercices sans filet 1-2x/semaine                           |
| Ne pas relire le code genere par l'agent         | Code qu'on ne comprend pas dans son propre projet               | Toujours relire, toujours comprendre                        |
| Sauter la phase de reflexion prealable           | Le feedback IA n'a aucune valeur si on n'a pas d'abord reflechi | Les 5-15 min de reflexion seul sont non-negociables         |

---

## Evolution de la methode

Cette methode evolue avec le niveau. A mesure que des competences passent de "apprentissage" a "maitrise", la frontiere Mode 2 / Mode 3 se deplace :

- **Maintenant** : coder les endpoints a la main (Mode 2)
- **Plus tard** : deleguer les endpoints CRUD basiques (Mode 3), coder a la main les patterns complexes (Mode 2)

Revoir cette frontiere chaque mois. Se demander : "qu'est-ce que je maitrise assez pour deleguer sans perte ?"
