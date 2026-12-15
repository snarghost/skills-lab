# VLAN et 802.1Q — fiche de révision
> **Catégorie :** concept · **Version de référence :** IEEE 802.1Q-2022 · **Mise à jour :** 2026-12-15 · **Projets liés :** P0 `hyperv-lab-platform` (réseau virtuel Kerlab), P1 `multisite-network-opnsense` (routage inter-VLAN)

## L'essentiel
- Un VLAN (Virtual LAN) découpe un commutateur en plusieurs réseaux de niveau 2 étanches : un VLAN = un **domaine de diffusion**. ARP et DHCP s'arrêtent à sa frontière.
- L'appartenance d'une trame à un VLAN est portée par une **étiquette 802.1Q** de 4 octets (12 bits de numéro, 4 094 VLAN utilisables).
- **Accès** : un seul VLAN, aucune étiquette sur le lien, la machine au bout ignore les VLAN. **Trunk** : plusieurs VLAN sur un même lien, trames étiquetées (sauf le VLAN natif), l'équipement au bout doit lire les étiquettes.
- Les **deux bouts d'un lien doivent être d'accord** (mode, VLAN autorisés, VLAN natif), sinon le lien tombe en panne sans message d'erreur.
- Passer d'un VLAN à l'autre exige un **routeur ou un pare-feu** ; un VLAN isole, il ne filtre pas : le filtrage est le rôle du pare-feu entre les VLAN.

