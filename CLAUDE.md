# Meridian : documentation projet

## Objectif
Construire un outil personnel d'analyse actions et marché, pensé pour un usage quotidien de type analyste Long/Short Equity.

L'application doit être :
- rapide
- lisible
- stable
- utile pour prendre une décision
- simple à lancer localement

---

## État Actuel Du Projet

### Déploiement
- **Local** (version complète, recommandée) : double-clic sur `launch_meridian.command` dans `~/Documents/Meridian`
- **En ligne** : https://meridian-equity.streamlit.app (Streamlit Cloud, repo `Meridian`, branche `main`, fichier `app.py`, Python 3.14)
- **GitHub** : https://github.com/lelephant111/Meridian
- Workflow mise à jour : modifier localement → `git add . && git commit -m "..." && git push` → Streamlit Cloud redéploie automatiquement

### Stack
- Python 3.14 (voir `runtime.txt`), même version en local et sur Streamlit Cloud
- Streamlit
- yfinance 1.8.0
- pandas
- plotly
- requests

### Point d'entrée
- `app.py`

### Navigation
L'application utilise maintenant une vraie navigation multi-pages Streamlit avec barre latérale à gauche.

Pages actuellement disponibles :
- `Home`
- `Stock Analysis`
- `Market Overview`
- `Screener`
- `Relative Performance`
- `Watchlist`

### Lancement
Version complète : en local sur le Mac, car Yahoo bloque Streamlit Cloud pour les fondamentaux et le screener.

Double-clic sur `~/Documents/Meridian/launch_meridian.command` (fichier local, non versionné, `*.command` est dans `.gitignore`). Le lanceur :
- se place dans son propre dossier (`cd "$(dirname "$0")"`) : il marche quel que soit le nom du dossier
- fait un `git pull --ff-only` pour récupérer la dernière version
- crée `.venv` avec Python 3.11+ au premier lancement (Streamlit récent exige Python 3.11+)
- réinstalle `requirements.txt` seulement quand le fichier change
- lance Streamlit sur le port 8501 et affiche la Network URL (téléphone sur le même Wi-Fi)
- si l'app tourne déjà, ouvre simplement le navigateur

Le serveur s'arrête quand la fenêtre Terminal est fermée.

Version en ligne (Streamlit Cloud) : prix, technique, marché et états financiers ; le Screener y est désactivé (`is_streamlit_cloud()` dans `data.py`).

---

## Structure Du Code

### `app.py`
Rôle :
- configure l'application Streamlit
- déclare les pages
- lance la navigation

Ce fichier est maintenant volontairement léger.

### `ui.py`
Rôle :
- thème global
- styles CSS
- composants visuels réutilisables
- helpers de navigation entre pages

Contient notamment :
- la palette de couleurs
- le style sidebar
- `page_hero()`
- `card()`
- `table()`
- `open_page()`
- `open_stock_page()`

### `data.py`
Rôle :
- centraliser tout le fetching de données
- normaliser les données externes
- mettre en cache les appels

Contient notamment :
- recherche de tickers
- données actions
- historique de prix
- earnings
- recommandations analystes
- insiders
- marché global
- courbe des taux
- breadth
- fear & greed
- watchlist locale

### `charts.py`
Rôle :
- construire les graphiques Plotly
- ne pas mélanger fetching et rendu

Contient notamment :
- chandeliers
- technique multi-panneaux
- scorecard
- profitabilité
- earnings
- analystes
- secteurs
- courbe des taux
- performance relative

### `utils.py`
Rôle :
- formatage
- fonctions de scoring
- helpers de lisibilité

### `pages/`
Chaque page est maintenant isolée dans son propre fichier.

- `pages/home.py`
  page d'accueil simple avec boutons de navigation

- `pages/stock_analysis.py`
  vue détaillée d'une société

- `pages/market_overview.py`
  cockpit marché

- `pages/screener.py`
  filtrage de tickers

- `pages/relative_performance.py`
  comparaison de deux actifs

- `pages/watchlist.py`
  suivi local de tickers

---

## Ce Que L'Outil Fait Aujourd'hui

### 1. Home
Page volontairement simple :
- ticker rapide
- bouton d'ouverture de `Stock Analysis`
- boutons directs vers les autres outils

### 2. Stock Analysis
Fonctionnalités actuelles :
- recherche de ticker par nom ou symbole
- sélection intelligente du ticker
- prix actuel et variation
- scorecard synthétique
- ratings type Zacks
- valorisation
- taille et structure
- profitabilité
- croissance
- santé financière
- positionnement
- earnings et estimations
- consensus analystes
- comparaison avec les pairs (multiples, croissance, marges, levier, médiane) ; ratings relatifs aux pairs
- prix cibles
- transactions insiders
- analyse technique
- chandelier + MA20/50/200 + Bollinger + RSI + MACD

