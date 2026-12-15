# Sécurité de niveau 2 : usurpation MAC, empoisonnement ARP, DHCP et routeurs pirates — fiche de révision
> **Catégorie :** concept · **Version de référence :** Hyper-V (Windows 11 26H2 / Windows Server 2025), IEEE 802.1Q · **Mise à jour :** 2026-12-15 · **Projets liés :** P0 `hyperv-lab-platform` (protections des cartes virtuelles), P1 `multisite-network-opnsense` (CARP), P4 `soc-wazuh` (détection)

## L'essentiel
- Au niveau 2, rien n'est authentifié par défaut : une machine peut émettre avec une fausse MAC source, affirmer qu'une IP est à elle (ARP), ou se faire passer pour un serveur DHCP ou un routeur.
- Le commutateur (physique ou virtuel) est le seul point de contrôle : **port security / usurpation MAC**, **DHCP snooping / DHCP Guard**, **Router Guard**, **DAI** (Dynamic ARP Inspection).
- **Un contrôle ne protège que ce qu'il inspecte.** Bloquer les fausses MAC source n'empêche pas l'empoisonnement ARP, qui ment dans le contenu du message ARP avec une MAC source authentique.
- Sur Hyper-V : usurpation MAC désactivée par défaut, à n'activer que sur les VM qui en ont un besoin légitime (CARP, virtualisation imbriquée, ponts, `macvlan`) ; DHCP Guard et Router Guard **désactivés par défaut**, à activer partout sauf sur les vrais serveurs DHCP et routeurs.
- Le commutateur virtuel standard de Hyper-V n'inspecte pas le contenu ARP : contre l'empoisonnement ARP, on compte sur la segmentation, le chiffrement et la détection.

## Rôle et cas d'usage
- Empêcher une machine compromise ou mal configurée d'**usurper** une autre machine, de **détourner** le trafic (homme du milieu) ou de **casser** un VLAN (faux DHCP, fausses annonces de routeur).
- Exemples d'incidents évités : un pare-feu de test branché par erreur dans le VLAN des postes distribue des adresses ; une VM compromise se fait passer pour la passerelle et intercepte les mots de passe en clair.

## Fonctionnement

### Usurpation MAC (MAC spoofing)
Chaque carte virtuelle a une MAC attribuée par Hyper-V. Avec `MacAddressSpoofing Off` (par défaut), le commutateur virtuel **rejette toute trame dont la MAC source n'est pas celle de la carte**, et ne livre pas à la VM les trames destinées à une autre MAC. Équivalent physique : **port security** (le port n'accepte qu'une ou quelques MAC connues).

Cas légitimes où il faut l'activer :
- **CARP / VRRP** (haute disponibilité de pare-feu) : les nœuds partagent une MAC virtuelle `00:00:5e:00:01:<VHID>` qui passe de l'un à l'autre ;
- **virtualisation imbriquée** : les MAC des VM internes sortent par la carte de la VM hôte ;
- **ponts ou `macvlan`** dans la VM (conteneurs avec leur propre MAC) ;
- **NLB (Network Load Balancing) en mode unicast** sur Windows Server.

### Empoisonnement ARP (ARP spoofing / poisoning)
```
Trame envoyée par la VM pirate (MAC réelle AA) :
+-------------------------------+-------------------------------------------+
| En-tête Ethernet              | Message ARP (réponse)                     |
| MAC source = AA (authentique) | « 10.10.10.1 est à l'adresse MAC AA »     |
+-------------------------------+-------------------------------------------+
   ^ vérifié par le contrôle        ^ jamais vérifié (sauf DAI)
     d'usurpation MAC : conforme
```
1. ARP n'a aucune authentification ; beaucoup de systèmes acceptent une réponse non sollicitée (ARP gratuit).
2. Les victimes du VLAN mettent à jour leur cache : `10.10.10.1 → AA`.
3. Leur trafic vers l'extérieur part vers la VM pirate, qui le lit, le modifie éventuellement et le relaie vers la vraie passerelle : **homme du milieu**.

| | Usurpation MAC | Empoisonnement ARP |
|---|---|---|
| Ce qui est falsifié | MAC source de l'en-tête Ethernet | association IP → MAC dans le message ARP |
| Bloquée par `MacAddressSpoofing Off` / port security | oui | **non** |
| Parade sur switch physique | port security | DAI (avec DHCP snooping) |

### DHCP Guard (DHCP snooping)
Le commutateur bloque les **réponses DHCP** (offres, acquittements) émises par les ports non autorisés. Un serveur DHCP pirate ou de test ne peut plus distribuer de fausses passerelles ou de faux DNS. Sur switch physique, le DHCP snooping construit aussi une **table des baux** (port, MAC, IP), base de DAI.

