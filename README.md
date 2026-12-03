# TanaSync

Application web de gestion RH en Django, réalisée à trois. Chaque salarié gère ses congés et consulte ses fiches de paie ; les RH valident les demandes, suivent le planning de l'équipe et éditent les bulletins.

## Fonctionnalités

**Espace employé**

- Tableau de bord avec un calendrier, la prochaine paie et l'activité récente
- Demande et annulation de congés, suivi des absences
- Planning personnel
- Consultation et téléchargement de ses fiches de paie en PDF

**Espace RH**

- Tableau de bord : effectif, demandes en attente, absences en cours
- Vue de l'équipe
- Validation ou refus des demandes de congés
- Planning global, filtrable par équipe et par type d'absence
- Création des fiches de paie, générées en PDF

À la connexion, chaque utilisateur est redirigé vers son espace selon son rôle.

## Stack

- Python et Django 6
- SQLite
- Gabarits Django, HTML et CSS
- fpdf pour générer les bulletins en PDF

## Installation

Prérequis : Python 3.12 ou plus récent (demandé par Django 6).

```bash
git clone https://github.com/nicolasfno/TanaSync.git
cd TanaSync
python -m venv venv
```

Activer l'environnement :

- Windows : `venv\Scripts\activate`
- macOS / Linux : `source venv/bin/activate`

Puis :

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py create_test_data
python manage.py createsuperuser
python manage.py runserver
```

L'application tourne sur http://127.0.0.1:8000.

## Comptes de test

`create_test_data` crée 8 salariés fictifs et quelques demandes de congés. Identifiant : `prenom.nom` (par exemple `jean.dupont`), mot de passe : `password123`. Ces comptes ne servent qu'en local.

Pour l'espace RH, connectez-vous avec le compte créé par `createsuperuser`, puis ouvrez http://127.0.0.1:8000/rh/.

## Configuration

En développement, il n'y a rien à configurer. Pour un déploiement, définir ces variables d'environnement :

- `DJANGO_SECRET_KEY` : une clé secrète propre au serveur
- `DJANGO_DEBUG=False`
- `DJANGO_ALLOWED_HOSTS` : les noms de domaine, séparés par des virgules

## Organisation du code

```
tanasync/    configuration du projet (settings, urls)
employees/   espace employé, connexion et profils (rôle Employé ou RH)
rh/          espace RH : congés, planning, fiches de paie, données de test
media/       fiches de paie générées (non versionnées)
```

## Équipe

Projet de groupe réalisé en 2026 par :

- Benjamin Guillaume ([@Benjamingllm](https://github.com/Benjamingllm)) : back-end de l'espace RH (planning, validation des congés, absences, fiches de paie) et nettoyage du code
- Cassandre Lebouvier : calendrier et planning, écran de connexion
- Nicolas Fino ([@nicolasfno](https://github.com/nicolasfno)) : logo et mise en page (barre du haut, barre latérale)
