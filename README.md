# Démo Sauvegarde — restic

Sauvegardes chiffrées et incrémentales avec restic : snapshots horodatés,
restauration d'un fichier perdu après incident, rotation des versions et
statistiques du dépôt.

## Prérequis

- `restic` : `sudo apt install restic` ou binaire sur https://restic.net
- un dossier de données à sauvegarder (ici `data/`)

## Lancer la démo

```bash
export RESTIC_REPOSITORY="$PWD/repo"
export RESTIC_PASSWORD="ApMf-2026-backup"

# Initialiser le dépôt
restic init

# Sauvegarde
restic backup data/

# Lister les snapshots
restic snapshots

# Restauration après « incident » (fichier perdu)
restic restore latest --target /tmp/restaure

# Statistiques
restic stats
```

## Contenu

- `data/nginx.conf`, `data/nginx-ssl.conf` — configs de test sauvegardées
- `data/htdocs/index.html` — site de test

Le dépôt chiffré (`repo/`) et le binaire restic ne sont **pas** versionnés.
