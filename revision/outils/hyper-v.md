# Hyper-V — fiche de révision
> **Catégorie :** outil · **Version de référence :** Hyper-V de Windows 11 Pro 26H2 et Windows Server 2025 · **Mise à jour :** 2026-12-18 · **Projets liés :** hyperv-lab-platform

## L'essentiel
- Hyper-V est un hyperviseur de **type 1** : il tourne directement sur le matériel ; Windows lui-même devient la **partition racine**, les VM sont des **partitions enfants**.
- Standard d'une VM moderne : **génération 2** (UEFI, Secure Boot, vTPM), disque **VHDX**, **mémoire dynamique**, **services d'intégration** actifs.
- Pour une VM Linux, Secure Boot reste actif avec le modèle **`MicrosoftUEFICertificateAuthority`**.
- Une VM accède à son disque sous son **compte virtuel** `NT VIRTUAL MACHINE\<VMId>`, autorisé sur le fichier VHDX par Hyper-V.
- Risques d'exploitation majeurs : volume des VM plein (VM en pause), surallocation des disques et de la mémoire, redémarrage de l'hôte qui arrête toutes les VM.

## Rôle et cas d'usage
- Virtualiser des serveurs Windows et Linux sur un poste ou un serveur Windows, sans licence d'hyperviseur supplémentaire.
- En entreprise : hôtes Windows Server (installation Core), en cluster de basculement avec stockage partagé et Live Migration.
- Coexiste avec WSL2, VBS (Virtualization-Based Security) et, via WHP (Windows Hypervisor Platform), avec VMware Workstation : tous utilisent le même hyperviseur.

## Fonctionnement
```
            Matériel (VT-x / AMD-V, SLAT)
   ┌──────────────── Hyperviseur ────────────────┐
   │  Partition racine (Windows)   Partitions enfants (VM)
   │  vmms : gestion des VM        Système invité
   │  vmwp.exe : un par VM  <──VMBus──>  pilotes synthétiques
   └──────────────────────────────────────────────┘
```
- **vmms** (Virtual Machine Management Service) gère les VM ; **vmwp.exe** (un processus par VM, sous le compte virtuel de la VM) exécute ses périphériques et ouvre ses fichiers.
- Le **VMBus** relie la VM à la partition racine ; les pilotes synthétiques (disque, réseau, mémoire) et les services d'intégration passent par lui. Ils sont inclus dans les noyaux Linux récents (`hv_vmbus`, `hv_storvsc`, `hv_netvsc`, `hv_balloon`, `hv_utils`).

## Notions clés
- **Génération 1 / 2 :** la 1 émule un BIOS et du matériel ancien (IDE, MBR) ; la 2 utilise l'UEFI, démarre sur un disque SCSI (table GPT), n'a que des périphériques synthétiques et permet Secure Boot et le vTPM. La génération ne se change pas après la création.
- **Modèles Secure Boot :** `MicrosoftWindows` (défaut, chargeurs Windows seulement) ; `MicrosoftUEFICertificateAuthority` (chargeurs tiers signés par Microsoft, dont le `shim` des distributions Linux).
- **VHDX :** jusqu'à 64 To, journal des métadonnées, alignement 4 Ko. Types :
  - **fixe** : tout l'espace réservé à la création ; performances prévisibles ;
  - **dynamique** : grossit avec les écritures ; économe, mais risque de **surallocation** ;
  - **différenciation** : enfant lié à un parent en lecture seule ; le parent ne doit jamais être modifié ; un point de contrôle crée un disque de différenciation (`.avhdx`).
- **Taille de bloc d'un VHDX dynamique :** 32 Mo par défaut. Un bloc à peine rempli reste alloué, et le compactage ne libère que les blocs vides ; des blocs de 1 Mo réduisent cette perte.
- **vTPM** (Trusted Platform Module virtuel) : ses clés sont protégées par des certificats de l'hôte. Sans leur export, la VM ne démarre pas sur un autre hôte.
- **Échange de paires clé-valeur :** service par lequel une VM communique son adresse IP à l'hôte ; sous Ubuntu, paquet `linux-cloud-tools-virtual`.
- **Mémoire dynamique :** démarrage, minimum, maximum, tampon, poids. Ajout à chaud et « ballon » pour reprendre la mémoire au repos. C'est la **somme des mémoires de démarrage** qui doit tenir dans la mémoire de l'hôte.
- **Services d'intégration :** pulsation, arrêt propre, synchronisation de l'heure, échange de données, VSS (sauvegarde cohérente), services d'invité.
- **Compte virtuel :** `NT VIRTUAL MACHINE\<VMId>`, un par VM ; Hyper-V pose son ACE `(R,W)` sur le VHDX au rattachement.

