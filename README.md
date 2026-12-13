# NEXORA
# Conseiller MT5 — analyse et conseils expliqués pour le trading CFD

Application locale (Streamlit) qui lit tes graphiques dans **MetaTrader 5**, calcule un signal
(**ACHAT / VENTE / ATTENDRE**), te propose un plan (entrée, stop, objectif, taille de position)
et **t'explique chaque point du raisonnement**.

> Lecture seule : l'app ne passe **aucun ordre**. Ce n'est pas un conseil financier.
> Sur les CFD, la majorité des particuliers perdent de l'argent. Teste d'abord sur compte démo.

## Installation (Windows)

1. Installe Python 3.10+ 64 bits (si `pip` ne trouve pas `MetaTrader5`, prends Python 3.12).
2. Dans ce dossier :
   ```
   pip install -r requirements.txt
   ```
3. Ouvre **MetaTrader 5**, connecte-toi à ton compte (idéalement un compte démo pour commencer).
4. Lance l'app :
   ```
   streamlit run app.py
   ```
5. Dans la barre latérale : « Se connecter » (la connexion est tentée automatiquement au démarrage),
   choisis un symbole et une unité de temps.

Mac / Linux : le module MetaTrader5 n'existe pas, utilise le mode « Démo » pour tester l'interface.

## Comment ça marche (et pourquoi c'est explicable)

Chaque règle donne des points (+ haussier / − baissier) **avec une explication** ; le score est leur somme.

| Règle | Max | Rôle |
|---|---|---|
| Tendance (EMA 20/50/200) | ±3 | Aller dans le sens de la tendance de fond |
| Momentum (MACD) | ±2 | L'élan se renforce-t-il ou s'essouffle-t-il ? |
| RSI | ±1 | Surachat/survente, ignoré en forte tendance |
| Bandes de Bollinger | ±1 | Prix étiré (range) ou qui « longe » la bande (tendance) |
| Supports / résistances | ±1 | Proximité d'un niveau déjà défendu |
| Unité de temps supérieure | ±1,5 | Filtre : ne pas lutter contre le grand courant |
| ADX | 0 | Régime : tendance ou range ? Ajuste le poids des autres règles |

Signal si |score| ≥ seuil (3,5 par défaut). Stop = 1,5 × ATR, objectif = 2 × le risque,
taille = perte au stop égale à X % du capital (1 % par défaut).

Le **backtest** rejoue ces règles sur l'historique chargé (hypothèses prudentes) pour vérifier
si le système aurait vraiment marché sur ton instrument et ton unité de temps.

## Fichiers

- `app.py` : interface
- `analyzer.py` : indicateurs, règles, plan de trade, taille de position
- `backtest.py` : backtest
- `mt5_connector.py` : lecture MT5 + source de démo simulée

## Pistes d'évolution

Ajouter/modifier des règles dans `score_at()` (analyzer.py), journal de tes trades réels
(`mt5.history_deals_get`), alertes (Telegram/e-mail), calendrier économique.
