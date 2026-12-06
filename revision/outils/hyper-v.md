# Hyper-V — fiche de révision
> **Catégorie :** outil · **Version de référence :** Hyper-V de Windows 11 Pro 26H2 et de Windows Server 2025 · **Mise à jour :** 2026-12-06 · **Projets liés :** `hyperv-lab-platform` (P0)

## L'essentiel
- Hyper-V est un hyperviseur de **type 1** : il se charge avant Windows, et Windows devient la **partition racine**.
- Chaque VM (machine virtuelle) est une **partition enfant** sans accès direct au matériel. Ses entrées-sorties passent par le **VMBus** et sont servies par la racine.
- Redémarrer l'hôte arrête **toutes** ses VM. En production, on les déplace d'abord (Live Migration).
- Une VM est un ensemble de fichiers (`.vmcx`, `.vmrs`, `.vmgs`, `.vhdx`, `.avhdx`) : on les range **dans un dossier par VM**, sur un volume dimensionné et protégé.
- Qui a accès aux fichiers d'une VM a accès à la VM : les dossiers de stockage sont réservés à SYSTEM, aux Administrateurs et aux Administrateurs Hyper-V.

## Rôle et cas d'usage
- **Serveurs :** rôle Hyper-V de Windows Server, seul ou en cluster de basculement (haute disponibilité, Live Migration, Hyper-V Replica).
- **Postes :** fonctionnalité Hyper-V de Windows 10/11 Pro et Enterprise, pour des labs et du développement. Pas de cluster, pas de Replica, pas de Live Migration entre hôtes.
- **Sans qu'on le voie :** le même hyperviseur sert à WSL2, à Windows Sandbox, à la VBS (Virtualization-Based Security) et à Azure.
- **Quand ne pas l'utiliser :** sur Windows Home (non pris en charge), ou si l'on doit faire tourner un autre hyperviseur de type 1 sur la même machine.

## Fonctionnement
```
┌──────────────────┬─────────────────┬─────────────────┐
│ Partition racine │ Partition enfant│ Partition enfant│
│ Windows (hôte)   │ VM 1            │ VM 2            │
│ pilotes réels,   │ pilotes VSC     │ pilotes VSC     │
│ VMMS, vmwp, VSP  │                 │                 │
│        ▲─────────┴──── VMBus ──────┴─────────────────┤
├──────────────────────────────────────────────────────┤
│ Hyperviseur (hvix64 Intel / hvax64 AMD), type 1      │
├──────────────────────────────────────────────────────┤
│ Matériel : processeur avec VT-x/AMD-V et SLAT        │
└──────────────────────────────────────────────────────┘
```
1. **Démarrage :** le chargeur de Windows lance l'hyperviseur (`hypervisorlaunchtype Auto` dans le BCD (Boot Configuration Data)), puis démarre Windows dans la partition racine.
2. **Hyperviseur :** il ordonnance les processeurs et cloisonne la mémoire (SLAT). Il ne gère ni disques, ni réseau.
3. **Partition racine :** elle détient les vrais pilotes et la pile de virtualisation :
   - le service **VMMS** (Virtual Machine Management Service) ;
   - un processus **`vmwp.exe`** par VM, exécuté sous le compte virtuel de la VM (`NT VIRTUAL MACHINE\<GUID>`) ;
   - les **VSP** (Virtualization Service Providers) et le commutateur virtuel (`vmswitch`).
4. **Partition enfant :** ses pilotes synthétiques, les **VSC** (Virtualization Service Clients, livrés par les services d'intégration), envoient leurs requêtes sur le VMBus vers les VSP de la racine.
5. **Activer Hyper-V** n'ajoute pas l'hyperviseur, qui peut déjà tourner pour WSL2 ou la VBS : on installe la **pile de gestion** (VMMS, VSP, `vmswitch`, outils). Un redémarrage est nécessaire pour charger ces pilotes.

## Notions clés
- **Type 1 / type 2 :** le type 1 s'exécute directement sur le matériel (Hyper-V, ESXi, KVM) ; le type 2 s'exécute comme une application sur un système hôte (VMware Workstation et VirtualBox, en mode classique).
- **VT-x / AMD-V :** extensions du processeur qui permettent d'exécuter le noyau d'un invité en isolation.
- **SLAT (Second Level Address Translation) :** traduction matérielle des adresses mémoire de l'invité vers celles de l'hôte (EPT (Extended Page Tables) chez Intel, NPT (Nested Page Tables) chez AMD). Obligatoire pour Hyper-V.
- **Partition racine / enfant :** espaces d'exécution isolés créés par l'hyperviseur. À ne pas confondre avec une partition de disque (`C:`, `D:`).
- **WHP (Windows Hypervisor Platform) :** API qui permet à un logiciel tiers (VMware Workstation, par exemple) de fonctionner au-dessus de l'hyperviseur Windows, avec des performances moindres.
- **HCS (Host Compute Service) :** service léger qu'utilise WSL2 pour créer sa VM utilitaire, sans la pile de gestion complète.
- **Fichiers d'une VM :**

| Fichier | Contenu |
|---|---|
| `.vmcx` | configuration |
| `.vmrs` | état d'exécution (mémoire d'une VM enregistrée) |
| `.vmgs` | état de l'invité (génération 2) : variables UEFI (Unified Extensible Firmware Interface), vTPM (Trusted Platform Module virtuel) |
| `.vhdx` | disque virtuel |
| `.avhdx` | disque de différenciation d'un point de contrôle |