## Rôle et cas d'usage
**À quoi ça sert**
- **Segmenter** un réseau sans recâbler : serveurs, postes, administration, téléphonie, invités, chacun dans son VLAN.
- **Sécuriser** : chaque passage d'un VLAN à l'autre traverse le pare-feu, qui applique des règles (un poste n'atteint le contrôleur de domaine que sur les ports nécessaires).
- **Réduire le bruit** : les diffusions (ARP, DHCP, découvertes) restent confinées à leur VLAN.
- **Mutualiser** le matériel : un seul switch ou un seul hyperviseur dessert plusieurs réseaux.

**Exemple : plan Kerlab (siège `10.10.0.0/16`)**

| VLAN | Nom | Préfixe | Passerelle |
|---|---|---|---|
| 10 | SRV (serveurs) | `10.10.10.0/24` | `10.10.10.1` |
| 20 | USR (postes) | `10.10.20.0/24` | `10.10.20.1` |
| 30 | ADM (administration) | `10.10.30.0/24` | `10.10.30.1` |
| 90 | MGMT (gestion des équipements) | `10.10.90.0/24` | `10.10.90.1` |

Convention : troisième octet = identifiant de VLAN, pour lire le plan sans calcul.

**Quand ce n'est pas la bonne réponse**
- Pour **filtrer** : il faut un pare-feu, le VLAN seul ne filtre rien.
- Au-delà de 4 094 segments ou pour étendre un réseau de niveau 2 au-dessus d'un réseau routé (multi-sites, cloud, multi-locataires) : VXLAN (Virtual eXtensible LAN).
- Pour isoler des machines **dans** un même VLAN (hébergement mutualisé) : PVLAN (Private VLAN) ou micro-segmentation.

## Fonctionnement

### Un commutateur, plusieurs réseaux étanches
```
              Commutateur (un seul équipement)
   +-----------------------------------------------------+
   |   VLAN 10 (serveurs)      |    VLAN 20 (postes)     |
   |  [p1] [p2] [p3]           |  [p5] [p6] [p7]         |
   +-----------------------------------------------------+
        |                                  |
        +---------- routeur / pare-feu ----+   <- seul passage entre VLAN
```
Le commutateur tient sa **table MAC par VLAN** : (VLAN 10, MAC A) → port 1. Il choisit d'abord le VLAN de la trame, puis le port de destination. Une diffusion (`ff:ff:ff:ff:ff:ff`) n'est envoyée qu'aux ports du même VLAN.

### L'étiquette 802.1Q
```
Trame Ethernet sans étiquette :
| MAC dest (6) | MAC source (6) |                     | Type (2) | Données | FCS (4) |

Trame étiquetée 802.1Q (4 octets insérés) :
| MAC dest (6) | MAC source (6) | TPID 0x8100 | TCI   | Type (2) | Données | FCS (4) |
                                |<-- 2 o -->|<-2 o->|
                                  TCI = PCP (3 bits) | DEI (1 bit) | VID (12 bits)
```

| Champ | Taille | Rôle |
|---|---|---|
| TPID (Tag Protocol Identifier) | 16 bits | vaut `0x8100` : annonce une étiquette 802.1Q |
| PCP (Priority Code Point) | 3 bits | priorité de qualité de service, 802.1p (la voix passe avant les données) |
| DEI (Drop Eligible Indicator) | 1 bit | trame à éliminer en premier en cas de congestion |
| VID (VLAN Identifier) | 12 bits | numéro de VLAN de 0 à 4095 ; 0 (trame prioritaire sans VLAN) et 4095 sont réservés, d'où **1 à 4094** |

Conséquence : une trame étiquetée fait 4 octets de plus (trame maximale de 1 522 octets au lieu de 1 518). Les équipements doivent l'accepter.

### Accès et trunk
```
 [Poste]---accès VLAN 10---[Switch A]=====trunk 10,20 (+natif)=====[Switch B]---accès VLAN 10---[Serveur]
   trames sans étiquette        |   trames étiquetées 10 et 20       |       trames sans étiquette
                                |   + trames du VLAN natif sans tag  |
```

| | Accès | Trunk |
|---|---|---|
| Nombre de VLAN sur le lien | un seul | plusieurs (liste autorisée) |
| Étiquettes sur le lien | jamais | oui, sauf pour le VLAN natif |
| Ce qu'il y a au bout | poste, serveur, imprimante | switch, routeur ou pare-feu, hyperviseur |
| La machine au bout connaît-elle les VLAN ? | non | oui, elle doit lire les étiquettes |

**Qui pose et retire l'étiquette ?** Une étiquette n'existe que sur un trunk.
- Sur un port en **accès**, c'est le commutateur : il classe la trame entrante dans le VLAN du port et la livre sans étiquette aux ports en accès du même VLAN.
- Sur un **trunk**, les étiquettes voyagent telles quelles ; c'est l'équipement au bout qui les lit et les écrit (un routeur qui envoie par sa sous-interface `eth0.20` pose lui-même l'étiquette 20).
- Règle : l'étiquette est posée par le premier équipement qui comprend les VLAN et retirée par le dernier avant une machine qui ne les comprend pas.

### Les deux bouts d'un lien
« Accès » et « trunk » sont d'abord des **modes de port de commutateur**. La machine au bout n'a pas de « mode » : soit son système ignore les VLAN (carte ordinaire, trames sans étiquette), soit il les comprend (sous-interfaces `eth0.10`, `eth0.20` qui posent et lisent les étiquettes).

| Port du commutateur | Machine au bout | Résultat |
|---|---|---|
| Accès VLAN 10 | carte ordinaire (`eth0`) | fonctionne : cas normal d'un poste ou d'un serveur |
| Trunk 10, 20 | sous-interfaces `eth0.10`, `eth0.20` | fonctionne : cas d'un routeur ou d'un pare-feu |
| Trunk 10, 20 | carte ordinaire | panne : les trames étiquetées sont ignorées ; seul le VLAN natif passe |
| Accès VLAN 10 | sous-interfaces | panne : le port en accès rejette en général les trames étiquetées |

Les trois premières lignes ont été vérifiées sur Hyper-V (voir « Vérification en lab »).

### Le VLAN natif
Sur un trunk, une trame **sans étiquette** est rangée dans le VLAN natif, et une trame du VLAN natif part **sans étiquette**. Historiquement, pour rester compatible avec les équipements qui ignorent 802.1Q. Par défaut : VLAN 1 chez Cisco.
- Les deux bouts doivent avoir **le même VLAN natif** : sinon le trafic sans étiquette d'un VLAN ressort dans un autre, sans erreur visible (Cisco l'annonce par « native VLAN mismatch » via CDP).
- En production : VLAN natif **inutilisé** (aucune machine dedans, par exemple 999) ou étiquetage de tout le trafic.

### Routage entre VLAN (« router on a stick »)
Un routeur ou un pare-feu relié par **un seul trunk** sert de passerelle à tous les VLAN, avec une sous-interface par VLAN.
```
 Poste 10.10.20.50 (VLAN 20)                                Serveur 10.10.10.10 (VLAN 10)
        | accès 20                                                    | accès 10
   [ Commutateur ] =============== trunk 10,20 =============== [ OPNsense ]
                                                               eth0.20 = 10.10.20.1
                                                               eth0.10 = 10.10.10.1
```
1. Le poste envoie la trame à **sa** passerelle `10.10.20.1` (sous-interface `eth0.20`).
2. Le commutateur l'étiquette VLAN 20 et l'envoie sur le trunk.
3. Le pare-feu la reçoit sur `eth0.20`, **applique ses règles**, puis route vers `eth0.10`.
4. La trame repart sur le trunk étiquetée VLAN 10 ; le commutateur retire l'étiquette et la livre au serveur.

Variante sur les gros réseaux : **routage sur un switch de niveau 3**, avec une interface virtuelle par VLAN (SVI (Switched Virtual Interface)) ; plus rapide, mais le filtrage y est plus limité qu'un pare-feu.

### Pourquoi une machine perd sa passerelle quand les VLAN ne concordent pas
Cas : la VM est en accès VLAN 10, la carte qui porte la passerelle `10.10.10.1` est hors VLAN.
1. Pour joindre `1.1.1.1` (hors de son réseau), la VM doit passer par `10.10.10.1`.
2. Il lui faut l'adresse MAC de la passerelle : requête **ARP en diffusion** « qui a `10.10.10.1` ? ».
3. Le commutateur classe la diffusion dans le VLAN 10 et ne la livre qu'aux ports du VLAN 10.
4. La passerelle, hors VLAN, ne reçoit jamais la question et ne répond pas.
5. Sans MAC de passerelle, aucune trame ne part : `Destination Host Unreachable`. `ip neigh` montre `10.10.10.1 … FAILED` ou `INCOMPLETE`.

La panne est au **niveau 2** (VLAN, port, câble), pas au niveau du routage.

### Spécificités Hyper-V
- Le commutateur virtuel accepte tous les VLAN ; le VLAN se règle **par carte réseau virtuelle** avec `Set-VMNetworkAdapterVlan`.
- Cette commande se lance sur la carte de la VM, mais elle configure en réalité **le port du commutateur virtuel** où la carte est branchée ; le réglage est rangé avec la VM pour la suivre lors d'une migration.
- Une carte sans réglage est « hors VLAN » (`Untagged`, trames sans étiquette).
- La carte `vEthernet` de l'hôte (système de gestion) est un port comme un autre : elle se règle avec `-ManagementOS -VMNetworkAdapterName <nom>`.
- VM en trunk : **deux réglages** nécessaires, le port en trunk côté Hyper-V **et** les sous-interfaces dans le système invité.
- **Changer de mode (trunk → accès) : passer d'abord par `-Untagged`.** Le passage direct peut échouer avec `Paramètre incorrect (0x80070057)` sur « Ethernet Switch Port VLAN Settings », parce que le port garde des paramètres du mode trunk (liste autorisée, VLAN natif). Un script de configuration doit toujours remettre le port à `-Untagged` avant d'appliquer un nouveau mode.

### Vérification en lab (Hyper-V, Ubuntu Server 26.04)
Montage : commutateur interne, carte de l'hôte en accès VLAN 10 (`10.10.10.1/24`, passerelle et NAT), VM en `10.10.10.10/24`.

| Test | Réglage | Résultat observé |
|---|---|---|
| VM en accès 10, hôte hors VLAN | `-Access -VlanId 10` sur la VM seulement | `ping 1.1.1.1` en échec, `10.10.10.1` en `FAILED` dans `ip neigh` |
| VM et hôte en accès 10 | `-Access -VlanId 10` des deux côtés | Internet joignable, passerelle en `REACHABLE` |
| VM en trunk 10,20, carte ordinaire | `-Trunk -AllowedVlanIdList '10,20' -NativeVlanId 0` | `ping 1.1.1.1` en échec : `eth0` envoie sans étiquette, hors VLAN 10 |
| VM en trunk, sous-interface | `eth0.10` (`ip link add … type vlan id 10`) portant l'adresse et la route | Internet joignable ; `ip -d link` montre `vlan protocol 802.1Q id 10` ; `tcpdump -e` sur `eth0` montre `ethertype 802.1Q (0x8100)`, `vlan 10` |
| Retour en accès | `-Access -VlanId 10` directement depuis le trunk | erreur `0x80070057` ; réussite en passant par `-Untagged` |

## Notions clés
- **Domaine de diffusion** : ensemble des machines qui reçoivent une diffusion de niveau 2. Un VLAN = un domaine de diffusion. Compte parce qu'ARP et DHCP ne le franchissent pas.
- **Étiquette 802.1Q** : 4 octets insérés dans la trame, dont 12 bits de VID. Compte parce que c'est elle qui transporte l'appartenance au VLAN sur un trunk.
- **Port en accès** : un VLAN, pas d'étiquette. Compte parce que c'est le mode de presque toutes les machines.
- **Port trunk** : plusieurs VLAN étiquetés sur un lien, avec une liste autorisée. Compte parce que c'est le lien entre switchs, vers les routeurs et vers les hyperviseurs.
- **VLAN natif** : le VLAN transporté sans étiquette sur un trunk. Compte parce qu'un désaccord fait fuir le trafic d'un VLAN à l'autre, et parce qu'il est la cible du double étiquetage.
- **Sous-interface** (`eth0.10`) : interface logique liée à un VLAN sur une carte en trunk. Compte parce que c'est ainsi qu'un routeur dessert plusieurs VLAN.
- **Routage inter-VLAN** : passage d'un VLAN à l'autre par un équipement de niveau 3. Compte parce que c'est là que s'applique la politique de sécurité.
- **Table MAC par VLAN** : le commutateur apprend les MAC séparément dans chaque VLAN. Compte parce que deux VLAN ne se « voient » jamais au niveau 2.

## Commandes et chemins utiles

### Hyper-V (PowerShell, console élevée)
```powershell
# Voir les réglages VLAN de toutes les cartes des VM et de l'hôte
Get-VMNetworkAdapterVlan
Get-VMNetworkAdapterVlan -ManagementOS
Get-VMNetworkAdapterVlan -VMName KER-TST01 | Format-List *     # détail : OperationMode, AllowedVlanIdList, NativeVlanId

# Nom des cartes de l'hôte (pour -VMNetworkAdapterName)
Get-VMNetworkAdapter -ManagementOS | Format-Table Name, SwitchName

# VM en accès VLAN 10 (toujours repartir d'un port neutre)
Set-VMNetworkAdapterVlan -VMName KER-TST01 -Untagged
Set-VMNetworkAdapterVlan -VMName KER-TST01 -Access -VlanId 10

# Carte de l'hôte (vEthernet) en accès VLAN 10
Set-VMNetworkAdapterVlan -ManagementOS -VMNetworkAdapterName 'Kerlab-LAN' -Access -VlanId 10

# VM en trunk : VLAN autorisés et VLAN natif (paramètre obligatoire en mode trunk)
Set-VMNetworkAdapterVlan -VMName KER-FW01 -Untagged
Set-VMNetworkAdapterVlan -VMName KER-FW01 -Trunk -AllowedVlanIdList '10,20,30,90' -NativeVlanId 0

# Revenir à une carte hors VLAN
Set-VMNetworkAdapterVlan -VMName KER-TST01 -Untagged
```

### Linux (invité ou routeur)
```bash
# Sous-interface VLAN temporaire (iproute2)
sudo ip link add link eth0 name eth0.10 type vlan id 10
sudo ip addr add 10.10.10.10/24 dev eth0.10
sudo ip link set eth0.10 up
sudo ip route add default via 10.10.10.1 dev eth0.10   # la route suit l'adresse
sudo ip link del eth0.10                               # suppression

# Détails d'une interface VLAN (affiche "vlan protocol 802.1Q id 10")
ip -d link show eth0.10

# Voisins ARP : FAILED / INCOMPLETE = problème de niveau 2
sudo ip neigh flush all      # vider le cache avant un test, sinon une ancienne entrée masque la panne
ip neigh

# Voir les étiquettes passer (-e affiche l'en-tête Ethernet, donc le VLAN)
sudo tcpdump -e -n -i eth0 -c 4 vlan
```

Configuration persistante (netplan) :
```yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
  vlans:
    eth0.10:
      id: 10
      link: eth0
      addresses: [10.10.10.2/24]
    eth0.20:
      id: 20
      link: eth0
      addresses: [10.10.20.2/24]
```

### Switchs physiques (syntaxe Cisco IOS, à titre de référence)
```
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate            ! pas de négociation DTP

interface GigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,90
 switchport trunk native vlan 999
 switchport nonegotiate

show vlan brief
show interfaces trunk
show mac address-table vlan 10
```

## Ports, protocoles et flux
Les VLAN sont un mécanisme de niveau 2 : pas de port TCP/UDP, mais des types de trame (EtherType).

| Élément | Valeur | Rôle |
|---|---|---|
| EtherType 802.1Q | `0x8100` | trame portant une étiquette VLAN |
| EtherType 802.1ad (QinQ) | `0x88A8` | étiquette « opérateur » qui encapsule une étiquette client |
| ARP | diffusion de niveau 2 | confinée au VLAN : la passerelle doit être dans le même VLAN |
| DHCP | diffusion (UDP 67/68) | confinée au VLAN ; pour un serveur DHCP central, relais DHCP (`ip helper-address`) sur la passerelle |
| DTP (Dynamic Trunking Protocol, Cisco) | protocole de niveau 2 | négocie automatiquement un trunk : à désactiver |
| VXLAN (Virtual eXtensible LAN) | UDP 4789 | transporte des segments de niveau 2 au-dessus d'IP (24 bits d'identifiant) |

