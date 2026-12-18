# AlphaCopy Terminal PRO

**AlphaCopy Terminal PRO** est un tableau de bord de **Copy Trading & d'analyse de confluence CEX + On-Chain** conçu dans un seul fichier autonome (`index.html`). Il s'inspire des interfaces de copy trading des plateformes majeures (**Binance, Bybit, Bitget, OKX**) tout en se connectant en direct aux flux de prix **Hyperliquid Mainnet** (WebSocket + REST).

---

## ✨ Fonctionnalités principales

- **Flux de prix live unique (Hyperliquid Mainnet)**
  - Connexion directe via `metaAndAssetCtxs`, `allMids` et WebSocket `wss://api.hyperliquid.xyz/ws`.
  - Indicateur d'état en temps réel (`WS LIVE`, `REST LIVE`, `FALLBACK`) avec affichage de la latence et horodatage de dernière mise à jour.
  - Recalcul instantané de l'exposition, des positions actives et des PnL latents à partir d'une source de prix unique.

- **Top 50 Lead Traders (CEX + DEX)**
  - Classement complet de 50 traders répartis sur **Binance, Bybit, Bitget, OKX, Hyperliquid DEX et GMX v2 DEX**.
  - Bascule d'affichage **Cartes CEX** (avec sparklines Chart.js et jauges de slots copieurs) / **Tableau**.
  - Filtres par plateforme, style de trading (*Macro, Swing, Scalping, Momentum, Trend, Breakout, Mean Reversion, Stat Arb, Delta Neutral*), recherche instantanée et pagination (`12 / 24 / 50 par page`).
  - **Historique jusqu'à 12 mois** (`7j`, `30j`, `90j`, `180j`, `12M`) recalculant dynamiquement **ROI, PnL, Win Rate, Max Drawdown, Sharpe et sparklines**.

- **Entrée Conseillée (Confluence TOP 50 + On-Chain)**
  - Agrégation du biais pondéré des **50 traders** avec affichage du ratio Long / Short (`X / 50 leaders`).
  - 4 validations On-Chain intégrées : *Funding Rate*, *Open Interest 24h*, *Exchange Netflows* et *Risque de liquidation*.
  - Calcul automatique des niveaux d'entrée, **Stop-Loss**, **Take-Profit**, ratio **R:R** et levier suggéré.

- **Graphique Cours Live & Consensus**
  - Double axe Y affichant simultanément le **cours live** et le **% de Consensus Long du TOP 50**.
  - Filtre de période permettant de dézoomer de **Live** jusqu'à **12M** (`Live`, `7j`, `30j`, `90j`, `180j`, `12M`).

- **Modale de profil & Backtest**
  - Fiche détaillée pour chaque trader au clic (KPIs clés, courbe de performance, positions actives et historique récent).
  - Onglet **Backtest & Historique** avec comparaison face à BTC et chargement des vrais `userFills` Hyperliquid lorsque le trader possède une adresse `0x`.

- **Positions Live, Simulation de Copie & Alertes Whales**
  - Suivi des positions ouvertes avec **heure exacte d'ouverture et âge relatif**.
  - Modale de réplication simulée calculant l'exposition notionnelle, le slippage estimé, les frais et le *Profit Share*.
  - Tiroir latéral d'**Alertes Whales** avec filtrage par taille minimale et alerte sonore optionnelle.

---

## 🚀 Déploiement rapide

### Option 1 : En local
1. Téléchargez `index.html`.
2. Double-cliquez sur le fichier pour l'ouvrir dans n'importe quel navigateur moderne (Chrome, Edge, Firefox, Safari).

### Option 2 : GitHub Pages (Lien HTTPS permanent)
1. Créez un dépôt public sur GitHub et importez `index.html` et `README.md` à la racine.
2. Allez dans **Settings → Pages → Build and deployment**.
3. Sélectionnez la branche **`main`** et le dossier **`/ (root)`**, puis cliquez sur **Save**.
4. Votre terminal sera accessible en permanence à l'adresse :
   ```text
   https://<votre-pseudo>.github.io/<nom-du-depot>/
   ```

---

## 🛠️ Stack technique

- **HTML5 / CSS3 natif** (Design system institutionnel sombre, sans framework CSS externe).
- **JavaScript Vanilla (ES6+)** dans un fichier unique autonome.
- **[Chart.js 4.4.1](https://www.chartjs.org/)** pour les graphiques de consensus, sparklines et backtests.
- **API Hyperliquid Mainnet** (`POST https://api.hyperliquid.xyz/info` & `wss://api.hyperliquid.xyz/ws`).

---

## ⚠️ Avertissement

Cet outil est fourni à des fins d'analyse, de visualisation et de **simulation (paper trading)**. Les données de profils CEX/DEX agrégées côté client ne constituent pas un conseil financier. Pour historiser des séries CEX (Binance, Bybit, Bitget, OKX) sans limite CORS sur 12 mois, il est recommandé d'ajouter un backend proxy dédié.