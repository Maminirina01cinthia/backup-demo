# Démo Sauvegarde — restic

Sauvegardes **chiffrées et incrémentales** avec restic : snapshots
horodatés, **restauration d'un fichier perdu après incident**, rotation
des versions et statistiques du dépôt.

## Prérequis

| Outil | Installation |
|---|---|
| restic | `sudo apt install restic` **ou** binaire : https://restic.net |
| (optionnel) un site à sauvegarder | inclus : `data/` |

## Démarrage rapide

```bash
git clone https://github.com/Maminirina01cinthia/backup-demo.git
cd backup-demo

# Variables d'environnement (valeurs de démo)
export RESTIC_REPOSITORY="$PWD/repo"
export RESTIC_PASSWORD="ApMf-2026-backup"
```

## Pas à pas

### 1. Initialiser le dépôt

```bash
restic init
```

### 2. Première sauvegarde

```bash
restic backup data/
```

Sortie : `snapshot <id> saved`.

### 3. Lister les snapshots

```bash
restic snapshots
```

### 4. Simuler un incident : « perte » d'un fichier

```bash
# On supprime un fichier (comme un ransomware / une erreur humaine)
rm data/htdocs/index.html
```

### 5. Restaurer après incident

```bash
# Restaurer tout le dernier snapshot dans un dossier temporaire
restic restore latest --target /tmp/restaure

# Vérifier
cat /tmp/restaure/data/htdocs/index.html

# Optionnel : remettre en place
cp /tmp/restaure/data/htdocs/index.html data/htdocs/index.html
```

### 6. Restauration ciblée (un seul fichier)

```bash
# Trouver l'id du snapshot
restic snapshots

# Restaurer uniquement un fichier
restic restore <SNAPSHOT_ID> --target /tmp/restaure --include /data/htdocs/index.html
```

### 7. Statistiques du dépôt

```bash
restic stats
```

### 8. Oublier d'anciens snapshots (rotation)

```bash
# Garder les 5 plus récents
restic forget --keep-last 5
restic prune
```

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `data/nginx.conf` | Config nginx de test (sauvegardée) |
| `data/nginx-ssl.conf` | Variante SSL |
| `data/htdocs/index.html` | Site de test à « perdre » puis restaurer |

**Non versionnés** (générés) : `repo/` (dépôt chiffré), `/tmp/restaure/`.

## Sécurité

- Le dépôt est chiffré avec `RESTIC_PASSWORD` — **ne pas la perdre**, sinon
  données irrécupérables.
- En production : stocker le mot de passe dans un gestionnaire (pass,
  vault), et copier `repo/` vers un stockage externe (`restic copy`).

## Dépannage

| Problème | Solution |
|---|---|
| `restic : command not found` | `sudo apt install restic` |
| `unable to open config file` | Oublier `restic init` ou mauvais `RESTIC_REPOSITORY` |
| `wrong password` | `RESTIC_PASSWORD` différent de celui de `init` |
| `repository does not exist` | Relancer `restic init` |
| `no such file` au restore | Vérifier l'id : `restic snapshots` |
