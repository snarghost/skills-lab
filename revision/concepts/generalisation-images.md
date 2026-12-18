# Images de référence et généralisation — fiche de révision
> **Catégorie :** concept · **Version de référence :** Windows Server 2025, Ubuntu Server 26.04, Hyper-V · **Mise à jour :** 2026-12-18 · **Projets liés :** P0 `hyperv-lab-platform` ; P2 (Active Directory) et P5 (automatisation) à venir

## L'essentiel
- Chaîne : **ISO → source → image → serveurs**.
- La **source** est une VM (machine virtuelle) que l'on démarre pour la mettre à jour ; l'**image** est une copie sans identité, que l'on ne démarre **jamais**.
- Généraliser retire l'identité, mais ne fait pas le ménage : un secret oublié part dans tous les clones.
- Deux Windows récents au même SID (Security Identifier) ne s'authentifient plus entre eux.
- On valide une image sur un clone, **élément d'identité par élément** : l'absence d'erreur ne prouve rien.

## Rôle et cas d'usage
Déployer des serveurs identiques, à jour et rapidement. Les réglages propres à chaque serveur (nom, adresse, rôle) viennent ensuite d'un script ou d'un outil de configuration.

## Fonctionnement
```mermaid
flowchart TD
    ISO["<b>ISO</b><br/>Support d'installation"]
    SRC["<b>Source : KER-IMG01</b><br/>Démarrée pour les mises à jour"]
    IMG["<b>Image : fichier VHDX</b><br/>Lecture seule, jamais démarrée"]
    DC1["<b>KER-DC01</b><br/>Sa propre identité"]
    DC2["<b>KER-DC02</b><br/>Sa propre identité"]
    FS1["<b>KER-FS01</b><br/>Sa propre identité"]

    ISO -->|"Installer, régler, mettre à jour"| SRC
    SRC -->|"Copier, puis généraliser la copie"| IMG
    IMG -->|"Copier une fois par serveur"| DC1
    IMG --> DC2
    IMG --> FS1
```

| | ISO | Source | Image |
|---|---|---|---|
| Ce que c'est | support d'installation | VM installée, réglée, à jour | copie figée de la source, sans identité |
| La démarre-t-on ? | oui, pour installer | oui, pour la mettre à jour | jamais |
| Identité | aucune | la sienne | aucune |
| Comparaison | la recette | l'atelier | le moule |

**Mettre à jour les futurs serveurs :** démarrer la source, la mettre à jour, puis fabriquer une **nouvelle** image datée. Les serveurs déjà créés par copie complète ne dépendent plus de l'image.

## Notions clés

### Windows : Sysprep
**Sysprep** (System Preparation Tool) est présent dans chaque Windows : `C:\Windows\System32\Sysprep\sysprep.exe`. `/generalize` retire l'identité, `/oobe` (Out-Of-Box Experience) prépare les écrans de premier démarrage, `/shutdown` éteint la machine.
- **Retiré ou recréé :** SID, nom de la machine, liens avec le matériel, état d'activation, journaux d'événements.
- **Conservé :** mises à jour, logiciels, fichiers, comptes ajoutés, secrets oubliés.
- **Réglages régionaux non garantis :** un clone Core peut les conserver, alors que l'écran de premier démarrage de l'édition avec interface graphique les remplace. On les impose au déploiement par un fichier de réponses (`unattend.xml`).
- **SID dupliqué :** depuis les mises à jour du 29 août 2025 (Windows 11 24H2 et suivants, Windows Server 2025), l'authentification Kerberos et NTLM (New Technology LAN Manager) échoue entre machines de même SID.
- **Évaluation :** 180 jours par clone. Sysprep consomme l'unique `rearm` (prolongation) de Windows Server 2025 : le clone ne se prolonge pas, il se remplace.

### Linux : identité d'une machine
| Élément | Rôle | Si deux clones le partagent |
|---|---|---|
| `/etc/machine-id` et `/var/lib/dbus/machine-id` | identifiant de l'installation | le serveur DHCP (Dynamic Host Configuration Protocol) peut leur donner la même adresse |
| clés d'hôte SSH (Secure Shell) | prouvent l'identité du **serveur** | qui vole la clé de l'un peut se faire passer pour l'autre, sans alerte : la clé est déjà dans `known_hosts` |
| configuration réseau de l'installateur | adresse, liée à la MAC de la source | clone sans adresse IP |

`cloud-init` donne ensuite à chaque clone son nom, son adresse et ses clés : voir [cloud-init](../outils/cloud-init.md).

### Copie complète ou disque de différenciation
La copie est autonome mais volumineuse. L'enfant d'un disque de différenciation est léger, mais il est perdu si son parent est modifié.

## Commandes et chemins utiles
**Windows**
```powershell
# Dans la copie de la source
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown

# Prouver l'état sans démarrer l'image
$l = (Mount-VHD -Path $copie -ReadOnly -Passthru | Get-Disk | Get-Partition |
  Where-Object Type -eq 'Basic').DriveLetter
Get-Content "${l}:\Windows\Setup\State\State.ini"   # IMAGE_STATE_GENERALIZE_RESEAL_TO_OOBE
Dismount-VHD -Path $copie

# SID de la machine, licence et nombre de prolongations
(Get-LocalUser 'Administrator').SID.AccountDomainSid.Value
cscript.exe //nologo C:\Windows\System32\slmgr.vbs /dlv
```