- **Default Switch :** commutateur interne avec NAT (Network Address Translation) et DHCP (Dynamic Host Configuration Protocol) automatiques. Sa plage d'adresses peut changer au redémarrage : il ne convient pas à un plan d'adressage d'entreprise.
- **Groupe Administrateurs Hyper-V (`S-1-5-32-578`) :** permet de gérer les VM sans être administrateur de l'hôte (moindre privilège).

## Commandes et chemins utiles
**Vérifier les prérequis et l'état de l'hôte**
```powershell
Get-ComputerInfo -Property OSDisplayVersion, OsBuildNumber, HyperV*   # HyperVisorPresent, prérequis
(Get-CimInstance Win32_Processor).Name
Get-WindowsOptionalFeature -Online | Where-Object FeatureName -match 'Hyper-V|VirtualMachinePlatform|HypervisorPlatform'
(Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard).VirtualizationBasedSecurityStatus  # 2 = VBS active
bcdedit /enum '{current}' | Select-String hypervisorlaunchtype
```
**Installer**
```powershell
# Windows 10/11
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All -All -NoRestart
# Windows Server (rôle et outils PowerShell, sans interface graphique)
Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
```
**Contrôler la pile et l'hôte**
```powershell
Get-Service vmms
(Get-Command -Module Hyper-V).Count
Get-VMHost | Format-List LogicalProcessorCount, MemoryCapacity, VirtualMachinePath, VirtualHardDiskPath
Get-VMSwitch
```
**Paramétrer le stockage par défaut**
```powershell
Set-VMHost -VirtualMachinePath 'C:\Hyper-V\VMs' -VirtualHardDiskPath 'C:\Hyper-V\VMs'
```
**Chemins par défaut à l'installation**
- configuration : `C:\ProgramData\Microsoft\Windows\Hyper-V` ;
- disques : `C:\ProgramData\Microsoft\Windows\Virtual Hard Disks`.

## Ports, protocoles et flux
| Source | Destination | Port | Protocole | Rôle |
|---|---|---|---|---|
| Poste d'administration | Hôte Hyper-V | 5985 / 5986 | WinRM (Windows Remote Management) en HTTP / HTTPS | PowerShell à distance, Windows Admin Center |
| Poste d'administration | Hôte Hyper-V | 135, puis ports RPC dynamiques | DCOM / WMI (Windows Management Instrumentation) | Gestionnaire Hyper-V à distance |
| Hôte A | Hôte B | 6600 | TCP | Live Migration |
| Hôte principal | Hôte de réplication | 80 / 443 | HTTP / HTTPS | Hyper-V Replica |
| Racine | VM (même hôte) | — | VMBus (mémoire partagée) | PowerShell Direct, services d'intégration : aucun flux réseau |

## Bonnes pratiques et configuration de référence
- Hôte **à jour, sur une version supportée** ; en production, en **Windows Server Core**, sans interface graphique, administré à distance.
- **Système de l'hôte et stockage des VM sur des volumes distincts** ; en cluster, stockage partagé (SAN (Storage Area Network), SMB 3 (Server Message Block) ou CSV (Cluster Shared Volumes)).
- **Un dossier par VM**, pour la configuration, les disques et les points de contrôle.
- **Seuil d'espace libre supervisé** sur le volume des VM, et sur le volume système.
- **Permissions NTFS restreintes** sur les dossiers de stockage : SYSTEM, Administrateurs, Administrateurs Hyper-V. Volumes chiffrés avec BitLocker.
- **VBS conservée** : elle protège les identifiants et l'intégrité du noyau de l'hôte.
- **Actions d'arrêt et de démarrage automatiques** réglées sur chaque VM.

