# TODO — `arrera-release` : Synchronisation avec l'écran de fin `arrera-finish-dialog.py` & `GRUB_DEFAULT=saved` pour CachyOS

Ce document détaille les derniers ajustements à appliquer dans `arrera-release` pour accompagner les évolutions d'`arrera-installer` (écran de fin d'installation à 3 boutons) et d'`arrera-blue-lynx` (bascule sur le noyau CachyOS).

---

## 1. Ajustements dans `kickstarts/base/installer.ks`

### [x] A. Passer `GRUB_DEFAULT=saved` dans `/etc/default/grub`
- **Fichier** : [kickstarts/base/installer.ks](file:///Users/baptistep/Documents/arrera-blue/arrera-release/kickstarts/base/installer.ks#L558)
- **Action** :
  - Remplacer `GRUB_DEFAULT=0` par **`GRUB_DEFAULT=saved`** dans le `/etc/default/grub` généré par `arrera-postinstall.sh`, afin que `grubby --set-default` (utilisé par `arrera-blue-lynx` pour activer CachyOS) soit pris en compte par GRUB2.

### [x] B. Synchroniser le `settings.conf` de secours et le nettoyage post-installation avec `arrera-finish-dialog.py`
- **Fichier** : [kickstarts/base/installer.ks](file:///Users/baptistep/Documents/arrera-blue/arrera-release/kickstarts/base/installer.ks)
- **Actions** :
  1. Dans `%packages` ([installer.ks](file:///Users/baptistep/Documents/arrera-blue/arrera-release/kickstarts/base/installer.ks#L13-L29)), ajouter `python3-gobject` et `gtk3` pour garantir l'affichage de `arrera-finish-dialog.py` (et `arrera-wifi-setup.py`) sous `cage` même sur l'ISO Live **Server** (qui n'inclut pas `desktop.ks`).
  2. À l'étape `[8/8]` ([installer.ks](file:///Users/baptistep/Documents/arrera-blue/arrera-release/kickstarts/base/installer.ks#L1253-L1260)), ajouter `/usr/bin/arrera-finish-dialog.py` à la liste des fichiers Live supprimés du système installé.
  3. Dans le `/etc/calamares/settings.conf` de secours ([installer.ks](file:///Users/baptistep/Documents/arrera-blue/arrera-release/kickstarts/base/installer.ks#L1343-L1354)) :
     - Retirer le bloc `- show: - finished`.
     - Passer `quit-at-end: true` (au lieu de `false`).
