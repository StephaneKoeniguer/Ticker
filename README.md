# Ticker

**Tous ses investissements suivis au même endroit.**

🚧 **En développement** · mise en ligne prévue en version gratuite · 🇫🇷 🇬🇧

![Vue d'ensemble du patrimoine](docs/01-patrimoine.png)

---

## Le problème

Quand on investit à plusieurs endroits (PEA, compte-titres, assurance vie, crypto, crowdlending…), on n'a jamais de vue d'ensemble.
On finit par tenir un tableur à la main : les cours ne sont jamais à jour, les devises se mélangent et on ne sait plus vraiment où on en est.

## La solution

Ticker rassemble le portefeuille dans une seule application : les cours sont mis à jour automatiquement, tout est converti dans la devise de référence, et des graphiques montrent l'évolution du capital.
Pour ceux qui tradent, un module dédié permet de structurer ses stratégies, de maîtriser son risque et de mesurer ses performances.

![Détail d'un portefeuille](docs/02-portefeuille.png)

## Fonctionnalités

### Gratuit
- 📈 **Suivi de portefeuille** : positions, PRU, valeur de marché, plus-values, dividendes ; cours mis à jour automatiquement
- 🧾 **Synthèse du patrimoine** : bilan année par année (versements, retraits, plus-value, performance) et répartition par type de placement
- 💱 **Multi-devises** : taux de change récupérés chaque jour et valeur recalculée dans la devise de référence
- 🤝 **Crowdlending et immobilier** : cycle de vie du capital (capital en cours, capital remboursé, intérêts reçus)
- 📝 **Notes** associées aux comptes et aux positions
- 🌍 **Multilingue** (français, anglais), **thème clair / sombre**, **responsive**

![Graphiques du portefeuille boursier](docs/03-graphiques.png)

![Synthèse année par année](docs/04-synthese.png)

![Immobilier et crowdlending](docs/05-immobilier-crowdlending.png)

### Premium : module trading
Le module est réservé aux comptes de type trading. Il est pensé pour rester **simple à prendre en main** : peu de champs à saisir, l'essentiel d'abord.
- 📓 **Journal de trading** : un trade correspond à une ligne, avec le montant réellement payé au courtier
- 🎯 **Setups et stratégies** : préparer un trade (sens, entrée, stop, objectif, ratio R:R), puis l'exécuter en un clic ; stratégies réutilisables
- 📐 **Gestion du risque** : capital de référence et pourcentage maximum engagé par trade, avec alerte en cas de dépassement
- 📊 **Performance** : résultat net, taux de réussite, profit factor, drawdown maximal, résultat cumulé et résultat par mois

![Journal de trading : setups](docs/06-journal-trading.png)

![Stratégies de trading](docs/07-strategies.png)

![Performance du trading](docs/08-performance.png)

### Formule avancée *(en cours)*
- 🔌 **Connexion aux courtiers** : rapprochement des positions Saxo avec Ticker, puis Interactive Brokers ; à terme, positions et montants récupérés automatiquement
- 🤖 **Assistant IA** *(à venir)* : aide à l'analyse et à la décision, intégrée au module trading

![Rapprochement des positions Saxo](docs/09-rapprochement-saxo.png)

### Administration
- 🛠️ **Back-office d'administration maison** (à la place d'EasyAdmin) : utilisateurs, abonnements, sociétés, secteurs, cryptos, devises
- 📊 **Tableau de bord** : inscriptions, abonnements Premium, cours non mis à jour…
- ⏱️ **Tâches planifiées** pilotées depuis le back-office : cours des actions et des cryptos, taux de change, snapshots du patrimoine

![Tableau de bord d'administration](docs/10-admin-dashboard.png)

![Tâches planifiées](docs/11-admin-taches-planifiees.png)

## Architecture

### Récupération des cours de marché
Des **tâches planifiées** récupèrent les cours d'environ **200 valeurs** via l'API Twelvedata, qui limite à **8 appels par minute et 800 par jour**.
- Architecture **client / DTO / provider** (namespace `App\MarketData`), qui permet de changer de fournisseur sans toucher au métier
- Vérification en base avant chaque appel et horaires choisis pour ménager le quota

### Taux de change
Récupération quotidienne des paires standards, avec une mise à jour en place (**upsert**) plutôt qu'un historique inutile.

### Connexions externes
Chaque service externe se trouve derrière une **interface**, avec des **DTOs** qui isolent les données externes du modèle interne :
- **Courtiers** : Saxo (rapprochement des positions), puis Interactive Brokers
- **Banque** : `BankingClientInterface`, avec `LinxoClient` comme première implémentation

### Organisation du code
Découpage **par domaine** (`App\Account`, `App\Trading`, `App\MarketData`, `App\Banking`…) plutôt que par type technique, pour que chaque fonctionnalité reste lisible et indépendante.

## Stack technique

- **Back-end** : PHP · Symfony · Doctrine
- **Front-end** : Twig · Bootstrap (thème Skote) · Chart.js
- **Base de données** : MySQL
- **Environnement** : Docker
- **Tests** : PHPUnit
- **API externes** : Twelvedata (cours), service de taux de change, Saxo (courtier), Linxo (banque)

## Choix techniques

- **Interfaces devant chaque service externe** (cours, banque, courtiers) : un fournisseur s'ajoute ou se remplace sans réécrire la logique métier, et le code se teste facilement
- **Respect des quotas API dès la conception** : les données déjà en base ne sont jamais redemandées
- **Enums PHP natives** pour les statuts et les directions : des valeurs typées plutôt que des chaînes libres
- **Back-office maison plutôt qu'EasyAdmin** : plus de contrôle sur les statistiques, les tâches planifiées et les actions propres au projet
- **Modèle par formules dès la conception** (gratuit, premium, avancée) : les droits d'accès sont prévus dès le départ, pas ajoutés après coup

## Feuille de route

- [x] Suivi de portefeuille, cours automatiques, multi-devises
- [x] Synthèse du patrimoine et graphiques
- [x] Multilingue, thème clair / sombre, responsive
- [x] Back-office d'administration maison et tâches planifiées
- [x] Module trading : journal, setups, stratégies, gestion du risque, performance
- [ ] Connexion aux courtiers : Saxo (en cours), puis Interactive Brokers
- [ ] Mise en ligne de la V1 (gratuite)
- [ ] Intégration bancaire Linxo
- [ ] Assistant IA
- [ ] Paiement et abonnements