## Pièges et points d'attention
- `WindowsProductName` peut afficher « Windows 10 » sur un Windows 11 : se fier au numéro de build (22000 ou plus).
- `HyperVisorPresent : True` avant l'activation de Hyper-V est normal si WSL2, la VBS ou WHP est activé. Les champs `HyperVRequirement*` sont alors vides.
- La fonctionnalité `Microsoft-Hyper-V-Hypervisor` peut être à `Disabled` alors que l'hyperviseur tourne : elle désigne le paquet, pas le moteur.
- Un volume plein met les VM en **pause** (`Paused-Critical`). Si c'est le volume système, l'hôte entier est dégradé.
- Un VHDX copié à la main n'a pas l'ACE (Access Control Entry) du compte de la VM : le démarrage échoue avec un accès refusé. Il faut le rattacher par Hyper-V.
- Un point de contrôle n'est pas une sauvegarde : son `.avhdx` grossit tant qu'il existe et dépend du disque parent.

## Méthode de dépannage
- **L'activation est impossible ou la fonctionnalité est absente**
  1. Vérifier l'édition de Windows (Pro, Enterprise ou Server).
  2. Vérifier `systeminfo` et `Get-ComputerInfo -Property HyperV*` : la virtualisation doit être activée dans le firmware, et le processeur doit offrir la SLAT.
  3. Causes fréquentes : virtualisation désactivée dans l'UEFI, édition Home.
- **Une VM ne démarre pas : « accès refusé » sur son disque**
  1. Lire l'ACL du VHDX avec `icacls`.
  2. Vérifier la présence de `NT VIRTUAL MACHINE\<GUID de la VM>`.
  3. Cause fréquente : disque copié ou déplacé à la main. Le rattacher avec `Add-VMHardDiskDrive` ou `Set-VMHardDiskDrive`.
- **Une VM est en `Paused-Critical`**
  1. Vérifier l'espace libre du volume qui porte ses disques (`Get-Volume`).
  2. Libérer de l'espace (points de contrôle obsolètes, fichiers inutiles), puis reprendre la VM avec `Resume-VM`.

## Comparaison avec les alternatives
| | Hyper-V | VMware ESXi | Proxmox VE |
|---|---|---|---|
| Type | 1 | 1 | 1 (KVM) |
| Système de gestion | Windows (partition racine) | VMkernel dédié | Debian |
| Gestion centralisée | Windows Admin Center, SCVMM (System Center Virtual Machine Manager), cluster de basculement | vCenter | interface web intégrée, cluster natif |
| Licences | incluses dans Windows Server | payantes (offre Broadcom) | libre, support payant optionnel |
| Point fort | intégration AD (Active Directory), Azure et Windows | maturité et écosystème | coût, conteneurs LXC (Linux Containers) intégrés |

## Questions d'entretien
- **« Hyper-V sur Windows 11, c'est un hyperviseur de type 1 ou 2 ? »**
  Type 1 : l'hyperviseur se charge avant Windows, qui devient la partition racine. Il est activé comme une fonctionnalité, mais il ne s'exécute pas « dans » Windows.
- **« Que se passe-t-il pour les VM quand on patche l'hôte ? »**
  Le redémarrage de la racine arrête l'hyperviseur et toutes les VM, selon leur action d'arrêt automatique. En production, on les déplace d'abord vers un autre nœud du cluster par Live Migration, ou on planifie une fenêtre de maintenance.
- **« Pourquoi ne pas installer l'interface graphique sur un hôte Hyper-V ? »**
  Pour réduire la surface d'attaque, le nombre de correctifs, donc de redémarrages, et la consommation de ressources. On administre à distance (Gestionnaire Hyper-V, Windows Admin Center, PowerShell par WinRM).
- **« Où stockez-vous les VM, et pourquoi ? »**
  Sur un volume distinct du système, idéalement partagé entre hôtes ; un dossier par VM ; seuil d'espace supervisé ; sauvegardes sur un autre support. Le choix se justifie par les performances, la disponibilité et l'exploitation.
- **« Pourquoi protéger les dossiers des VM par des ACL strictes ? »**
  Un VHDX lisible permet de copier un disque hors ligne. Pour un contrôleur de domaine, c'est la base `NTDS.dit`, avec les empreintes de tous les mots de passe, sans authentification ni trace sur le contrôleur.

## Références
- Microsoft Learn : [configuration requise de Hyper-V sous Windows](https://learn.microsoft.com/virtualization/hyper-v-on-windows/reference/hyper-v-requirements).
- Microsoft Learn : [architecture de Hyper-V](https://learn.microsoft.com/virtualization/hyper-v-on-windows/reference/hyper-v-architecture).
- Microsoft Learn : [documentation Hyper-V pour Windows Server](https://learn.microsoft.com/windows-server/virtualization/hyper-v/hyper-v-overview).
