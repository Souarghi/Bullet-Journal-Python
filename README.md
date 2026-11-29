# Bullet-Journal-Python

Ce projet consiste à développer une bibliothèque Python fiable et réutilisable
permettant de gérer l'organisation personnelle selon la méthode du Bullet
Journal (BuJo), créée par Ryder Carroll.

# Le projet

## Architecture du projet

```
Bullet-Journal-Python/
├── bujo/                         # package principal de la bibliothèque
│   ├── __init__.py               # API publique : exports, __version__, recettes d'usage
│   ├── __main__.py               # point d'entrée : python -m bujo
│   ├── entry.py                  # modèle (abstraction, héritage) : Entry, Task, Event,
│   │                             #   Note, TaskState, ALLOWED_TRANSITIONS, SYMBOLS_BY_STATE,
│   │                             #   SIGNIFIERS
│   ├── journal.py                # journal : Journal (entrées indexées par id) + setup_logging
│   ├── persistence.py            # persistance : save_journal / load_journal (format JSON)
│   ├── exceptions.py             # exceptions : BujoError, EntryNotFoundError, EmptyNameError,
│   │                             #   InvalidDateError, InvalidStateTransitionError,
│   │                             #   InvalidSignifierError, PersistenceError
│   └── cli.py                    # affichage / CLI : main(), MENU, show_choice(),
│                                 #   take_choice(), clear_screen()
├── tools/                        # outils de la qualité
│   └── check_docstrings.py       # contrôle CI : docstrings de toute l'API publique
├── tests/                        # tests unitaires pytest
│   ├── test_entry.py             # cycle de vie des tâches, cas d'erreur du modèle
│   ├── test_journal.py           # ajout, suppression, recherche, transitions, entrées du jour
│   ├── test_persistence.py       # aller-retour JSON, états conservés, fichiers invalides
│   └── test_cli.py               # menu complet piloté, invites, point d'entrée main()
├── docs/                         # documentation Sphinx (autodoc des modules)
│   ├── conf.py                   # configuration Sphinx (autodoc, napoleon, langue fr)
│   ├── index.rst                 # page d'accueil : autodoc de tous les modules
│   ├── _static/                  # ressources statiques (répertoire réservé)
│   ├── _templates/               # templates de thèmes (répertoire réservé)
│   └── _build/                   # HTML généré (ignoré par Git)
├── .github/workflows/ci.yml      # pipeline GitHub Actions : PEP 8, docstrings,
│                                 #   tests + couverture > 90 %
├── setup.cfg                     # configuration de flake8 et pytest
├── Dockerfile                    # image Docker de l'application
├── .dockerignore                 # fichiers exclus du contexte de build Docker
├── requirements.txt              # dépendances (tests, lint, couverture, docs)
└── .gitignore                    # caches, logs, documentation générée, docx hors dépôt
```

Les modules attendus par le cahier des charges sont ainsi répartis : modèle
(`entry.py`), journal (`journal.py`), affichage (`cli.py`), exceptions
(`exceptions.py`), persistance (`persistence.py`). La persistance écrit le
journal complet dans un fichier JSON (par défaut `journal.json`) et le
recharge à l'identique : identifiants, états, signifiants, dates et heures.

## Exceptions

Toutes les erreurs de la bibliothèque héritent de `BujoError`, classe
marqueur sans corps (`pass`) : ce qui compte est le **type** levé, pas le
code. Un `except BujoError` capture ainsi toute la bibliothèque sans
avaler les erreurs Python tierces (`ValueError`, `TypeError`…).

| Exception | Levée quand… |
|---|---|
| `EntryNotFoundError` | l'identifiant ne correspond à aucune entrée |
| `EmptyNameError` | le nom d'une entrée est vide |
| `InvalidDateError` | la date ou l'heure fournie est invalide |
| `InvalidStateTransitionError` | la transition d'état d'une tâche est interdite |
| `InvalidSignifierError` | le signifiant n'est pas `*` ou `!` |
| `PersistenceError` | le fichier JSON du journal n'a pu être lu ou écrit |

