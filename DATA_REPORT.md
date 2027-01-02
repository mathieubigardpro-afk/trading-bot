# DATA_REPORT — données marché du bot de paper trading

Généré le 2027-01-02T11:57:58.367108+00:00 (durée de génération : 317s).

Cette branche (`market-data`) est entièrement régénérée à chaque exécution de `tools/fetch_data.py` (voir `.github/workflows/fetch-data.yml`) — son historique git n'a pas de valeur en soi, seul le contenu du dernier commit compte.

## Sources

- Crypto horaire : archives bulk Binance (`https://data.binance.vision/data/spot/monthly/klines/{PAIR}/1h/{PAIR}-1h-{YYYY-MM}.zip`), complétées pour le mois en cours via l'API publique (`https://api.binance.com/api/v3/klines`).
- Actions (S&P 100) et ETF, quotidien, prix ajustés : primaire yfinance (yf.download / yf.Ticker.history, period=max, interval=1d, auto_adjust=True) ; repli par ticker stooq.com (`https://stooq.com/q/d/l/?s={ticker}.us&i=d`, User-Agent navigateur, séquentiel, pause >= 1.0s/requête) — utilisé uniquement si yfinance échoue pour un ticker.
- Funding rate perpétuels (futures USDT-M) : archives bulk (`https://data.binance.vision/data/futures/um/monthly/fundingRate/{PAIR}/{PAIR}-fundingRate-{YYYY-MM}.zip`), complétées via l'API publique (`https://fapi.binance.com/fapi/v1/fundingRate`).
- Klines perpétuelles 1h (futures USDT-M) : archives bulk (`https://data.binance.vision/data/futures/um/monthly/klines/{PAIR}/1h/{PAIR}-1h-{YYYY-MM}.zip`), complétées via l'API publique (`https://fapi.binance.com/fapi/v1/klines`).

## Crypto

- Fenêtre d'archive : 2022-01 → 2026-12 (+ complément mois courant — et mois de queue manquants, backlog #18 — via API).
- Fenêtre de complétude obligatoire (sinon exclusion) : depuis 2023-07.
- **0 paire(s) incluse(s)**, **30 exclue(s)**.

### Exclusions crypto (trace du biais du survivant)

