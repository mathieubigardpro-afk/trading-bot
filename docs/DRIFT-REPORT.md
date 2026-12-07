# DRIFT-REPORT.md — Moniteur de dérive (backtest vs vécu)

*Généré automatiquement par `tools/weekly_maintenance.py` le 2026-12-07T03:12:07.190397+00:00. Ce document NE PREND AUCUNE DÉCISION — il signale. Les décisions de promotion, rétrogradation ou mort appartiennent exclusivement à une session de recherche hebdomadaire humaine, suivant `docs/PROMOTION-RULES.md`.*

## 1. Moniteur de dérive par stratégie

Compare les métriques VÉCUES (journaux `state/wallets/*/`) aux métriques OOS de référence (`docs/RESEARCH-REGISTRY.json`, elles-mêmes issues des `results.json` des backtests audités). Verdict classé selon les seuils chiffrés des RÈGLES DE MORT de `docs/PROMOTION-RULES.md` (§2.1/§2.2 pour les candidates en incubation, §3.1/§3.2 pour les stratégies actives).

| Stratégie | Wallet | Statut | Jours observés | Sharpe vécu | Sharpe attendu | DD vécu | DD attendu | Verdict |
|---|---|---|---|---|---|---|---|---|
| dual_momentum_etf | prudent | active | 122 | -0.84 | 0.65 | 4.9% | 27.6% | **ALERTE** |
| quasi_passif_crypto | prudent | active | 122 | 0.06 | 0.81 | 0.5% | 8.4% | **SURVEILLER** |
| xs_momentum_sp100 | equilibre | active | 122 | -0.42 | 0.82 | 3.9% | 50.3% | **SURVEILLER** |
| dual_momentum_etf | equilibre | active | 122 | -0.05 | 0.65 | 2.0% | 27.6% | **ALERTE** |
| quasi_passif_crypto | equilibre | active | 122 | -0.06 | 0.28 | 1.0% | 27.3% | **SURVEILLER** |
| xs_momentum_sp100 | agressif | active | 122 | -0.71 | 0.82 | 4.3% | 50.3% | **SURVEILLER** |
| quasi_passif_crypto | agressif | active | 122 | -0.02 | 0.07 | 3.8% | 56.4% | **SURVEILLER** |

### Détail des raisons

- **dual_momentum_etf** (prudent, active) — **ALERTE**
  - Sharpe roulant 60j négatif depuis 40j consécutifs (seuil §3.1 : 30j) — seuil de rétrogradation dépassé
- **quasi_passif_crypto** (prudent, active) — **SURVEILLER** _(antécédent hors §3, cf. PROMOTION-RULES.md §5 — informatif)_
  - Sharpe roulant 60j négatif depuis 9j (sous le seuil d'alerte 30j)
- **xs_momentum_sp100** (equilibre, active) — **SURVEILLER** _(antécédent hors §3, cf. PROMOTION-RULES.md §5 — informatif)_
  - Sharpe roulant 60j négatif depuis 24j (sous le seuil d'alerte 30j)
- **dual_momentum_etf** (equilibre, active) — **ALERTE**
  - Sharpe roulant 60j négatif depuis 34j consécutifs (seuil §3.1 : 30j) — seuil de rétrogradation dépassé
- **quasi_passif_crypto** (equilibre, active) — **SURVEILLER** _(antécédent hors §3, cf. PROMOTION-RULES.md §5 — informatif)_
  - Sharpe roulant 60j négatif depuis 18j (sous le seuil d'alerte 30j)
- **xs_momentum_sp100** (agressif, active) — **SURVEILLER** _(antécédent hors §3, cf. PROMOTION-RULES.md §5 — informatif)_
  - Sharpe roulant 60j négatif depuis 24j (sous le seuil d'alerte 30j)
- **quasi_passif_crypto** (agressif, active) — **SURVEILLER** _(antécédent hors §3, cf. PROMOTION-RULES.md §5 — informatif)_
  - Sharpe roulant 60j négatif depuis 6j (sous le seuil d'alerte 30j)

*Note : `xs_momentum_sp100`, `dual_momentum_multiclasse_etf` et `quasi_passif_crypto` sont un antécédent explicitement HORS du cadre formel §3 de `PROMOTION-RULES.md` (cf. §5) — leur verdict ci-dessus reste informatif (« si cette règle s'appliquait ») et ne déclenche aucune rétrogradation automatique.*

*Référence `quasi_passif_crypto` = retest walk-forward AUDITÉ du 2026-08-10 (`quasi_passif_crypto_wf_retest`, audit adversarial indépendant `isSound=true`) : Sharpe attendu 0.808 (prudent BTC+ETH) / 0.283 (équilibré 6 majors) / 0.069 (agressif 11 diversifié) ; DD attendu 8.4% / 27.3% / 56.4%. Les chiffres d'origine NON AUDITÉS du registre (Sharpe 1.24/1.47/1.49, MaxDD 8.0/16.4/33.4) sont explicitement discrédités par ce retest et ne servent PLUS de référence ci-dessus (backlog #15, session #6 — cf. `docs/RESEARCH-LOG.md` et `DRIFT_REFERENCE_OVERRIDES` dans `tools/weekly_maintenance.py`).*

## 2. Recalibrage encadré — quasi-passif crypto

Rafraîchissement des données de marché (`tools/fetch_data.py --only crypto`) : **OK**.

Grille pré-enregistrée (`docs/RECALIBRATION-SPEC.md`) : `REGIME_SMA_DAYS ∈ [150, 175, 200, 225, 250]` (seuil de changement : amélioration OOS relative > 10%).

_Recalibrage SAUTÉ : données insuffisantes ou indisponibles ce cycle (['AVAX', 'BTC', 'DOGE', 'ETH', 'LINK', 'SOL'])._
_Raison d'exclusion par symbole (`tools/fetch_data.py`) : AVAX : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert); BTC : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert); DOGE : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert); ETH : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert); LINK : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert); SOL : historique incomplet sur la fenêtre de complétude requise [2023-07 .. 2026-11] : 1 mois manquant(s) (2026-11) — exclu (complément API en queue tenté : 0 bougies, mois 2026-11 non couvert)._