Points déjà sécurisés :
- gestion des `None` / `NaN`
- gestion plus robuste du calendrier earnings
- meilleure sélection du ticker exact
- protection contre les données Yahoo incomplètes

### 3. Market Overview
Menu "Marché" en haut : États-Unis, Europe, Asie. Les sections sans données pour une zone sont masquées (ex : courbe des taux hors US).

Organisation actuelle :

#### Indicateurs critiques
- Fear & Greed
- VIX
- momentum 1 mois du S&P 500
- % du breadth au-dessus de la MA200
- leadership QQQ vs SPY
- pente de courbe 10Y - 3M

#### Indices directeurs
- S&P 500
- Nasdaq 100
- Dow Jones
- Russell 2000

Pour chacun :
- niveau
- performance 1 jour
- performance 1 mois
- performance 3 mois
- tendance
- Bull Bear Power (BBP)

#### Volatilité & sentiment
- Fear & Greed
- VIX
- VIX 3M
- ratio VIX / VIX3M

#### Breadth & leadership
- % > MA50
- % > MA200
- advance / decline
- leadership growth vs broad market
- proxy small caps vs large caps

#### Taux & intermarket
- 3M
- 5Y
- 10Y
- 30Y
- spreads de courbe
- or
- dollar

#### Rotation sectorielle
- performance journalière des secteurs via ETFs XL*

#### Courbe des taux
- graphique de courbe US

### 4. Screener
Fonctionnalités actuelles :
- liste custom de tickers
- filtres simples
- tableau de résultats (tri selon le choix "Trier par")
- ouverture rapide d'un ticker dans `Stock Analysis`

### 5. Relative Performance
Fonctionnalités actuelles :
- comparaison de deux actions
- performance base 100
- ratio historique
- z-score du ratio
- signal simple de spread

Robustesse :
- protection si les historiques ne se recoupent pas assez

### 6. Watchlist
Fonctionnalités actuelles :
- ajout / suppression de tickers
- persistance locale JSON
- ouverture rapide vers `Stock Analysis`

---

## Ce Qui A Été Fait Récemment

