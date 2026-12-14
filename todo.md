# Feuille de route : `arrera-release`

Issue de la relecture du dépôt le 12/12/2026. Les numéros de ligne correspondent au commit `3167cbb`.

**Attention :** tant que 3.1 n'est pas fait, `installer.ks` écrase le `arrera-postinstall.sh` du RPM. Les correctifs du postinstall se font donc dans `kickstarts/base/installer.ks`.

---

## 1. 🔴 Bloquant avant toute publication d'ISO

### 1.1. Supprimer les règles Polkit du Live sur le système installé
- [ ] **Où :** `installer.ks:51-71` (création), étape `[5/8]` ligne 1235 (suppression à ajouter)
- **Problème :** `50-calamares.rules` autorise `pkexec` sans mot de passe à tous les utilisateurs, et `49-liveuser.rules` autorise tout au groupe `wheel`. Rien ne les supprime après l'installation.
- **Correctif :**
  ```bash
  rm -f /etc/polkit-1/rules.d/49-liveuser.rules /etc/polkit-1/rules.d/50-calamares.rules
  ```
- [ ] Faire la même suppression via une mise à jour d'un paquet Arrera, pour les systèmes déjà installés, sans l'exécuter sur le Live.
- **Vérification :** avec un compte hors `wheel`, `pkexec id` doit demander un mot de passe administrateur. Vérifier aussi que l'OOBE fonctionne toujours.

### 1.2. Ne plus supprimer les entrées UEFI des autres systèmes
- [ ] **Où :** `installer.ks:569` (ARM) et `installer.ks:1166` (x86_64)
- **Problème :** toutes les entrées contenant « fedora » sont supprimées, même celles d'une autre installation. De plus, `tr -d 'Boot*'` efface le `B` hexadécimal : `Boot000B` devient `000`, ce qui peut viser une autre entrée.
- **Correctif :**
  ```bash
  for bnum in $(efibootmgr 2>/dev/null | sed -nE 's/^Boot([0-9A-Fa-f]{4})\*?[[:space:]]+Arrera.*/\1/p'); do
      efibootmgr -b "$bnum" -B 2>/dev/null || true
  done
  ```
- [ ] Ne plus créer l'entrée « fedora » en double (`installer.ks:1170`), garder seulement « Arrera Blue 2026 ».
- [ ] Étudier le cas d'une ESP partagée avec une vraie Fedora : `/EFI/fedora/grub.cfg` est écrasé. Le GRUB signé de Fedora cherche sa configuration dans `/EFI/fedora`, donc un simple renommage du dossier ne suffit pas.
- **Vérification :** installer à côté d'une Fedora et comparer `efibootmgr -v` avant et après.

### 1.3. Signaler une installation ratée
- [ ] **Où :** postinstall, qui finit toujours par `exit 0` (`installer.ks:1334`)
- **Problème :** Calamares annonce un succès même si le système ne peut pas démarrer.
- **Correctif :** contrôler les éléments critiques juste après la configuration du démarrage, **avant** l'étape `[4/8]`, et sortir en erreur s'il en manque un :
  ```bash
  BOOT_ERRORS=0
  check() { [ -s "$1" ] || { echo "ERREUR CRITIQUE : $1 absent"; BOOT_ERRORS=1; }; }

  [ -n "$TARGET_ROOT_UUID" ] || { echo "ERREUR CRITIQUE : UUID racine inconnu"; BOOT_ERRORS=1; }
  case "$TARGET_ARCH" in
      aarch64|arm64)
          check "$ESP_PATH/vmlinuz-${KVER}"
          check "$ESP_PATH/initramfs-${KVER}.img"
          check "$ESP_PATH/loader/entries/arrera.conf"
          check "$ESP_PATH/EFI/BOOT/BOOTAA64.EFI"
          ;;
      *)
          check "/boot/vmlinuz-${KVER}"
          check "/boot/initramfs-${KVER}.img"
          check "/boot/grub2/grub.cfg"
          if [ "$IS_UEFI_SYSTEM" -eq 1 ]; then
              check "/boot/efi/EFI/fedora/shimx64.efi"
              check "/boot/efi/EFI/fedora/grubx64.efi"
          else
              check "/boot/grub2/i386-pc/core.img"
          fi
          ;;
  esac
  [ "$BOOT_ERRORS" -eq 0 ] || exit 1
  ```