## Bonnes pratiques et configuration de référence
- Un VLAN par **fonction** (serveurs, postes, administration, gestion des équipements, invités), un /24 par VLAN, troisième octet = VLAN.
- **Ports en accès** pour toutes les machines finales ; **trunk** seulement vers switchs, routeurs, pare-feu et hyperviseurs.
- Sur chaque trunk : **liste explicite** des VLAN autorisés, jamais « tous ».
- **VLAN natif inutilisé** et identique aux deux bouts, ou tout étiqueté. Ne pas utiliser le VLAN 1 pour du trafic.
- **Négociation automatique des trunks désactivée** (DTP).
- Ports inutilisés : désactivés et placés dans un VLAN « parking » sans routage.
- Un **pare-feu** entre les VLAN, avec des règles par flux (le VLAN seul ne filtre rien).
- Un VLAN de **gestion** dédié aux interfaces d'administration des équipements, accessible seulement depuis le VLAN d'administration.
- Documenter le plan (VLAN, préfixes, passerelles, trunks) et le tenir à jour.
- Hyper-V : régler le VLAN de la carte de l'hôte **en même temps** que celui des VM qui l'utilisent comme passerelle ; dans un script, remettre le port à `-Untagged` avant tout changement de mode.
- Avant un changement de VLAN à distance : s'assurer d'un accès de secours (console de la VM, port de console du switch), car l'erreur la plus courante coupe l'accès réseau.