### Router Guard
Le commutateur bloque les **annonces de routeur** (Router Advertisement IPv6) et les **redirections ICMP** émises par une VM : une VM ne peut pas s'annoncer comme routeur du segment.

### DAI (Dynamic ARP Inspection)
Sur switch physique : chaque message ARP est comparé à la table du DHCP snooping (ou à des entrées statiques) ; un ARP qui ne correspond pas est rejeté. Le commutateur virtuel standard de Hyper-V n'a pas d'équivalent.

### MAC statique ou dynamique (Hyper-V)
Par défaut (`DynamicMacAddressEnabled True`), la MAC est tirée d'une plage de l'hôte (préfixe `00:15:5D`, propre à Microsoft) et peut changer, par exemple après une migration vers un autre hôte. MAC **statique** pour une VM dont la MAC compte : réservation DHCP, licence liée à la MAC, nœud CARP, configuration réseau de l'invité qui désigne la carte par sa MAC.

### Adresses administrées localement
Une MAC dont le deuxième bit de poids faible du premier octet vaut 1 est **administrée localement** : elle a été choisie par un logiciel, pas par un constructeur. C'est le cas des MAC générées pour `macvlan`, les conteneurs ou les interfaces virtuelles (exemple : `ba:23:8b:e8:cb:ad`, car `0xBA` = `1011 1010`). À l'inverse, `00:15:5D:…` est un préfixe constructeur (OUI (Organizationally Unique Identifier)) attribué à Microsoft. Utile pour reconnaître d'un coup d'œil une MAC « logicielle » dans une table ARP ou MAC.

