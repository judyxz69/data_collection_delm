# Projet d'examen : Data Collection

Collecte de données par web scraping, nettoyage, stockage SQL et application Streamlit.

- **Application déployée** : _(colle ici le lien Streamlit)_
- **Vidéo de présentation** : _(colle ici le lien de la vidéo)_
- **Formulaire Kobo** : _(lien)_
- **Formulaire Google Forms** : _(lien)_

## Sources de données

| Source | Contenu | Volume |
|---|---|---|
| [Books to Scrape](https://books.toscrape.com/catalogue/page-1.html) | Livres d'un catalogue fictif | 50 pages, 1 000 livres |
| [Gaaraas (Dakar auto)](https://www.gaaraas.com/fr/users/dakar-auto) | Annonces de voitures d'un vendeur | 13 pages, environ 245 annonces |
| [Dakar-Auto (motos & scooters)](https://dakar-auto.com/senegal/motos-and-scooters-3) | Annonces de motos et scooters | 55 pages, environ 1 089 annonces |
| Bulletins climatologiques ANACIM (PDF) | Extrêmes de températures par station et par mois | 2010 à 2021 |

La consigne prévoit 100 pages au maximum : les boucles de scraping vont jusqu'à 100 et s'arrêtent d'elles-mêmes quand il n'y a plus d'annonces.

## Contenu du dépôt

```
├── Projet_Examen.ipynb        # tout le code de collecte, par parties
├── app.py                     # application Streamlit
├── requirements.txt
├── data/                      # CSV bruts (Web Scraper) et nettoyés (notebook)
├── webscraper/                # sitemaps Web Scraper (scraping no-code)
└── formulaires/               # formulaire Kobo (XLSForm) et script Google Forms
```

## Le notebook (`Projet_Examen.ipynb`)

| Partie | Outil | Variables principales |
|---|---|---|
| 1. Books to Scrape | Selenium | titre, prix, disponibilité, note, nombre de reviews, description, catégorie, tax |
| 2. Gaaraas | Selenium | marque, modèle, année, prix, kilométrage, boîte de vitesses, région, état |
| 3. Dakar-Auto | Selenium | état (neuf/occasion), catégorie, marque, modèle, année, prix, kilométrage, quartier, ville, propriétaire, image |
| 4. Bulletins PDF | pdfplumber | station, Tmax/Tmin (extrêmes), **année**, **mois** |

Chaque partie contient : extraction, nettoyage, stockage SQLite.

### Nettoyage effectué

- **Books** : suppression du symbole `£`, conversion des prix et de la tax en nombres, note textuelle (« Three ») convertie en entier.
- **Gaaraas / Dakar-Auto** : prix, kilométrage et année convertis en nombres ; prix aberrants (inférieurs à 50 000 FCFA) remplacés par la médiane ; valeurs manquantes remplacées par la médiane (numérique) ou « Non renseigné » (texte).
- **Bulletins** : mois et année lus sur la première page de chaque PDF ; virgules décimales converties en points ; valeurs « NP » (non parvenu) traitées comme manquantes ; noms de stations unifiés ; valeurs impossibles mises à vide puis remplacées par la médiane.

## Scraping no-code (Web Scraper)

Les sitemaps sont dans `webscraper/` (à importer dans l'extension Chrome Web Scraper). Les CSV bruts exportés (non nettoyés) sont dans `data/`.

## Base de données

SQLite, une base par source : `Books.db`, `Gaaraas.db`, `DakarAuto.db`, `Bulletins.db`. L'application enregistre aussi dans `app.db` les données qu'elle scrape en direct.

## Application Streamlit

Trois boutons principaux :

1. **Scraper des données** : choix de la source et du nombre de pages, nettoyage optionnel, enregistrement en base, téléchargement en CSV.
2. **Données non nettoyées** : téléchargement des CSV bruts issus de Web Scraper.
3. **Dashboard** : données nettoyées (issues du scraping Selenium) avec des diagrammes et des boutons pour choisir Books, Voitures, Motos & scooters ou Bulletins climatologiques.

Les liens vers les deux formulaires d'évaluation (Kobo et Google Forms) sont dans la barre latérale.

### Lancer l'application en local

```bash
pip install -r requirements.txt
streamlit run app.py
```

### Limites connues

- Le scraping en direct de l'application utilise `requests` et BeautifulSoup (le notebook utilise Selenium).
- Sur Streamlit Community Cloud, la base `app.db` est temporaire : elle est recréée à chaque redémarrage.

## Formulaires d'évaluation

Deux versions du même formulaire (6 sections, avec questions conditionnelles) :

- **Kobo** : `formulaires/Formulaire_Kobo_Evaluation.xlsx` (XLSForm importable).
- **Google Forms** : `formulaires/google_form_script.gs` (script Apps Script qui crée le formulaire).

Les champs calculés ne sont pas reproduits, conformément à la consigne.
