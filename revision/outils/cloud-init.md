# cloud-init et disque de configuration (NoCloud) — fiche de révision
> **Catégorie :** outil · **Version de référence :** Ubuntu Server 26.04, Hyper-V · **Mise à jour :** 2026-12-18 · **Projets liés :** P0 `hyperv-lab-platform` ; P6 (cloud AWS) à venir

## L'essentiel
- L'image est **la même pour tous** ; le disque de configuration contient **ce qui est propre à un serveur** : nom, adresse, comptes, clés.
- `cloud-init`, présent dans l'image, lit ce disque au premier démarrage et applique son contenu.
- Le disque se reconnaît à son **nom de volume** : `CIDATA`.
- Les réglages de premier démarrage s'appliquent une seule fois par `instance-id`.
- Jamais de mot de passe en clair sur ce disque.

## Rôle et cas d'usage
Configurer un clone sans ouvrir sa console et sans modifier l'image. La source NoCloud sert quand aucun service de cloud ne fournit la configuration : Hyper-V, Proxmox, KVM (Kernel-based Virtual Machine).

## Fonctionnement
```mermaid
flowchart TD
    IMG["<b>Copie de l'image Ubuntu</b><br/>La même pour tous"]
    CFG["<b>Disque CIDATA</b><br/>Propre à un serveur"]
    VM["<b>Premier démarrage du clone</b><br/>cloud-init lit le disque"]
    SRV["<b>Serveur prêt</b><br/>Son nom, son adresse, ses clés"]

    IMG -->|"Disque système"| VM
    CFG -->|"Second disque"| VM
    VM --> SRV
```
1. La VM démarre avec deux disques : le système et la configuration.
2. `cloud-init` cherche un volume nommé `CIDATA` (système de fichiers FAT ou ISO 9660).
3. Il lit l'`instance-id` : s'il est nouveau, c'est une nouvelle machine.
4. Il applique le réseau, puis le nom, les comptes et les clés, et crée de nouvelles clés d'hôte SSH (Secure Shell).
5. Aux démarrages suivants, l'`instance-id` est connu : ces réglages ne sont pas rejoués.

## Notions clés
| Fichier | Question à laquelle il répond | Exemple |
|---|---|---|
| `meta-data` | Qui es-tu ? | `instance-id`, nom d'hôte |
| `user-data` | Comment te configurer ? | comptes, clés SSH, paquets |
| `network-config` | Comment te joindre ? | adresse, passerelle, DNS (Domain Name System) |

- **Source de données (datasource) :** l'endroit où `cloud-init` trouve sa configuration. NoCloud : un disque. AWS (Amazon Web Services) : un service interrogé par le réseau, `169.254.169.254`.
- **`#cloud-config` :** première ligne obligatoire d'un `user-data` au format YAML.

## Commandes et chemins utiles
`meta-data` :
```yaml
instance-id: ker-tst02-20261218
local-hostname: ker-tst02
```
`user-data` (`users: []` évite la création du compte `ubuntu` par défaut) :
```yaml
#cloud-config
hostname: ker-tst02
manage_etc_hosts: true
users: []
```
`network-config` :
```yaml
version: 2
ethernets:
  eth0:
    addresses: [10.10.10.11/24]
    routes:
      - to: default
        via: 10.10.10.1
    nameservers:
      addresses: [1.1.1.1, 9.9.9.9]
```
```bash
cloud-init status --long            # état et source de données utilisée
sudo cloud-init schema --system     # valider la configuration reçue
sudo less /var/log/cloud-init.log   # journal détaillé
lsblk -o NAME,LABEL                 # le volume CIDATA est-il visible ?
```

## Ports, protocoles et flux
NoCloud par disque : aucun flux réseau. En cloud public : HTTP (port 80) de la VM vers `169.254.169.254`.

## Bonnes pratiques et configuration de référence
- Un disque de configuration par serveur, généré par script à partir d'un inventaire.
- Clé SSH publique dans `user-data`, pas de mot de passe.
- `instance-id` unique et daté.
- Fichiers en UTF-8 sans BOM (Byte Order Mark), fins de ligne Linux.

## Pièges et points d'attention
- Modifier `user-data` sans changer l'`instance-id` : rien n'est rejoué.
- Nom de volume différent de `CIDATA` : le disque est ignoré.
- `#cloud-config` absent ou précédé d'un BOM : `user-data` est ignoré.
- Restes de l'installateur d'Ubuntu dans l'image (`…disable-cloudinit-networking.cfg`) : la configuration réseau est refusée.
- `status: done` prouve que `cloud-init` a terminé, pas que l'identité de la machine est unique : contrôler aussi le `machine-id`.

## Méthode de dépannage
**Le clone démarre sans son nom ou son adresse :**
1. `cloud-init status --long` : la source est-elle `DataSourceNoCloud` ?
2. `lsblk -o NAME,LABEL` : le volume `CIDATA` est-il visible ?
3. `grep -r disabled /etc/cloud/cloud.cfg.d/` : la configuration réseau est-elle interdite ?
4. `sudo cloud-init schema --system` : la syntaxe est-elle valide ?
5. `/var/log/cloud-init.log` : quel module a échoué ?

## Comparaison avec les alternatives
| Besoin | Linux | Windows |
|---|---|---|
| Généraliser | `cloud-init clean` et nettoyage | Sysprep |
| Configurer au premier démarrage | `cloud-init` et disque `CIDATA` | `unattend.xml` |
| Configurer ensuite | Ansible | Ansible, PowerShell, GPO (Group Policy Objects) |

## Questions d'entretien
- **Pourquoi ne pas mettre le nom et l'adresse dans l'image ?** L'image doit rester commune ; sinon il faut une image par serveur, et deux clones entrent en conflit.
- **À quoi sert l'`instance-id` ?** À reconnaître une nouvelle machine, et à ne pas rejouer le premier démarrage.
- **Quelle différence avec Ansible ?** `cloud-init` agit de l'intérieur, au premier démarrage ; Ansible agit à distance, autant de fois que nécessaire.

## Références
- Documentation de cloud-init : « NoCloud », « Networking config Version 2 ».
- Fiche liée : [images de référence et généralisation](../concepts/generalisation-images.md).