## Commandes et chemins utiles
```powershell
# Hôte
Get-VMHost | Format-List VirtualMachinePath, VirtualHardDiskPath
Set-VMHost -VirtualMachinePath 'C:\Hyper-V\VMs' -VirtualHardDiskPath 'C:\Hyper-V\VMs'

# Créer une VM Linux de génération 2
New-VM -Name KER-TST01 -Generation 2 -MemoryStartupBytes 2GB -NoVHD -Path 'C:\Hyper-V\VMs'
Set-VMFirmware -VMName KER-TST01 -SecureBootTemplate MicrosoftUEFICertificateAuthority
New-VHD -Path <chemin>.vhdx -SizeBytes 40GB -Dynamic -BlockSizeBytes 1MB
Add-VMHardDiskDrive -VMName KER-TST01 -Path <chemin>.vhdx
Set-VMMemory -VMName KER-TST01 -DynamicMemoryEnabled $true -StartupBytes 2GB -MinimumBytes 512MB -MaximumBytes 4GB
Set-VMFirmware -VMName KER-TST01 -FirstBootDevice (Get-VMHardDiskDrive -VMName KER-TST01)

# Vérifier
Get-VM KER-TST01 | Format-List State, MemoryAssigned, MemoryDemand, VMId
Get-VMIntegrationService -VMName KER-TST01
Get-VHD <chemin>.vhdx | Format-List VhdType, Size, FileSize

# Déployer depuis une image, déplacer, compacter
Copy-Item <image>.vhdx <disque>.vhdx
Set-ItemProperty <disque>.vhdx -Name IsReadOnly -Value $false   # la copie hérite de la lecture seule
Move-VMStorage -VMName KER-IMG01 -DestinationStoragePath 'D:\Hyper-V\Images\KER-IMG01'
Optimize-VHD -Path <disque>.vhdx -Mode Full                     # VM éteinte
Convert-VHD -Path <ancien>.vhdx -DestinationPath <nouveau>.vhdx -VHDType Dynamic -BlockSizeBytes 1MB

# Agir dans une VM Windows sans réseau (PowerShell Direct)
Invoke-Command -VMName KER-IMG01 -Credential Administrator -ScriptBlock { hostname }
Set-VM KER-IMG01 -AutomaticCheckpointsEnabled $false            # activés par défaut sur Windows client

# Arrêter
Stop-VM KER-TST01            # arrêt propre par les services d'intégration
Stop-VM KER-TST01 -TurnOff   # coupure brutale, en dernier recours
```

## Ports, protocoles et flux
| Source | Destination | Port | Protocole | Rôle |
|---|---|---|---|---|
| VM | Partition racine | — | VMBus (mémoire partagée) | Périphériques synthétiques, services d'intégration |
| Poste d'administration | Hôte | 5985 / 5986 | WinRM (HTTP / HTTPS) | Administration PowerShell à distance |
| Hôte | VM Windows | — | PowerShell Direct (VMBus) | Administration sans réseau |
| Hôte A | Hôte B | 6600 | TCP | Live Migration |

## Bonnes pratiques et configuration de référence
- Hôte supporté et à jour **avant** d'activer Hyper-V ; un dossier par VM ; VM et sauvegardes sur des disques physiques différents.
- Dossiers des VM réservés aux administrateurs ; dépôt de fichiers depuis une session élevée.
- VM en génération 2, Secure Boot actif, disque en tête de l'ordre de démarrage.
- Surveiller l'espace libre, la surallocation des disques et la pression mémoire.

## Pièges et points d'attention
- Volume des VM plein : les VM passent en **pause** (`Paused-Critical`), pas à l'arrêt.
- Redémarrer l'hôte arrête toutes ses VM.
- Un VHDX copié à la main n'a pas l'ACE du compte virtuel : « accès refusé » au démarrage. Le rattacher par Hyper-V.
- Désactiver Secure Boot pour « faire démarrer » une VM Linux : mauvais réflexe, changer de modèle.
- `Running` ne prouve pas que le système a démarré : vérifier la pulsation ou la console.
- Une VM créée à partir d'un disque copié reçoit une nouvelle adresse MAC : une configuration réseau liée à l'ancienne ne s'applique plus.
- Deux sources d'heure (hôte et NTP) dans une VM : l'horloge saute, Kerberos refuse au-delà de 5 minutes d'écart.

## Méthode de dépannage
- **La VM ne démarre pas (firmware) :** modèle Secure Boot, puis ordre de démarrage, puis présence du disque.
- **« Accès refusé » au démarrage :** `icacls` sur le VHDX, ACE du compte virtuel, rattachement par Hyper-V.
- **VM en pause :** espace libre du volume, libérer de l'espace, reprendre la VM.
- **VM lente :** mémoire attribuée et demandée, pression mémoire de l'hôte, disque dynamique sur un disque lent.

## Comparaison avec les alternatives
| | Hyper-V | VMware ESXi | Proxmox VE |
|---|---|---|---|
| Type | 1 (dans Windows) | 1 | 1 (KVM sur Debian) |
| Licence | Incluse dans Windows | Commerciale | Libre, support payant |
| Gestion | PowerShell, Gestionnaire Hyper-V, WAC, SCVMM | vCenter | Interface web, API |
| Point fort | Intégration Windows et AD | Écosystème, maturité | Coût, conteneurs LXC intégrés |

## Questions d'entretien
- **Génération 1 ou 2 ?** Génération 2 pour tout système 64 bits récent : UEFI, Secure Boot, vTPM, périphériques synthétiques ; la génération 1 pour les systèmes anciens seulement ; choix définitif.
- **Fixe ou dynamique ?** Fixe pour les charges sensibles à la latence ou critiques ; dynamique ailleurs, avec supervision de la surallocation ; citer le risque `Paused-Critical`.
- **Pourquoi une VM refuse-t-elle de démarrer sur un VHDX copié ?** Le processus de la VM ouvre le fichier sous le compte virtuel de la VM ; une copie n'a pas son ACE ; on rattache le disque par Hyper-V.
- **Mémoire dynamique : qu'est-ce qui doit tenir dans la mémoire de l'hôte ?** La somme des mémoires de démarrage, pour pouvoir redémarrer toutes les VM.

## Références
- Documentation Microsoft : Hyper-V sur Windows et Windows Server ; « Best Practices for running Linux on Hyper-V ».
- Dépôt `hyperv-lab-platform` : ADR-002 (stockage), ADR-004 (permissions), ADR-007 (images de référence), runbooks de création d'une VM Linux et des images.
- Fiche liée : [images de référence et généralisation](../concepts/generalisation-images.md).