## Vérification en lab (Hyper-V, Ubuntu Server 26.04)
Montage : VM `KER-TST01` (MAC `00:15:5D:38:01:00`, `10.10.10.10/24`) ; une seconde interface `macvlan` (`mv0`, MAC générée `ba:23:8b:e8:cb:ad`, `10.10.10.11/24`) isolée dans un espace de noms réseau, avec sa propre route par défaut, pour que tout son trafic sorte avec sa propre MAC (cas d'un conteneur en `macvlan`).

| Test | Réglage de la carte | Résultat observé |
|---|---|---|
| État initial | — | `MacAddressSpoofing Off`, `DhcpGuard Off`, `RouterGuard Off`, MAC dynamique |
| `ping 1.1.1.1` depuis `mv0` | usurpation `Off` | `Destination Host Unreachable` ; `10.10.10.1 dev mv0 FAILED` : la requête ARP émise avec une MAC inconnue est rejetée par le commutateur virtuel |
| `ping 1.1.1.1` depuis `eth0` | usurpation `Off` | succès : la carte légitime n'est pas touchée |
| `ping 1.1.1.1` depuis `mv0` (cache ARP vidé) | usurpation `On` | succès |
| Retour à l'état protégé | usurpation `Off`, `DhcpGuard On`, `RouterGuard On` | `eth0` fonctionne ; profil de référence appliqué |

Conclusion : le contrôle porte bien sur la MAC source **émise par la carte**, sans gêner la carte légitime ; une VM qui héberge des conteneurs en `macvlan` (ou un nœud CARP) a besoin de l'exception, et seulement elle.

## Notions clés
- **Port security / usurpation MAC** : contrôle de la MAC source des trames émises par un port. Compte parce qu'il empêche une machine de prendre l'identité de niveau 2 d'une autre.
- **ARP** : protocole sans authentification qui associe une IP à une MAC. Compte parce que c'est la cible de l'empoisonnement, base de l'homme du milieu dans un LAN.
- **DHCP snooping / DHCP Guard** : seuls les ports autorisés peuvent répondre en DHCP. Compte parce qu'un DHCP pirate casse tout un VLAN ou détourne sa passerelle.
- **DAI** : vérification du contenu ARP contre les baux DHCP. Compte parce que c'est la parade directe à l'empoisonnement ARP.
- **Router Guard** : blocage des annonces de routeur et redirections émises par les VM.

## Commandes et chemins utiles

### Hyper-V (PowerShell, console élevée)
```powershell
# État des protections d'une carte
Get-VMNetworkAdapter -VMName KER-TST01 |
    Format-List Name, MacAddress, DynamicMacAddressEnabled, MacAddressSpoofing, DhcpGuard, RouterGuard

# Profil de référence pour une VM ordinaire (ni serveur DHCP, ni routeur)
Set-VMNetworkAdapter -VMName KER-TST01 -MacAddressSpoofing Off -DhcpGuard On -RouterGuard On

# Exception documentée : nœud CARP, VM hôte imbriquée, hôte de conteneurs en macvlan
Set-VMNetworkAdapter -VMName KER-FW01 -MacAddressSpoofing On -DhcpGuard Off -RouterGuard Off

# MAC statique (VM éteinte)
Set-VMNetworkAdapter -VMName KER-FW01 -StaticMacAddress '00155D0A0A01'
```

### Linux (diagnostic et test)
```bash
ip neigh                                  # cache ARP : une même MAC pour deux IP = suspect
ip link show eth0 | grep ether            # MAC actuelle de la carte
sudo tcpdump -e -n -i eth0 arp            # observer les messages ARP et leurs MAC

# Test de l'usurpation MAC sans toucher à eth0 : macvlan dans un espace de noms réseau
sudo ip netns add test-mac
sudo ip link add mv0 link eth0 type macvlan mode bridge
sudo ip link set mv0 netns test-mac
sudo ip netns exec test-mac ip link set lo up
sudo ip netns exec test-mac ip link set mv0 up
sudo ip netns exec test-mac ip addr add 10.10.10.11/24 dev mv0
sudo ip netns exec test-mac ip route add default via 10.10.10.1
sudo ip netns exec test-mac ping -c 3 1.1.1.1
sudo ip netns del test-mac                # nettoyage (supprime aussi mv0)
```

### Switch physique (syntaxe Cisco IOS, à titre de référence)
```
interface GigabitEthernet0/1
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict

ip dhcp snooping
ip dhcp snooping vlan 10,20,30
interface GigabitEthernet0/24
 ip dhcp snooping trust                 ! port vers le vrai serveur DHCP ou le routeur

ip arp inspection vlan 10,20,30
interface GigabitEthernet0/24
 ip arp inspection trust
```

## Ports, protocoles et flux

| Protocole | Port / type | Ce qu'une machine pirate peut falsifier | Protection |
|---|---|---|---|
| Ethernet | MAC source | identité de niveau 2 | port security, `MacAddressSpoofing Off` |
| ARP | EtherType `0x0806` | association IP → MAC | DAI ; segmentation, chiffrement, détection |
| DHCP | UDP 67 (serveur) / 68 (client) | passerelle, DNS, adresses distribuées | DHCP snooping, DHCP Guard |
| ICMPv6 Router Advertisement | ICMPv6 type 134 | routeur par défaut IPv6 | RA Guard, Router Guard |
| ICMP Redirect | ICMP type 5 | route vers une destination | Router Guard, désactivation des redirections |

## Bonnes pratiques et configuration de référence
- Profil par défaut de toute VM : `MacAddressSpoofing Off`, `DhcpGuard On`, `RouterGuard On` (Hyper-V laisse DHCP Guard et Router Guard désactivés par défaut : il faut les activer explicitement).
- Exceptions **documentées** (README, inventaire) et limitées aux cartes qui en ont besoin : serveurs DHCP (DHCP Guard Off), routeurs et pare-feu (Router Guard Off), nœuds CARP, hôtes imbriqués et hôtes de conteneurs en `macvlan` (usurpation MAC On, MAC statique).
- Appliquer ces réglages par le code (script de déploiement, modèle de VM), pas à la main.
- Sur les switchs physiques : port security sur les ports d'accès, DHCP snooping et DAI sur les VLAN utilisateurs, ports de confiance limités aux liens vers les serveurs DHCP et les routeurs.
- Segmenter : un attaquant ne peut empoisonner que son propre VLAN.
- Chiffrer les flux d'administration et applicatifs (SSH, TLS) : l'interception ne livre alors rien d'exploitable ; prendre au sérieux une alerte de changement de clé d'hôte SSH.
- Détecter : surveillance des associations IP/MAC (`arpwatch`), IDS (Suricata) et SIEM.

## Pièges et points d'attention
- Croire que `MacAddressSpoofing Off` (ou port security) empêche l'empoisonnement ARP : faux, le contrôle ne regarde que la MAC source de l'en-tête.
- Activer l'usurpation MAC « pour voir si ça règle le problème » : on supprime une protection sans en comprendre la cause.
- Croire que DHCP Guard et Router Guard sont actifs par défaut sur Hyper-V : ils sont désactivés.
- Oublier `DhcpGuard Off` sur le vrai serveur DHCP (ou `RouterGuard Off` sur le vrai routeur) : les clients ne reçoivent plus d'adresse ou de route, sans erreur côté serveur.
- CARP sans usurpation MAC sur les cartes Hyper-V : la bascule semble se faire, mais le trafic vers l'adresse virtuelle est perdu.
- Conteneurs en `macvlan` dans une VM sans usurpation MAC : `Destination Host Unreachable`, voisin ARP en `FAILED`, alors que la carte principale de la VM fonctionne.
- MAC dynamique sur une VM dont la configuration ou une réservation dépend de la MAC : panne après migration ou recréation de la carte.

## Méthode de dépannage

### Une VM (ou un conteneur dans une VM) perd le réseau avec une autre MAC, ou une bascule CARP ne passe pas
1. Dans l'invité : `ip link show` pour la MAC effective de l'interface en cause ; `ip neigh` (voisin en `FAILED` = la requête ARP n'aboutit pas).
2. Sur l'hôte : `Get-VMNetworkAdapter -VMName <vm> | Format-List MacAddress, MacAddressSpoofing` : la MAC émise diffère-t-elle de celle de la carte, et l'usurpation est-elle refusée ?
3. Cause fréquente : usurpation MAC désactivée sur une VM qui en a légitimement besoin. Correction : l'activer sur cette carte seulement, et documenter l'exception.

### Des clients reçoivent une mauvaise passerelle ou un mauvais DNS
1. Sur un client : `ip route`, `resolvectl status` ; identifier le serveur DHCP qui a répondu (journal du client, ou capture `tcpdump -n port 67 or port 68`).
2. Chercher le serveur DHCP pirate (MAC de la réponse) ; vérifier DHCP Guard / DHCP snooping.
3. Causes fréquentes : VM de test avec un service DHCP actif dans le mauvais VLAN, DHCP Guard non activé.

### Soupçon d'empoisonnement ARP
1. `ip neigh` sur plusieurs machines : la MAC associée à la passerelle est-elle la bonne ? Une même MAC pour deux IP ?
2. `tcpdump -e -n arp` : réponses ARP non sollicitées et répétées.
3. Isoler la machine émettrice, vérifier les alertes SSH/TLS, analyser la machine.

## Comparaison avec les alternatives

| Mécanisme | Ce qu'il contrôle | Où |
|---|---|---|
| Port security / usurpation MAC Hyper-V | MAC source des trames | switch physique / commutateur virtuel |
| DHCP snooping / DHCP Guard | réponses DHCP | switch physique / commutateur virtuel |
| DAI | contenu ARP | switch physique |
| Router Guard / RA Guard | annonces de routeur, redirections | commutateur virtuel / switch physique |
| 802.1X | qui a le droit de se connecter au port | switch physique, Wi-Fi |
| Entrées ARP statiques | association IP → MAC sur un hôte | système de l'hôte |
| Chiffrement (SSH, TLS, IPsec) | confidentialité et intégrité malgré l'interception | applications, réseau |

## Questions d'entretien
**Qu'est-ce que l'empoisonnement ARP et comment s'en protéger ?**
- ARP sans authentification ; une machine affirme qu'une IP (la passerelle) est à sa MAC ; homme du milieu.
- Parades : DAI avec DHCP snooping, segmentation en VLAN, chiffrement, détection (arpwatch, IDS), ARP statique pour les cibles critiques.

**Le port security empêche-t-il l'empoisonnement ARP ?**
- Non : il contrôle la MAC source de l'en-tête, alors que l'attaque utilise sa vraie MAC et ment dans le contenu ARP. Il faut DAI.

**À quoi servent DHCP snooping et DHCP Guard ?**
- Bloquer les serveurs DHCP non autorisés ; ports de confiance vers les vrais serveurs. Le snooping fournit aussi la table des baux utilisée par DAI.

**Pourquoi activer l'usurpation MAC sur les cartes d'un pare-feu en CARP sous Hyper-V ?**
- CARP utilise une MAC virtuelle partagée qui passe d'un nœud à l'autre ; sans usurpation MAC, le commutateur virtuel rejette les trames émises avec cette MAC.

**Des conteneurs en `macvlan` dans une VM Hyper-V n'ont pas de réseau, alors que la VM en a. Pourquoi ?**
- Chaque conteneur émet avec sa propre MAC ; le commutateur virtuel rejette ces MAC tant que l'usurpation MAC est désactivée sur la carte de la VM. Correction : activer l'usurpation sur cette carte seulement, et documenter l'exception.

## Références
- Microsoft Learn — `Set-VMNetworkAdapter` (paramètres `MacAddressSpoofing`, `DhcpGuard`, `RouterGuard`, `StaticMacAddress`).
- RFC 826 — *An Ethernet Address Resolution Protocol* (ARP).
- RFC 6105 — *IPv6 Router Advertisement Guard*.
- IEEE 802 — structure des adresses MAC (bits « administrée localement » et « multicast »).
- Cisco — *Configuring Port Security*, *Configuring DHCP Snooping*, *Configuring Dynamic ARP Inspection* (guides Catalyst).
- Documentation OPNsense — *High Availability (CARP)*.