```python
from bujo import Journal, BujoError, EntryNotFoundError

try:
    journal.complete_task("abc123")
except EntryNotFoundError:
    print("Entrée inconnue.")
except BujoError as exc:
    print(f"Erreur du journal : {exc}")
```

# Lancer l'application

## Installation et utilisation

### Avec Docker (recommandé)

Assurez-vous que **Docker Desktop** (ou le démon Docker) est démarré. L'image
`python:3.12-slim` fournit Python et les dépendances de `requirements.txt` :

```bash
docker build -t bujo .
docker run --rm -it bujo
```

*(Optionnel : pour conserver `journal.json` et les fichiers de logs sur votre
machine après avoir quitté le conteneur, montez le répertoire courant :)*

```bash
# Linux / macOS :
docker run --rm -it -v "$PWD":/app bujo

# Windows (PowerShell) :
docker run --rm -it -v "${PWD}:/app" bujo
```

### En local avec Python (`venv`)

La bibliothèque n'utilise que la bibliothèque standard de Python : elle peut
être lancée directement depuis la racine du dépôt sans Docker.


1. **Créer l'environnement virtuel (une seule fois)** *(ne pas relancer cette
   commande une fois le `venv` activé)* :

   ```bash
   # Windows :
   python -m venv .venv
   # Linux / macOS :
   python3 -m venv .venv
   ```

2. **Activer l'environnement virtuel** :

   ```bash
   # Linux / macOS :
   source .venv/bin/activate
   # Windows (PowerShell) :
   .\.venv\Scripts\Activate.ps1
   # Windows (Invite de commandes cmd) :
   .venv\Scripts\activate.bat
   ```

   *(Si PowerShell bloque l'exécution du script, autorisez-la pour la session
   courante avant de réactiver :)*

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
   .\.venv\Scripts\Activate.ps1
   ```

3. **Installer les dépendances (une seule fois) et lancer le programme** :

   ```bash
   pip install -r requirements.txt
   python -m bujo
   ```

   *(Pour quitter l'environnement virtuel une fois terminé, tapez `deactivate`.)*

### Dépannage Windows (retour d'expérience)

Retours d'expérience rencontrés lors de la mise en place sous Windows,
ajoutés au cas où cela pourrait aider :

- **`docker` non reconnu dans PowerShell** alors que Docker Desktop est
  bien installé :

  ```powershell
  $env:Path += ";C:\Program Files\Docker\Docker\resources\bin"
  ```

- **Erreur `Virtual Machine Platform is not enabled`** au premier lancement de
  Docker Desktop : ouvrez PowerShell en tant qu'administrateur, exécutez la
  commande suivante, puis **redémarrez complètement Windows** avant de
  relancer Docker Desktop :

  ```powershell
  Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
  ```

- **Passer de `venv` à Docker** : quittez d'abord l'environnement virtuel
  avec `deactivate` avant de lancer `docker run --rm -it bujo`.

Le menu permet d'ajouter une tâche, un événement ou une note (avec un
signifiant facultatif `*` ou `!`), de marquer une tâche comme terminée,
migrée, planifiée ou abandonnée, de supprimer une entrée, d'afficher les
tâches en cours, et de sauvegarder / charger le journal dans un fichier
JSON. Les identifiants (uuid) peuvent être saisis partiellement (préfixe).

### Symboles du rapid logging (utilisés par l'affichage CLI)

| Symbole | Signification |
|---|---|
| • | Tâche à faire |
| × | Tâche terminée |
| > | Tâche migrée (reportée à un autre jour ou mois) |
| < | Tâche planifiée dans le Future Log |
| ~~tâche~~ | Tâche abandonnée, devenue sans objet |
| ○ | Événement |
| – | Note |
| * | Signifiant : priorité |
| ! | Signifiant : idée, inspiration |

Les symboles d'état et de type sont portés par `entry.symbol` et rendus
par `print(entry)`. Les signifiants sont portés par `entry.signifier`
(validés par `SIGNIFIERS`, sinon `InvalidSignifierError`) et s'affichent
collés après le symbole (`•* Ranger le bureau`) ; le menu les demande à
la création de chaque entrée. Une tâche abandonnée s'affiche barrée :
`~ ~~Ranger le bureau~~`.

### En bibliothèque

```python
from datetime import time