- **AAVE** (`AAVEUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ADA** (`ADAUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ALGO** (`ALGOUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **APT** (`APTUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ARB** (`ARBUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ATOM** (`ATOMUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **AVAX** (`AVAXUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **BCH** (`BCHUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **BNB** (`BNBUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **BTC** (`BTCUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **DOGE** (`DOGEUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **DOT** (`DOTUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ETC** (`ETCUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ETH** (`ETHUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **FIL** (`FILUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **HBAR** (`HBARUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **ICP** (`ICPUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **INJ** (`INJUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **LINK** (`LINKUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **LTC** (`LTCUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **MANA** (`MANAUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **NEAR** (`NEARUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **OP** (`OPUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **SAND** (`SANDUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **SOL** (`SOLUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **TRX** (`TRXUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **UNI** (`UNIUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **VET** (`VETUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **XLM** (`XLMUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)
- **XRP** (`XRPUSDT`) : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-12] : 1 mois manquant(s) (2026-12) — exclu (complément API en queue tenté : 0 bougies, mois 2026-12 non couvert)

## Actions (S&P 100)

- **103 ticker(s) OK**, **1 échoué(s)/vide(s)**.
- Répartition par source : {'yfinance': 103, 'FAILED': 1}.

### Tickers actions en échec

- **BK** (source tentée : FAILED) : ERROR — yfinance et stooq (repli) ont tous deux échoué — dernière erreur stooq: réponse stooq vide/invalide (ticker inconnu, ou blocage/rate limiting persistant)

## ETF

- **18 ticker(s) OK**, **0 échoué(s)/vide(s)**.
- Répartition par source : {'yfinance': 18}.

## Funding rate (perpétuels USDT-M)

- Fenêtre d'archive : 2022-01 → 2026-12 (+ complément mois courant via API).
- Seuil de flag |funding_rate| > 3% (conservé dans les données, jamais supprimé — journalisé ci-dessous).
- **30 paire(s) incluse(s)**, **0 exclue(s)**.

### Paires funding incluses

| Symbole | Paire | Lignes | Début | Fin |
|---|---|---|---|---|
| AAVE | AAVEUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ADA | ADAUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ALGO | ALGOUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| APT | APTUSDT | 4606 | 2022-10-18T16:00:00+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ARB | ARBUSDT | 4139 | 2023-03-23T08:00:00.001000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ATOM | ATOMUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| AVAX | AVAXUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| BCH | BCHUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| BNB | BNBUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| BTC | BTCUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| DOGE | DOGEUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| DOT | DOTUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ETC | ETCUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ETH | ETHUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| FIL | FILUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| HBAR | HBARUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| ICP | ICPUSDT | 4749 | 2022-09-01T00:00:00.012000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| INJ | INJUSDT | 4795 | 2022-08-16T16:00:00+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| LINK | LINKUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| LTC | LTCUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| MANA | MANAUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| NEAR | NEARUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| OP | OPUSDT | 5024 | 2022-06-01T08:00:00.011000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| SAND | SANDUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| SOL | SOLUSDT | 5553 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| TRX | TRXUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| UNI | UNIUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| VET | VETUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| XLM | XLMUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |
| XRP | XRPUSDT | 5478 | 2022-01-01T00:00:00.006000+00:00 | 2026-12-31T16:00:00.001000+00:00 |

## Klines perpétuelles (futures USDT-M, horaire)

- Fenêtre d'archive : 2022-01 → 2026-12 (+ complément mois courant via API).
- **30 paire(s) incluse(s)**, **0 exclue(s)**.

### Paires perp incluses

| Symbole | Paire | Lignes | Début | Fin |
|---|---|---|---|---|
| AAVE | AAVEUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ADA | ADAUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ALGO | ALGOUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| APT | APTUSDT | 36838 | 2022-10-19T02:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ARB | ARBUSDT | 33105 | 2023-03-23T15:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ATOM | ATOMUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| AVAX | AVAXUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| BCH | BCHUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| BNB | BNBUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| BTC | BTCUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| DOGE | DOGEUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| DOT | DOTUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ETC | ETCUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ETH | ETHUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| FIL | FILUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| HBAR | HBARUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| ICP | ICPUSDT | 43198 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| INJ | INJUSDT | 38350 | 2022-08-17T02:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| LINK | LINKUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| LTC | LTCUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| MANA | MANAUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| NEAR | NEARUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| OP | OPUSDT | 40186 | 2022-06-01T14:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| SAND | SANDUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| SOL | SOLUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| TRX | TRXUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| UNI | UNIUSDT | 43824 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| VET | VETUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| XLM | XLMUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |
| XRP | XRPUSDT | 43704 | 2022-01-01T00:00:00+00:00 | 2026-12-31T23:00:00+00:00 |

## Format des fichiers

`data/{crypto,equities,etf,perp}/{SYMBOLE}.csv.gz` — colonnes `timestamp,open,high,low,close,volume`, `timestamp` en ISO8601 UTC, dédoublonné et trié par ordre croissant. Crypto/perp = bougies horaires ; actions/ETF = bougies journalières.
`data/funding/{SYMBOLE}.csv.gz` — colonnes `timestamp,funding_rate` (+ `funding_interval_hours` si disponible pour ce symbole, colonne absente sinon), `timestamp` en ISO8601 UTC, dédoublonné et trié par ordre croissant. Les funding rates extrêmes (|taux| > seuil) sont conservés et flaggés, jamais supprimés.

## Anomalies de données (actions/ETF)

Scan automatique (`tools/check_data_anomalies.py`, backlog P0#11) : **19 anomalie(s)** sur 121 fichier(s) (equities, etf). Détail : `DATA_ANOMALIES.md` / `anomalies.json`. Journal de revue humaine — aucune donnée n'est corrigée ni exclue par ce scan.