## Pièges et points d'attention
- **Un seul bout configuré** : VM passée en VLAN 10, passerelle restée hors VLAN → plus d'ARP, plus de sortie. Valable pour la carte `vEthernet` de l'hôte Hyper-V comme pour un port de gestion de switch (perte de l'accès à distance).
- **Trunk là où il faut un accès** : mettre une carte ordinaire sur un port trunk ne lui donne accès qu'au VLAN natif.
- **Port Hyper-V en trunk sans sous-interfaces dans l'invité** (ou l'inverse) : panne silencieuse.
- **Changement de mode direct sur Hyper-V** (trunk → accès) : erreur `0x80070057` ; passer par `-Untagged`.
- **Cache ARP** : après un changement de VLAN, une ancienne entrée ARP peut masquer la panne quelques instants ; vider le cache (`ip neigh flush all`) avant de conclure.
- **VLAN natif différent** aux deux bouts d'un trunk : fuite de trafic entre VLAN, sans erreur.
- **Croire qu'un VLAN protège** : sans pare-feu entre les VLAN, ou avec un routage « tout autorisé », la segmentation n'apporte rien en sécurité.
- **VLAN hopping** :
  - usurpation de switch : un poste négocie un trunk (DTP actif) et accède à tous les VLAN ;
  - double étiquetage : une trame porte deux étiquettes, la première égale au VLAN natif ; le premier switch la retire, le second livre la trame dans le VLAN de la seconde étiquette.
  Parades : DTP désactivé, VLAN natif inutilisé, accès forcé sur les ports des machines.