- **Vérification :** provoquer volontairement un échec dans une VM de test. Calamares doit afficher une erreur.

### 1.4. Réactiver SELinux sur le système installé
- [ ] **Où :** `common.ks:20` et postinstall
- **Problème :** `selinux --permissive` est conservé après l'installation.
- **Correctif :** laisser le Live en permissif, puis dans le postinstall :
  ```bash
  sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config
  touch /.autorelabel
  ```
- **Attention :** le premier démarrage sera plus long (réétiquetage et redémarrage). À tester avec l'OOBE Blue Lynx avant de publier.
- **Vérification :** `getenforce` renvoie `Enforcing` et `ausearch -m avc -ts boot` ne montre pas de blocage important, sur les 4 saveurs.

---

## 2. 🟠 À tester en VM, puis corriger

Ces points viennent de la lecture du code. Ils ne sont pas encore reproduits.

### 2.1. Mises à jour du noyau sur ARM
- [ ] **Où :** `installer.ks:475-480` (`loader.conf`) et `installer.ks:511` (`arrera.conf`)
- **Risque :** `arrera.conf` pointe toujours vers le noyau d'origine. Depuis `auto-entries 0`, `timeout 0` et la suppression des autres entrées, il n'y a en plus aucun moyen simple d'en choisir un autre. Quand DNF supprimera les modules de l'ancien noyau, le système pourrait ne plus démarrer correctement.
- **Correctif :** mettre à jour `arrera.conf` à chaque nouveau noyau avec un script dans `/etc/kernel/install.d/`, ou laisser `kernel-install` gérer les entrées.
- **Vérification :** mettre à jour le noyau, redémarrer, contrôler `uname -r`.

### 2.2. Btrfs
- [ ] **Où :** `x86_64.ks:163` et `aarch64.ks:115`
> **Précision du 14/12/2026 :** le `mount.conf` livré par Fedora crée `/@root`, `/@boot` et `/@home`, pas `@`. Adapter `rootflags` et les chemins ci-dessous.

- **Risque :** Calamares crée normalement un sous-volume `@`, mais la ligne de démarrage n'a pas de `rootflags=subvol=@` et les chemins du noyau ne le prennent pas en compte.
- **Correctif rapide :** `availableFileSystemTypes: ["ext4", "xfs"]`
- **Correctif complet :** gérer `rootflags` et les chemins `/@/boot`, puis réactiver Btrfs.

### 2.3. Chiffrement LUKS
- [ ] **Où :** les blocs `partition.conf` des mêmes fichiers
> **Précision du 14/12/2026 :** d'après la documentation de `partition.conf`, le chiffrement est proposé par défaut si rien n'est précisé. Le thème Plymouth Arrera n'affiche en plus pas la demande de mot de passe (voir `arrera-branding/TODO.md`).

- **Risque :** `/boot` se trouve dans la partition chiffrée et GRUB n'est pas configuré pour l'ouvrir.
- **Correctif rapide :** `enableLuksAutomatedPartitioning: false`, puis vérifier si l'option reste proposée dans le partitionnement manuel.
- **Correctif complet :** `/boot` séparé et non chiffré, plus `rd.luks.uuid=` dans la ligne de démarrage.

### 2.4. Vrai mode de secours (x86_64)
- [ ] **Où :** `installer.ks:641-673`
- **Problème :** l'initramfs de secours est une copie du principal, donc il tombe en panne avec lui.
- **Correctif :** le générer avec `dracut --no-hostonly` pendant la compilation de l'ISO, puis le copier et le renommer avec le bon `machine-id` à l'installation. L'étape à 91 % reste rapide. Surveiller la taille de l'ISO.
- [ ] Rendre le menu accessible : `GRUB_TIMEOUT=0` empêche presque de l'ouvrir. Essayer 1 ou 2 secondes en mode `hidden` aux lignes 600, 894, 921 et 1059.

