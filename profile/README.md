# PasDeVélib

**App citoyenne qui prédit la disponibilité des stations Vélib' à Paris.**

1&nbsp;500 stations · prédictions à 30&nbsp;min · zéro pub · zéro tracking

[pasdevelib.fr](https://pasdevelib.fr) · [Contribuer](https://pasdevelib.fr/contributions)

---

## Ce que tu trouveras ici

### [`pasdevelib-bot`](https://github.com/pasdevelib/pasdevelib-bot)

Bot Python qui collecte l'état des ~1&nbsp;500 stations Vélib' toutes les 5 minutes via l'API GBFS publique, enrichit avec la météo Open-Meteo, et calcule des prédictions via la méthode des journées analogues (k-NN temporel).

Tourne entièrement sur **GitHub Actions**. Les données sont stockées dans **GitHub Releases** (parquet). Zéro serveur, zéro base de données.

## Stack

Python · pandas · pyarrow · GitHub Actions · GitHub Releases

## Licence

Code publié sous **PolyForm Noncommercial 1.0.0** — utilisation libre à des fins non commerciales.

Les données Vélib' Métropole sont publiées sous licence **ODbL** par Vélib' Métropole.
PasDeVélib n'est pas affilié à Vélib' Métropole ni à Smovengo.