- **MTU** : 4 octets de plus par trame étiquetée ; un équipement qui ne l'accepte pas perd les grosses trames.
- **Ping de la passerelle qui échoue** alors que le trafic passe : beaucoup de pare-feu refusent l'ICMP qui leur est adressé ; tester au-delà de la passerelle.

## Méthode de dépannage

### Une machine n'atteint plus sa passerelle après un changement de VLAN
1. `ip neigh` (Linux) ou `Get-NetNeighbor` (Windows) : la MAC de la passerelle est-elle résolue ? `FAILED`/`INCOMPLETE` → niveau 2.
2. Côté hyperviseur : `Get-VMNetworkAdapterVlan` pour la VM **et** `-ManagementOS` (ou la VM passerelle) : même VLAN, même mode ?
3. Côté switch physique : `show interfaces trunk`, `show vlan brief` : le VLAN existe-t-il, est-il autorisé sur le trunk ?
4. Capture : `tcpdump -e -n -i <carte> arp` sur la passerelle : la requête ARP arrive-t-elle, avec quelle étiquette ?
5. Causes fréquentes : un seul bout reconfiguré, VLAN absent de la liste autorisée du trunk, mauvais VLAN natif, carte ordinaire sur un port trunk.

### Une VM en trunk ne joint qu'un seul VLAN (ou aucun)
1. `ip -d link show` : les sous-interfaces existent-elles, avec le bon `id` ?
2. `Get-VMNetworkAdapterVlan -VMName <vm>` : mode `Trunk`, VLAN autorisés corrects ?
3. `tcpdump -e -n -i eth0 vlan` : les trames arrivent-elles étiquetées ?
4. Causes fréquentes : port en accès au lieu de trunk, VLAN absent de `AllowedVlanIdList`, adresse IP posée sur `eth0` au lieu de la sous-interface, route par défaut perdue en déplaçant l'adresse.