### 2.5. Assistant Wi-Fi sur l'ISO Server
> **Périmé (14/12/2026) :** `arrera-wifi-setup.py` a été supprimé d'`arrera-installer` (version -27). Plus rien à faire ici.

- [x] `python3-gobject` et `gtk3` ont été retirés de `installer.ks` (commit `8f4e8d0`). Vérifier que `arrera-wifi-setup.py` s'ouvre toujours sur l'ISO Server, ou que le RPM apporte bien ses dépendances.

---

## 3. 🟡 Fiabilité et qualité

### 3.1. Garder un seul `arrera-postinstall.sh`
> **Mise à jour du 14/12/2026 :** la copie locale d'`arrera-installer` est à jour et compte maintenant 1188 lignes. L'étape 1 est faite. Restent surtout `arrera_set_efi_boot_first`, les réglages de `loader.conf` et des détails réseau.

- [ ] **Problème :** 1253 lignes ici contre 969 dans la copie locale d'`arrera-installer` (commit `b2553ff`), avec environ 700 lignes de différence.
- **Correctif, dans cet ordre :**
  1. Vérifier que la copie locale d'`arrera-installer` est à jour (`git pull`).
  2. Y copier la version d'ici dans `kiosk/arrera-postinstall.sh`.
  3. Aligner `partition.conf`, `shellprocess-postinstall.conf` et les `settings-*.conf` (OOBE sur les 4 éditions).
  4. Publier le RPM sur Copr.
  5. Supprimer les copies des `.ks`.
  6. Compiler une ISO et tester une installation.

### 3.2. `build_iso.sh` : fin de compilation
- [ ] **Où :** lignes 486 et 495-566
- **Problème :** à cause de `set -e`, le script s'arrête si `livemedia-creator` échoue. Il s'arrête **aussi en cas de succès**, sur le `wait` de la ligne 512. SELinux n'est alors pas réactivé sur la machine de compilation et le résumé ne s'affiche pas.
- **Correctif :**
  ```bash
  cleanup() {
      if [ -n "${PROGRESS_PID:-}" ]; then
          kill "$PROGRESS_PID" 2>/dev/null || true
          wait "$PROGRESS_PID" 2>/dev/null || true
          PROGRESS_PID=""
      fi
      if [ "${SELINUX_WAS_ENFORCING:-false}" = true ]; then
          setenforce 1 || true
          SELINUX_WAS_ENFORCING=false
      fi
  }
  trap cleanup EXIT   # à placer avant le setenforce 0

  BUILD_STATUS=0
  livemedia-creator ... || BUILD_STATUS=$?
  cleanup
  ```
- [ ] Retirer l'ancien `trap` (ligne 486) et les lignes 511-513 et 520-523, remplacés par `cleanup`.
- [ ] Ligne 557 : `error` quitte immédiatement, donc les chemins des logs ne s'affichent jamais. L'appeler en dernier.

### 3.3. `build_iso.sh` : autres points
- [ ] Ne plus effacer les anciennes ISO (ligne 438, `"$RESULT_DIR"`) : utiliser un dossier par compilation.
- [ ] Refuser la compilation si `ARCH` diffère de l'hôte, car `--no-virt` ne le permet pas. L'assemblage seul reste autorisé.
- [ ] Ajouter `--flavor`, `--arch`, `--assemble-only` et `--yes`. Sans option, garder le menu actuel.
- [ ] Déclarer les versions `44` et `2026` à un seul endroit.

### 3.4. Détecter les paquets manquants
- [ ] **Problème :** `%packages --ignoremissing` ignore les paquets absents sans alerte.
- **Correctif :** dans un `%post --erroronfail` de chaque saveur, vérifier les paquets indispensables avec `rpm -q` et arrêter la compilation s'il en manque un (`arrera-blue-lynx`, `arrera-installer-*`, `arrera-branding-*`...).

