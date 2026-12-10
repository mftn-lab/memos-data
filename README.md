# Mémos Data Analyst

Mes fiches mémo construites pendant mon bootcamp Data Analyst (Wild Code School × Simplon).

Chaque fiche donne le code ligne par ligne, avec une phrase simple pour dire ce qu'il fait, et surtout **pourquoi** on l'utilise.

👉 **Voir le site : https://mftn-lab.github.io/memos-data/**

## Les mémos

| Mémo | Contenu | État |
|---|---|---|
| Pandas : nettoyer et préparer | NumPy (arrays, sélection, masques, axis), premier coup d'œil, doublons, valeurs manquantes, outliers (IQR), merge, dates, texte, groupby, tests statistiques | ✅ disponible |
| Python : les bases | variables, conditions, boucles, chaînes, listes, dictionnaires, tuples, sets, fonctions, modules, exceptions, PEP 8, JSON ; programmation orientée objet (classe, objet, `__init__`, `self`, méthodes, `__str__`, héritage, `super()`, les cinq principes) ; Pydantic (BaseModel, model_validate, model_dump, ValidationError, Field, champ facultatif) | ✅ disponible |
| Terminal, VS Code, Git et GitHub | terminal, VS Code, environnement virtuel, Git en local, branches et conflits, GitHub, travail en équipe | ✅ disponible |
| Graphiques | lire un graphique (médiane, quartiles, histogramme et bins, boîte à moustaches, loi normale, corrélation, pairplot, heatmap), df.plot, Matplotlib, Seaborn, Plotly Express, graphique accessible (WCAG) | ✅ disponible |
| SQL | MERISE (MCD, MLD, MPD), création des tables, requêtes, agrégats, jointures, sous-requêtes, CTE, vues, fonctions de fenêtrage, entrepôt et ETL, brief classicmodels | ✅ disponible |
| Machine Learning | démarche commune, train / test, encodage, mise à l'échelle, régression, classification (logistique, arbres, forêts, k-NN), métriques, similarité, K-means, NLP | ✅ disponible (complété au fil du module) |
| Cloud & data | le cloud (IaaS, PaaS, SaaS, déploiement, risques), Big Data, scalabilité, CapEx / OpEx, sécurité, data lake et warehouse, ETL / ELT, médaillon, Google Cloud (projet, budget, IAM, Cloud Shell), Cloud Storage, BigQuery (dataset, chargement depuis Cloud Storage, Dry Run, données publiques, SAFE.DIVIDE, JOIN, vues, partitionnement, DATE_TRUNC), ingestion d'une API dans BigQuery (compte de service, `.env`, `.gitignore`, `inserted_at`, `row_hash`, zéro doublon, incrémental), le pipeline du projet, AWS (S3, Redshift, Athena, IAM, régions) | ✅ disponible (complété avec dbt et Power BI au fil des cours) |
| Gestion de projet | design thinking : empathie (entretien, persona, carte d'empathie), définition (parcours client, 5 pourquoi, « Comment pourrions-nous… ? », user stories), idéation, prototype et test, atelier en binôme, modèles à copier ; Agile (cycle en V, Scrum, Kanban, rôles, sprint et rituels, roadmap, backlog et Kanban, RICE, MoSCoW, journal, veille, feedback DESC, conflits) ; Notion (pages et blocs, page d'accueil, base de données, vues, modèle de tâche, veille, partage) | ✅ disponible |
| Power BI | Power Query (sources, types, dépivoter, colonne conditionnelle, fractionner), le rapport (agrégation, segments, filtres), analyser avant de visualiser (types de variables, compartiments, nuage de points), choisir ses visuels, accessibilité WCAG, volet Analyses, modèle en étoile (relations, cardinalité, sens du filtre, table de dates), DAX (colonne calculée ou mesure, contextes, DIVIDE, CALCULATE, ALL, FILTER) | ✅ disponible |
| Data Studio | importer un CSV, scorecard, série temporelle, carte, sélecteurs et filtres, champs calculés (PARSE_DATE, CASE, agrégations, objectif, titres dynamiques), modèle en étoile avec BigQuery et combinaison de données | ✅ disponible |
| Collecter la donnée | lire une page web (balises, attributs, DOM, sélecteurs CSS, inspecteur, console), cadre légal (robots.txt, CGU, RGPD), web scraping avec requests et BeautifulSoup (encodage, pagination, second niveau), JSON (json.load, json_normalize, record_path, meta), API (params, codes de statut, erreurs), géocodage (API Adresse, Nominatim), carte Folium | ✅ disponible |
| Streamlit | modèle d'exécution, streamlit run, texte et indicateurs (st.metric), widgets et ce qu'ils renvoient, filtrer un DataFrame, st.cache_data, colonnes, barre latérale, onglets, livrer sur GitHub ; graphiques (intégrés, Matplotlib et Seaborn, Plotly, st.map, piloter par un widget, phrase de lecture) ; menu (Option Menu), page de connexion (Authenticator, session_state), mise en ligne sur Community Cloud | ✅ disponible |
| Culture data | corrélation et causalité (sens et force, nuage de points, coefficient avec pandas, facteur caché, esprit critique devant une étude), histoire de l'informatique (du calcul à l'IA, en frise) | ✅ disponible |

## Ce qu'on trouve sur le site

**Sur chaque mémo**
- un sommaire où l'on ouvre les parties à afficher (une ou plusieurs), et une recherche qui surligne les mots trouvés ;
- Pandas et Git : un bouton **Copier** sur chaque bloc de code ; Python, Pandas et Git : le **résultat** au clic quand il aide ;
- une étiquette sur chaque bloc (Python, Git Bash, Notebook…) pour savoir où taper la commande ;
- des encadrés **Pourquoi ?**, **Astuce** et **Piège**, et des liens **Voir aussi** entre les fiches qui se répondent ;
- une **étoile** pour mettre une fiche en favori, et une **pastille** de couleur (vert, orange, rouge) pour noter où l'on en est ; un drapeau ⚑ marque l'endroit où l'on s'est arrêté, et une réglette résume la progression ;
- des mémos **PDF** à télécharger, en version courte (le code, les astuces, les pièges) ou complète (avec les « Pourquoi »), pour tout le mémo ou une seule partie ;
- Machine Learning : des cartes **Comprendre** (l'idée en mots simples, une image, un schéma, le vocabulaire) ; chaque schéma s'agrandit d'un clic ;
- un mode clair et sombre, lisible sur téléphone.

**Sur l'accueil**
- une recherche dans tous les mémos à la fois ;
- **Reprendre** : retour à la dernière fiche lue ;
- **Mes favoris**, avec leur PDF (fiches complètes) et une sauvegarde dans un fichier pour les retrouver sur un autre appareil ;

## Technique

Pages HTML autonomes (HTML, CSS et JavaScript dans un seul fichier), publiées avec GitHub Pages. Aucune installation nécessaire.

## Sources

Les cours et supports du parcours Data Analyst. Ce qui n'en vient pas est signalé par un badge « Complément ».