### `Set-VMNetworkAdapterVlan` échoue avec « Paramètre incorrect (0x80070057) »
1. `Get-VMNetworkAdapterVlan -VMName <vm> | Format-List *` : quel est le mode actuel ?
2. Si le port est en trunk et qu'on veut l'accès (ou l'inverse) : `-Untagged`, puis le nouveau mode.
3. Si l'échec persiste : arrêter la VM proprement, appliquer, redémarrer.

### Deux VLAN qui devraient être isolés communiquent
1. Vérifier les règles du pare-feu entre les VLAN (routage « tout autorisé » ?).
2. Comparer le VLAN natif aux deux bouts de chaque trunk.
3. Chercher une machine branchée dans deux VLAN (deux cartes, pont logiciel).

## Comparaison avec les alternatives

| Solution | Principe | Quand l'utiliser |
|---|---|---|
| Réseaux physiquement séparés | un switch et un câblage par réseau | très haute sécurité, petits volumes ; coûteux et rigide |
| VLAN 802.1Q | étiquette de 12 bits, segmentation sur le même matériel | standard en entreprise, jusqu'à 4 094 segments |
| QinQ (802.1ad) | double étiquette opérateur + client | opérateurs qui transportent les VLAN de plusieurs clients |
| PVLAN (Private VLAN) | isolation des ports au sein d'un même VLAN | hébergement mutualisé, DMZ (zone démilitarisée) |
| VXLAN | niveau 2 encapsulé dans UDP, 16 millions de segments | data centers, multi-sites, cloud, SDN (Software-Defined Networking) |
| Micro-segmentation | règles par machine (pare-feu distribué) | environnements virtualisés et cloud, approche Zero Trust |

## Questions d'entretien
**Quelle est la différence entre un port en accès et un port trunk ?**
- Accès : un seul VLAN, trames sans étiquette, la machine ignore les VLAN ; trunk : plusieurs VLAN étiquetés 802.1Q sur un lien, vers switch, routeur ou hyperviseur.
- Citer la liste des VLAN autorisés et le VLAN natif.

**Qu'est-ce que le VLAN natif et pourquoi faut-il s'en méfier ?**
- VLAN transporté sans étiquette sur un trunk ; les deux bouts doivent concorder sinon fuite entre VLAN.
- Cible du double étiquetage ; bonne pratique : VLAN natif inutilisé ou tout étiqueter, jamais le VLAN 1.

**Comment deux machines de VLAN différents communiquent-elles ?**
- Par un équipement de niveau 3 : routeur en « router on a stick » (sous-interfaces sur un trunk) ou switch de niveau 3 (SVI).
- C'est là qu'on filtre : pare-feu entre les VLAN, règles par flux.

**Un VLAN est-il une mesure de sécurité ?**
- Il isole au niveau 2 et réduit la surface (diffusions, découverte) ; la sécurité vient du pare-feu entre les VLAN.
- Risques : VLAN hopping (DTP, double étiquetage), routage trop permissif ; parades.

**Combien de VLAN peut-on créer et pourquoi ?**
- 4 094 : VID sur 12 bits (4 096 valeurs), 0 et 4095 réservés. Au-delà : VXLAN (24 bits) ou QinQ.

**Après avoir déplacé une VM dans un nouveau VLAN, elle ne sort plus. Votre démarche ?**
- Vérifier la résolution ARP de la passerelle (`ip neigh`), puis la configuration VLAN des deux bouts (VM et passerelle), puis le trunk (VLAN autorisé), puis une capture.
- Cause la plus probable : la passerelle n'est pas dans le même VLAN.

**Sur Hyper-V, où se configure le VLAN d'une VM ?**
- Sur sa carte réseau virtuelle (`Set-VMNetworkAdapterVlan`), qui règle en fait le port du commutateur virtuel ; la carte de l'hôte se règle avec `-ManagementOS`. En trunk, il faut aussi les sous-interfaces dans l'invité. Pour changer de mode : passer par `-Untagged`.

## Références
- IEEE 802.1Q-2022 — *Bridges and Bridged Networks* (norme des VLAN et des ponts).
- Microsoft Learn — `Set-VMNetworkAdapterVlan` et `Get-VMNetworkAdapterVlan` (module Hyper-V).
- Documentation netplan — section `vlans` (netplan.readthedocs.io).
- Cisco — *Configuring VLANs* et *Configuring VLAN Trunks* (guides de configuration Catalyst).
- RFC 7348 — *Virtual eXtensible Local Area Network (VXLAN)*.