from bujo import Event, Journal, Note, load_journal, save_journal

journal = Journal("Mon journal")
task = journal.add_task("Ranger le bureau", "Trier les papiers",
                        signifier="*")
journal.add_entry(Event("Réunion", at=time(10, 30)))
journal.add_entry(Note("Idée de projet"))
journal.complete_task(task.id)
print(*journal.open_tasks(), sep="\n")

save_journal(journal, "journal.json")
journal = load_journal("journal.json")
```

### Journalisation (logging)

Chaque exécution alimente deux fichiers de log créés dans le répertoire
courant (livrés avec le dépôt comme exemples de sortie) :

- `bujo_debug.log` : toutes les actions (DEBUG et plus)
- `bujo_error.log` : uniquement les erreurs (ERROR et CRITICAL)

# Qualité : tests, documentation et CI/CD

## Tests

Avec Docker :

```bash
docker run --rm bujo python -m pytest -v
docker run --rm bujo python -m coverage run -m pytest
docker run --rm bujo python -m coverage report --show-missing
```

En local (avec `venv` activé) :

```bash
python -m pytest -v
python -m coverage run -m pytest
python -m coverage report --show-missing
flake8 bujo tests tools
```

Les tests unitaires (`tests/test_entry.py`, `tests/test_journal.py`,
`tests/test_persistence.py`, `tests/test_cli.py`) couvrent le modèle des
entrées, le journal, la persistance et le menu : cycle de vie des tâches,
signifiants, transitions interdites, aller-retour JSON, cas d'erreur,
recherche par nom. La couverture est mesurée par `coverage` et imposée
par le pipeline CI (`--fail-under=90`) : 102 tests, 99 % de couverture.

La présence des docstrings sur les modules, classes et fonctions publiques
de `bujo/` est vérifiée par `tools/check_docstrings.py` :

```bash
python tools/check_docstrings.py bujo
```

## Documentation

Générer la documentation HTML avec Sphinx (autodoc de tous les modules) :

```bash
# Avec Docker :
docker run --rm -v "$PWD":/app bujo \
  sphinx-build -b html docs docs/_build/html

