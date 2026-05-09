# Inaya Assets

Datasets téléchargeables pour l'app [Inaya](https://github.com/itachiland/inaya).

## Structure des releases

- `v1.0.0-vocab` : bundles vocabulaire (Lite 48 mots / Standard 1500 mots TOEIC / Full 2101 mots)

L'app Inaya télécharge ces fichiers à la demande via **Settings → Datasets** (Phase 4).

## Bundles disponibles

| Bundle | Mots | Taille gz | Source |
|---|---|---|---|
| Lite | 48 | 6 KB | Embarqué dans l'APK (seed) |
| Standard | 1500 | 91 KB | NGSL + WordNet defs + CMU IPA + Tatoeba FR |
| Full | 2101 | 31 KB | NGSL complet (60K mots Phase 4b avec COCA réel) |

## Régénérer les bundles

Voir `tools/data_pipeline/` du repo principal Inaya.