### Valorisation sans profil Yahoo (2026-12-08)
- constat : sur Streamlit Cloud, Yahoo bloque souvent le profil (`.info`, quoteSummary) ; toute la valorisation passait alors en N/A
- `_fetch_derived_valuation()` dans `data.py` recalcule, depuis des endpoints qui restent ouverts (cours, nombre d'actions, comptes fundamentals-timeseries, dividendes) : capitalisation, P/E TTM, P/S, P/B, EV, EV/EBITDA, EV/CA, rendement du dividende, devise des comptes
- comptes 12 mois glissants (sinon dernier exercice), convertis dans la devise de cotation ; cours en pence ramené en livres ; change inconnu = pas de multiple plutôt qu'un multiple faux
- restent N/A sans profil : Forward P/E, PEG (ils demandent les estimations d'analystes)
- devise des comptes lue dans `currencyCode` (plusieurs lignes interrogées : une banque n'a pas de TotalRevenue) ; ex : Shell et HSBC cotés en pence, comptes en USD
- banques (pas d'EBITDA ni de trésorerie publiés) : pas de VE ni de VE/EBITDA
- écarts connus avec le profil Yahoo, vérifiés sur 7 titres : EBITDA = NormalizedEBITDA (inclut l'effet IFRS 16, Yahoo l'exclut) donc VE/EBITDA plus bas de ~20 % pour LVMH ou Airbus ; rendement = dividendes versés sur 12 mois glissants (Yahoo affiche un taux annualisé), écart possible si un solde ou un dividende spécial tombe dans la fenêtre

### P/E historique (2026-12-04)
- Stock Analysis : section "P/E historique" (périodes 1A / 3A / 5A / 10A / Max selon l'historique dispo), médiane, bande ±1 écart-type, plus haut / plus bas, percentile du P/E actuel
- méthode 1 (sociétés qui publient un BPA trimestriel ou semestriel chez Yahoo, ex : US, Allemagne) : cours / BPA 12 mois glissants, ~10 ans
- méthode 2 (sinon, ex : France, UK) : capitalisation / résultat net annuel publié (+ dernier résultat 12 mois glissants), ~4 ans ; publication supposée 75 j après la clôture
- cours ajustés des splits mais pas des dividendes ; pence convertis en £ ; comptes en autre devise convertis au change historique ; nombre d'actions lissé (points aberrants Yahoo)
- P/E négatifs (pertes) et > 150x retirés

### 2026-11-26

### Lot 4 : marchés par zone, pairs, ratings relatifs
- Market Overview : menu "Marché" États-Unis / Europe / Asie (`MARKET_REGIONS` dans `data.py`), vrais indices (plus d'ETF), un téléchargement groupé par zone
- Europe : 9 indices, 19 ETFs sectoriels Stoxx 600 (iShares, Xetra), EUR/USD, EUR/GBP, or, Brent ; Asie : 7 indices, USD/JPY, USD/CNY
- Yahoo n'a ni VSTOXX ni taux du Bund / JGB : hors US, la volatilité affichée est la volatilité réalisée 20 j de l'indice principal, et le sentiment est un proxy maison
- rotation sectorielle avec horizon 1J / 1M / 3M
- Stock Analysis : section "Comparaison avec les pairs" (6 pairs suggérés, modifiables, médiane, prime/décote)
- pairs suggérés = même industrie Yahoo + même zone + capitalisation la plus proche (convertie en devise commune) ; filtres : cotations secondaires, sociétés étrangères (pays du profil), doublons de classes d'actions
- ratings Value / Growth (Zacks-style) et scorecard Valorisation / Qualité / Croissance relatifs à la médiane des pairs ; seuils absolus seulement si pas de pairs (version en ligne)

### Lot 3 : finitions
- nouveau nom : Meridian (Equity Research)
- RSI calculé avec la méthode de Wilder (comme Bloomberg / TradingView)
- Screener : "52S%" n'est plus multiplié par 100 (Yahoo le renvoie déjà en %)
- Screener désactivé en ligne avec un message "Disponible en local uniquement"
- vérifié : la croissance du BPA à 18 % pour Apple et Thales est une coïncidence, pas un bug

### Lot 1 : données Yahoo
- yfinance 1.8.0, échecs Yahoo jamais mis en cache, un nouvel essai automatique
- Market Overview : un seul téléchargement groupé
- bandeau "Données partielles" quand Yahoo bloque le profil d'une société
- constat : Yahoo bloque Streamlit Cloud (429 / 401) pour les profils, consensus, earnings et le screener ; en local tout fonctionne

### Lot 2 : affichage et calculs
- devises : prix et montants dans la devise du titre (€, £, pence...), plus de "$" partout
- donnée absente = "N/A", jamais une note neutre (ratings, scorecard, marges)
- indices de Market Overview étiquetés avec leur ETF (prix de SPY, pas du S&P 500)
- surprise EPS en % (Yahoo la renvoie en décimal)
- signal insiders Net Buyer / Net Seller réparé (colonnes "Start Date" et "Text")
- Screener : "Europe" inclut le Royaume-Uni, le tri choisi est respecté
- montants négatifs formatés, code mort supprimé

## Fait Le 2026-04-22

### Design Bloomberg
- Thème complet refait : fond noir #060B14, accent orange #FF6600, font monospace
- Sidebar avec titre, barre orange sur page active
- Cards avec bordure top orange, boutons uppercase rectangulaires
- Suppression des gradients décoratifs → look terminal instit

### Page Home
- Refonte complète : header branding, barre ticker large, 5 cards navigation en grille
- Suppression du doublon "Stock Analysis"

### Stock Analysis
- Fix fallback prix yfinance : si `currentPrice` absent → `fast_info.last_price` → historique 2J

### Screener
- Univers dynamique via `yfinance.EquityQuery` + `screen()`
- Régions : Europe (avec UK), Europe ex-UK + pays individuels
- Filtrage post-API bonds (% dans nom), listings secondaires, market cap < 500M
- Tri par volume local pour marchés européens (évite les cross-listings US)
- Filtres avancés : P/E max, market cap min, perf 52S min, variation 1J min

### Infrastructure
- Projet publié sur GitHub : https://github.com/lelephant111/Meridian
- Déployé sur Streamlit Cloud (gratuit, URL publique)

---

## Limites Connues

### Source de données
Le projet dépend majoritairement de Yahoo Finance via `yfinance`.

Conséquences :
- certains champs changent de structure
- certaines données peuvent manquer
- certaines métriques sont approximatives ou indisponibles selon le ticker
- la fiabilité n'est pas celle d'un fournisseur institutionnel

### Market breadth
Le breadth actuel est un proxy basé sur grands ETFs indices/secteurs, pas encore sur tous les composants réels du S&P 500 ou du Nasdaq 100.

### Fear & Greed
Le projet tente de récupérer l'indice externe, sinon il utilise un proxy interne. C'est utile, mais ce n'est pas une mesure institutionnelle garantie.

### BBP
Le Bull Bear Power actuel est calculé de manière cohérente pour lecture rapide, mais il peut encore être enrichi par davantage de contexte de tendance.

### Pas de base de données
La persistance locale reste légère :
- watchlist en JSON
- pas d'historisation utilisateur
- pas d'alertes persistantes

---

## Ce Qui Est Bon À Savoir Pour Développer

### Principes à conserver
- `data.py` pour tout fetching
- `charts.py` pour tout graphique
- `ui.py` pour tout style partagé
- pages séparées dans `pages/`
- `app.py` minimal

### Règles importantes
- toujours gérer `None`, `NaN`, DataFrame vide
- mettre en cache avec `@st.cache_data`
- ne jamais mettre en cache un échec Yahoo : les fonctions `_fetch_*` (cachées) lèvent une erreur, les fonctions `get_*` (publiques) l'attrapent et renvoient une valeur vide
- Streamlit Cloud est souvent bloqué par Yahoo ("Too Many Requests") : afficher un message clair plutôt que des N/A silencieux
- les taux US Yahoo (^IRX, ^FVX, ^TNX, ^TYX) sont déjà en %
- ne pas faire de logique de données complexe directement dans les pages si elle peut vivre dans `data.py`
- garder l'interface lisible avant de la rendre plus “riche”

### Tests
- `pip install -r requirements-dev.txt` puis `python -m pytest -q`
- `tests/test_pages_smoke.py` fait tourner chaque page avec de fausses données, dans 2 scénarios : Yahoo OK et Yahoo bloqué
- `tests/test_logic.py` vérifie les calculs et formats (devises, N/A, tri, surprise EPS)
- lancer les tests avant chaque push

### Philosophie produit
Le but n'est pas de faire une app “jolie mais vide”.
Chaque bloc doit répondre à une question d'investisseur :
- le titre est-il cher ou bon marché ?
- la qualité est-elle bonne ?
- le marché est-il risk-on ou risk-off ?
- le momentum est-il favorable ?
- la thèse est-elle soutenue par les fondamentaux et le prix ?

---

## Roadmap Priorisée

### Priorité 1 — Très utile
- ajouter top gainers / losers sur `Market Overview`
- ajouter vrai put/call ratio si source fiable disponible
- ajouter calendar macro (Fed, CPI, NFP)
- ajouter upcoming earnings de grandes caps

### Priorité 2 — Forte valeur analytique
- ajouter export CSV au screener
- ajouter univers prédéfinis : S&P 500, Nasdaq 100, custom
- ajouter radar chart de comparaison
- ajouter heatmap sectorielle / facteurs
- ajouter signaux techniques plus propres dans `Market Overview`

### Priorité 3 — Qualité de vie
- alertes simples sur watchlist
- champs sauvegardés par session
- meilleure gestion des erreurs réseau
- messages utilisateur plus explicites

### Priorité 4 — Niveau supérieur
- intégration FRED pour données macro propres
- vraie base SQLite
- moteur d'alertes
- partage externe / déploiement web
- génération de synthèse IA structurée

---

## Idées D'Amélioration Par Page

### Stock Analysis
À ajouter ou améliorer :
- résumé d'investissement
- thèse bull / bear / risques
- qualité du cash-flow
- historique multi-années plus propre
- ownership institutionnel si source fiable

### Market Overview
À ajouter ou améliorer :
- put/call ratio
- top movers
- suivi earnings hebdo
- calendrier macro
- breadth plus institutionnel
- crédit / high yield spread
- commodities supplémentaires

### Screener
À ajouter ou améliorer :
- presets d'univers
- tri plus riche
- export CSV
- plus de filtres fondamentaux et techniques
- sauvegarde de screens

### Relative Performance
À ajouter ou améliorer :
- rolling z-score
- corrélation
- spread bands
- export image / rapport simple

### Watchlist
À ajouter ou améliorer :
- colonnes personnalisables
- alertes de prix
- classement automatique
- tags / notes personnelles

---

## Si On Veut Partager L'Outil Plus Tard

Techniquement faisable :
- déploiement Streamlit sur un serveur
- URL publique
- domaine

Mais avant cela il faudrait :
- renforcer la robustesse
- clarifier les dépendances de données
- sécuriser les sources externes
- gérer la montée en charge minimale

---

## Comment Travailler Sur Le Projet

Quand on modifie l'outil :
- avancer feature par feature
- garder le projet simple
- tester systématiquement le lancement
- vérifier les pages une par une
- privilégier une logique explicable plutôt qu'une “boîte noire”

Ce projet doit rester :
- pédagogique
- utilisable
- maintenable

---

## Résumé

Le projet n'est plus une simple base Streamlit.
C'est maintenant une application locale multi-pages structurée, avec :
- navigation latérale
- vraie page stock
- vrai cockpit marché
- screener
- comparaison relative
- watchlist
- thème visuel cohérent
- lancement local propre sans process caché en fond

Les prochaines améliorations les plus importantes sont surtout du côté :
- profondeur de données marché
- comparaison de peers
- calendrier macro / earnings
- signaux plus institutionnels