# Ou en local (avec venv activé) :
sphinx-build -b html docs docs/_build/html
```

Puis ouvrir `docs/_build/html/index.html`.

## CI/CD

Le pipeline **GitHub Actions** (`.github/workflows/ci.yml`, exécuté à
chaque push et chaque pull request) vérifie :

1. le respect de PEP 8 (`flake8`) ;
2. la présence des docstrings sur toute l'API publique
   (`tools/check_docstrings.py`) ;
3. l'exécution de tous les tests unitaires sous `coverage`, avec un
   seuil minimal de 90 % (`--fail-under=90`).

La configuration des outils (flake8, pytest) est centralisée dans
`setup.cfg`.

# Organisation de l'équipe et méthode de travail

## Travail par branches individuelles

Pour que chaque membre de l'équipe (**Alexandre**, **Sheryne** et **Diego**)
puisse s'approprier le sujet, l'architecture orientée objet et les bonnes
pratiques (tests, logs, intégration continue), chacun a développé et
expérimenté le projet sur ses propres branches Git :

- `Alexandre` : socle complet avec persistance JSON, conteneurisation Docker,
  CI GitHub Actions avec couverture > 90 % et documentation Sphinx.
- `Sheryne` et `Sheryne-niveau-2` : socle Niveau 1, puis expérimentation du
  Niveau 2 avec une interface graphique **Tkinter**.
- `Diego` et `Diego-cli` : implémentation du socle, des exceptions, des logs
  et d'une interface en ligne de commande dédiée.

## Communication et choix techniques

- **Communication externe** : la coordination quotidienne, le suivi
  d'avancement et les échanges techniques de l'équipe se sont principalement
  déroulés sur un **groupe WhatsApp**.
- **Choix de Docker et de la version retenue sur `main`** : **Alexandre**
  utilisant **Docker** dans son entreprise en alternance, il a proposé de
  conteneuriser l'application. L'équipe a validé cette approche très
  pertinente pour la portabilité du projet et a décidé de pousser et
  fusionner sa branche dans `main`.
- **Environnements `venv` et expérimentation Tkinter** : **Sheryne** et
  **Diego** ont travaillé avec l'environnement virtuel standard de Python
  (**`venv`**) sur leurs branches respectives. **Sheryne** a notamment créé
  deux branches afin de tester une version dotée d'une **interface visuelle
  Tkinter** (`Sheryne-niveau-2`). Bien que cette interface fonctionne très
  bien, **Tkinter** produit un rendu visuel daté ; l'équipe a donc choisi de
  conserver cette version sur sa branche dédiée comme démonstration et de
  retenir l'architecture CLI + Docker sur `main`.

# État d'avancement

## Niveau 1 — ✅ Complet

- ✅ Ajouter une tâche (nom + description) dans le journal du jour
- ✅ Marquer une tâche comme terminée
- ✅ Supprimer une entrée
- ✅ Afficher les tâches en cours (symboles du rapid logging)
- ✅ Trois types d'entrées : tâches (`Task`), événements (`Event` avec date
  et heure optionnelle `at`), notes (`Note`)
- ✅ Identifiant unique (`uuid4`) par entrée (gestion des homonymes) et
  recherche secondaire par nom (`search_by_name`)
- ✅ Cycle de vie strict des tâches : à faire (`•`), terminée (`×`),
  migrée (`>`), planifiée (`<`), abandonnée (`~`) et blocage des transitions
  interdites (`ALLOWED_TRANSITIONS`)
- ✅ POO : classe abstraite `Entry`, héritage, encapsulation (`@property`),
  polymorphisme
- ✅ Type hinting, PEP 8 (`flake8`), docstrings sur les modules, classes et
  méthodes (`tools/check_docstrings.py`)
- ✅ Exceptions personnalisées héritant de `BujoError` (`EntryNotFoundError`,
  `EmptyNameError`, `InvalidDateError`, `InvalidStateTransitionError`,
  `InvalidSignifierError`, `PersistenceError`)
- ✅ Double journalisation : `bujo_debug.log` (DEBUG+) et `bujo_error.log`
  (ERROR+)
- ✅ Tests unitaires `pytest` (cycle de vie, transitions interdites, cas
  d'erreur) et pipeline CI GitHub Actions à chaque `push` / `pull_request`

## Niveau 2 — 🟡 Partiellement intégré sur `main`

- ✅ Signifiants du rapid logging : `*` (priorité) et `!` (idée, inspiration),
  validés par `InvalidSignifierError` et intégrés dans la bibliothèque et le
  menu CLI
- ✅ Affichage rapid logging avec tous les symboles (`•`, `×`, `>`, `<`,
  `~ ~~...~~`, `○`, `–`)
- ✅ Transitions complètes dans la bibliothèque et le menu CLI (`complete`,
  `migrate`, `plan`, `discard`)
- ✅ Filtrage des entrées par journée (`Journal.entries_of_day`)

## Niveau 3 — 🟡 Fonctionnalités clés intégrées

- ✅ Sauvegarde et rechargement complets du journal au format **JSON**
  (`save_journal` / `load_journal`, `PersistenceError`)
- ✅ Couverture de tests mesurée par `coverage` et imposée `> 90 %` en CI
  (`--fail-under=90` — 102 tests, 99 % de couverture)

## Bonus (« Pour aller encore plus loin ») — ✅ Intégrés

- ✅ Conteneurisation **Docker** (`Dockerfile`) + environnement `venv` /
  `requirements.txt`
- ✅ Documentation générée avec **Sphinx** (`docs/`)
