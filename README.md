# Données de Maxime

Enregistrements IMU d'un MPU6050 relié à une XIAO ESP32-S3, échantillonnés à **100 Hz**.

| Classe | Répétitions |
|---|---|
| cercle | 200 |
| eclair | 200 |
| expe | 200 |
| huit | 200 |
| triangle | 200 |

## Organisation

`<classe>/maxime_<classe>_<n>_echantillon.csv` : une répétition par fichier, soit 2 s et 200 lignes.

Colonnes : `t_ms, ax_g, ay_g, az_g, gx_dps, gy_dps, gz_dps` (`t_ms` en ms depuis le début de la répétition).

Repère : après alignement, la gravité au début de chaque répétition est sur +Z (repère d'origine de la baguette : x vers la gauche, y vers le haut, z vers l'avant).

## Normalisation

Les valeurs sont normalisées **en commun sur tout le dataset**, en suivant les recommandations de `data_aude` :

1. écrêtage à ±2 g et ±250 °/s (plages des autres capteurs de l'équipe ; le mien mesure jusqu'à ±8 g et ±2000 °/s) ;
2. alignement sur la gravité de départ : chaque répétition est tournée pour que la moyenne de l'accélération des 10 premières mesures (0,1 s) pointe vers +Z ; la même rotation est appliquée au gyroscope ;
3. z-score par axe avec une seule moyenne et un seul écart-type, calculés sur les 1000 fichiers : z = (x − moyenne) / écart-type.

Les moyennes et écarts-types sont dans `normalization.json`, au même format que sur `data_paco`. Sur l'ensemble du dataset, chaque axe a une moyenne de 0 et une variance de 1.

## À savoir

- Chaque classe contient de vrais gestes enregistrés et des gestes synthétiques fabriqués à partir de ces vrais gestes.
- Pas de classe `bruit`.