**Ubuntu**
```bash
# Dans la copie de la source (script : prepare-linux-image.sh du dépôt P0)
sudo apt clean
sudo journalctl --rotate && sudo journalctl --vacuum-time=1s
sudo cloud-init clean --logs --machine-id     # retire aussi les fichiers de l'installateur
sudo rm -f /var/lib/dbus/machine-id           # sinon l'ancien identifiant est repris
sudo rm -f /etc/ssh/ssh_host_*
sudo fstrim -av                               # rend l'espace libre au disque virtuel
sudo poweroff

# Sur le clone : prouver l'identité
cat /etc/machine-id
sudo journalctl -b | grep -i "Initializing machine ID"   # attendu : from random generator
```

## Ports, protocoles et flux
Activation de l'évaluation Windows : HTTPS (port 443) sortant et résolution DNS (Domain Name System).

## Bonnes pratiques et configuration de référence
- Dans l'image : mises à jour et réglages communs. Hors de l'image : rôles, domaine, données, secrets.
- Nommer l'image avec l'édition, la build et la date ; la ranger en lecture seule.
- Créer le VHDX avec des blocs de 1 Mo : les blocs de 32 Mo par défaut laissent de l'espace que le compactage ne récupère pas.
- Désactiver les points de contrôle automatiques sur la source.
- Ubuntu : installer sans LVM (Logical Volume Manager), pour que `cloud-init` agrandisse seul la partition ; ajouter `linux-cloud-tools-virtual`, pour que Hyper-V affiche l'adresse IP.
- Mettre les données d'un serveur sur un disque séparé du système, pour pouvoir le remplacer.

## Pièges et points d'attention
- Démarrer l'image « pour vérifier » : elle prend une identité.
- Généraliser la source au lieu d'une copie, ou relancer Sysprep sur la même installation.
- Généraliser après avoir joint le domaine ou installé un rôle.
- La copie d'une image en lecture seule hérite de cet attribut : le retirer avant de démarrer la VM.
- Changer le nom et l'adresse IP d'un clone ne change pas son SID.
- Un second clavier américain actif fausse la saisie des mots de passe : contrôler `Get-WinUserLanguageList` après le déploiement.

## Méthode de dépannage
- **Partage ou Bureau à distance refusé entre deux clones, `ping` fonctionnel :** comparer les SID, chercher l'événement LsaSrv 6167, redéployer depuis une image généralisée.
- **Clones Linux avec le même `machine-id` malgré `cloud-init clean --machine-id` :** `ls -l /var/lib/dbus/machine-id`. Si c'est un fichier ordinaire, `systemd` y reprend l'ancien identifiant (journal : « from D-Bus machine ID »). Le supprimer aussi, puis refaire l'image.
- **Clone Linux démarré mais sans adresse IPv4 :** comparer l'adresse MAC de la carte (`ip -br link`) et `match: macaddress` dans `/etc/netplan/*.yaml`. Supprimer ce fichier de l'image et laisser `cloud-init` configurer le réseau.
- **Sysprep échoue :** lire `C:\Windows\System32\Sysprep\Panther\setuperr.log` ; cause fréquente, une application installée pour un seul utilisateur.
- **Le serveur s'éteint toutes les heures :** évaluation expirée, vérifier avec `slmgr.vbs /dlv`.

## Comparaison avec les alternatives
| Méthode | Avantage | Limite |
|---|---|---|
| Image préparée à la main | simple, bien comprise | difficile à reproduire à l'identique |
| Packer | image construite par du code | outil à maintenir |
| Image officielle pour le cloud | déjà prête pour `cloud-init` | contenu décidé par l'éditeur |
| Installation complète automatisée | pas d'image à stocker | plus lente |

## Questions d'entretien
- **Pourquoi Sysprep avant de cloner ?** Pour que chaque machine ait son identité ; sinon l'authentification entre clones échoue, et un second contrôleur de domaine ne peut pas rejoindre le domaine créé par le premier.
- **Comment mettre à jour une image ?** Mettre à jour la source, en faire une copie, généraliser la copie, publier une nouvelle image datée, la tester avec un clone.
- **Copie complète ou différenciation ?** Copie pour les serveurs durables, différenciation pour les machines jetables ; argumenter sur la dépendance au parent et sur l'espace.
- **Comment remplacer un serveur ?** Côte à côte : nouveau clone, configuration par script, reprise des données ou du rôle, bascule, retrait de l'ancien. Contrôleurs de domaine : un par un.
- **Comment prouver qu'une image Linux est bonne ?** Comparer sur un clone le `machine-id`, les clés d'hôte, le nom et l'adresse à ceux de la source.

## Références
- Microsoft Learn : « Sysprep (Generalize) a Windows installation », « Upgrade and conversion options for Windows Server ». Microsoft Support : KB5070568 (SID dupliqués).
- Page de manuel `machine-id(5)` de systemd.
- Dépôt `hyperv-lab-platform` : ADR-007, runbook des images de référence.