### 3.5. RPM Sphere
- [ ] **Où :** `desktop.ks:19`, `desktop.ks:97-125`, `x86_64.ks:13`
- **Problème :** dépôt tiers activé sans vérification de signature (`gpgcheck=0`).
> **Vérifié le 14/12/2026 :** 2 paquets seulement en viennent, `webapp-manager` (kickstarts) et `pysycache` (Blue Lynx Éducation).

- **Correctif :** lister les paquets qui en viennent, les reprendre dans le Copr Arrera si besoin, puis retirer le dépôt.

### 3.6. Identité de la distribution
- [ ] Dans `arrera-branding/editions/*/os-release`, remplacer le logo Fedora et les liens de support et de bugs (Red Hat, Ask Fedora) par ceux d'Arrera.
- [ ] Retirer les lignes `REDHAT_*`, **seulement après avoir corrigé `abpm` et `blue-hub`**, qui y lisent la version de Fedora.
- [ ] Supprimer d'ici `os-release` et `arrera-release`, non utilisés par la compilation.

### 3.7. Documentation et dépôt
- [ ] Écrire le README : but, saveurs, prérequis, compilation, test en VM.
- [ ] Ajouter une licence.
- [ ] Ajouter `arrera-final-*.ks` et `*.iso` au `.gitignore`.
- [ ] Déplacer ou supprimer `active_partage.sh`, propre à une machine personnelle.

### 3.8. Tests automatiques
- [ ] CI à chaque push : `shellcheck` sur les scripts, assemblage des 8 combinaisons, `ksvalidator` sur chaque résultat (demande les options de 3.3).
- [ ] Test de démarrage QEMU de l'ISO, en BIOS et en UEFI.
- [ ] À terme, tester aussi une installation complète suivie d'un redémarrage.

---

## 4. Ajouts du 14/12/2026

### 4.1. 🟠 Noms de paquets faux, ignorés sans alerte
Vérifié avec `dnf repoquery` sur x86_64 et aarch64.
- [ ] `gnome-shell-extension-desktop-icons` (`desktop.ks:55`) n'existe pas : le vrai nom est `gnome-shell-extension-desktop-icone`.
- [ ] `libva-mesa-driver` n'existe pas dans les dépôts utilisés : trouver le remplaçant ou le retirer.
- [ ] `paper` (`home.ks`, `enterprise.ks`) affiche un format de papier. C'est sans doute `papers`, le lecteur PDF de GNOME. `evince` est déjà installé : n'en garder qu'un.

### 4.2. 🟠 Passage à Fedora 45
- [ ] Le support de Fedora 44 s'arrête le 19/05/2027 et « 44 » est écrit en dur dans plusieurs dépôts. Définir la méthode : mise à niveau en place ou nouvelle ISO, ordre des dépôts à adapter, date limite.

### 4.3. 🟠 Session Live
- [ ] Compte `arrera`/`arrera` avec `sudo` sans mot de passe : vérifier que `sshd` est inactif ou bloqué pendant la session Live.

### 4.4. 🟡 Organisation
- [ ] Sortir les longs scripts des `.ks` vers des fichiers séparés, testables avec `shellcheck`.
- [ ] Choisir un seul nom entre `school` (ici) et `education` (ailleurs).
- [ ] Retirer `freeipa-server` et `freeipa-server-dns` de `flavors/server.ks` **une fois** le choix du type de serveur (Entreprise, Home, Éducation) ajouté dans Blue Lynx, qui les installera à la demande. Voir `arrera-blue-lynx/todo.md`.
- [ ] Un seul script de compilation RPM commun aux dépôts, et une CI commune.
- [ ] Unifier les domaines et contacts : `arrera.org`, `arrera-linux.org`, `arrera-software.org` et `arrera-software.fr` coexistent.

---

## Ordre conseillé

1. 1.1, 1.2 et 1.3
2. 3.2, pour avoir des compilations fiables
3. 2.1, puis les correctifs rapides de 2.2 et 2.3
4. 1.4, avec une installation complète de test
5. 3.1, puis le reste
