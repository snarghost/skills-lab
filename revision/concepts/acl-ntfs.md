# ACL NTFS — fiche de révision
> **Catégorie :** concept · **Version de référence :** Windows 11 26H2 / Windows Server 2025 · **Mise à jour :** 2026-12-11 · **Projets liés :** P0 `hyperv-lab-platform` (ADR-004), P2 identité et services Windows (à venir)

## L'essentiel
- Une ACL (Access Control List) est une liste d'ACE (Access Control Entry) : chaque ACE accorde ou refuse des droits à un principal, identifié par son **SID** (Security Identifier).
- Les ACE sont **explicites** (posées sur l'objet) ou **héritées** (venues du parent, marquées `(I)`). Les drapeaux `(OI)(CI)` propagent une ACE aux fichiers et aux sous-dossiers.
- Durcir un dossier : poser les ACE explicites voulues, **puis** couper l'héritage ; sauvegarder l'ACL avant (`icacls /save`), car `icacls` n'a pas de mode simulation.
- Un administrateur sans élévation travaille avec un **jeton filtré**, sans les droits du groupe Administrateurs. Une ACE **nominative** lui donne quand même l'accès et contourne un durcissement fondé sur les groupes.
- Une configuration durcie **dérive** (bouton « Continuer » de l'Explorateur, outil tiers) : elle se contrôle automatiquement, par SID.

## Rôle et cas d'usage
- Restreindre l'accès aux données sensibles : fichiers de VM, exports, sauvegardes, partages de fichiers, dossiers d'applications.
- Appliquer le moindre privilège par **groupes** (jamais par comptes nominatifs), pour que l'accès suive l'appartenance aux groupes et reste auditable.
- Les ACL NTFS ne protègent pas les données hors ligne (disque retiré, VHDX copié ailleurs) : c'est le rôle du chiffrement (BitLocker).

## Fonctionnement
```
Processus (jeton d'accès : SID utilisateur + SID des groupes actifs)
        │  demande : lecture sur C:\Hyper-V\VMs\vm1\disk.vhdx
        ▼
Descripteur de sécurité de l'objet
  ├─ Propriétaire
  └─ DACL (liste d'ACE, refus explicites en premier)
       ├─ ACE explicite : S-1-5-32-544  Contrôle total  (OI)(CI)
       ├─ ACE explicite : NT VIRTUAL MACHINE\<GUID>  (posée par Hyper-V)
       └─ ACE héritée   : S-1-5-18      Contrôle total  (I)
        │
        ▼
Accès accordé si une ACE couvre le droit demandé pour un SID du jeton, sans refus prioritaire
```
- **Jeton filtré (UAC, User Account Control)** : à l'ouverture de session, un administrateur reçoit deux jetons. Le jeton courant n'active pas le groupe Administrateurs ; le jeton complet n'est utilisé qu'après élévation. Un dossier réservé à Administrateurs est donc refusé à une console non élevée, mais pas si une ACE nomme le compte lui-même.
- **Héritage** : une ACE avec `(OI)` s'applique aux fichiers, `(CI)` aux sous-dossiers. Couper l'héritage (`/inheritance:r`) retire les ACE venues du parent ; les ACE explicites restent.
- **Comptes virtuels Hyper-V** : chaque VM s'exécute sous `NT VIRTUAL MACHINE\<GUID de la VM>`. Hyper-V pose une ACE explicite pour ce compte sur les fichiers de la VM quand il les crée ou les rattache.

## Notions clés
- **SID** : identifiant unique et stable d'un principal. Les groupes intégrés ont des SID bien connus, identiques sur toutes les machines et dans toutes les langues : `S-1-5-18` Système, `S-1-5-32-544` Administrateurs, `S-1-5-32-545` Utilisateurs, `S-1-5-11` Utilisateurs authentifiés, `S-1-5-32-578` Administrateurs Hyper-V. Un compte local a un SID `S-1-5-21-<machine>-<RID>`. Comparer des SID plutôt que des noms rend un contrôle indépendant de la langue.
- **DACL** (Discretionary ACL) : la liste des autorisations. La SACL (System ACL) décrit l'audit.
- **Droits simplifiés `icacls`** : `F` contrôle total, `M` modification, `RX` lecture et exécution, `R` lecture, `W` écriture.
- **Drapeaux** : `(OI)` héritage par les fichiers, `(CI)` par les dossiers, `(IO)` hérité seulement (ne s'applique pas à l'objet lui-même), `(I)` ACE héritée.
- **Dérive de configuration** : écart entre l'état attendu et l'état réel, apparu après coup. On la détecte par un contrôle, on la corrige par une procédure, et on en traite la cause.

## Commandes et chemins utiles
**Lire**
```powershell
icacls C:\Hyper-V                                   # ACE de l'objet ; (I) = héritée
icacls C:\Hyper-V /T /C | Select-String '<compte>'  # occurrences d'un compte dans l'arborescence
(Get-Acl C:\Hyper-V).AreAccessRulesProtected        # True = héritage coupé
(Get-Acl C:\Hyper-V).GetAccessRules($true, $false, [System.Security.Principal.SecurityIdentifier])   # ACE explicites, en SID
```
**Sauvegarder et restaurer**
```powershell
icacls C:\Hyper-V /save "$env:USERPROFILE\Documents\acl-avant.txt" /T /C
icacls C:\ /restore "$env:USERPROFILE\Documents\acl-avant.txt"        # depuis le dossier PARENT
```
**Modifier**
```powershell
icacls C:\Hyper-V /grant:r '*S-1-5-18:(OI)(CI)F' '*S-1-5-32-544:(OI)(CI)F'   # remplace les droits de ces SID
icacls C:\Hyper-V /inheritance:r                                           # coupe l'héritage, retire les ACE héritées
icacls C:\Hyper-V /remove:g '<poste>\<compte>'                             # retire les autorisations d'un compte
```
Le préfixe `*` indique un SID et non un nom.

**Tester l'effet réel**
```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
Get-ChildItem C:\Hyper-V    # dans une console non élevée : accès refusé attendu
```

## Ports, protocoles et flux
Sans objet en local. Sur un partage réseau (SMB, port TCP 445), l'accès effectif est le plus restrictif entre les permissions du partage et les permissions NTFS.

## Bonnes pratiques et configuration de référence
- Accorder les droits à des **groupes**, désignés par SID dans les scripts.
- Ordre : sauvegarder (`/save`), poser les ACE explicites (`/grant:r`), couper l'héritage (`/inheritance:r`), contrôler (`icacls`), tester sans élévation.
- Référence pour un dossier de VM : héritage coupé ; Système, Administrateurs, Administrateurs Hyper-V en `(OI)(CI)F` ; ACE des comptes virtuels posées par Hyper-V.
- Déposer des fichiers dans un dossier durci depuis une session élevée (`Copy-Item`), pas par l'Explorateur.
- Contrôler régulièrement la conformité (script en lecture seule, supervision) et documenter la correction dans un runbook.
- Compléter par le chiffrement du volume pour la protection hors ligne.

## Pièges et points d'attention
- **Bouton « Continuer » de l'Explorateur** sur un dossier refusé : il ajoute une ACE en contrôle total pour le compte courant, de façon permanente. Le durcissement est annulé pour tous les programmes lancés par ce compte, même sans élévation.
- **Couper l'héritage avant de poser les ACE explicites** peut retirer tout accès, y compris celui de l'administrateur qui fait la manipulation.
- **`icacls /restore`** se lance depuis le dossier parent de celui qui a été sauvegardé.
- **VHDX copié à la main** : il n'a pas l'ACE du compte virtuel de la VM, qui refuse de démarrer (« accès refusé »). Rattacher le disque par Hyper-V.
- **Les ACE `NT VIRTUAL MACHINE\<GUID>`** dans un dossier de VM sont légitimes : ne pas les supprimer lors d'un nettoyage.
- **Noms localisés** : `BUILTIN\Administrateurs` sur un Windows français, `BUILTIN\Administrators` en anglais. Un script qui compare des noms casse d'une langue à l'autre.
- **Le dossier courant de l'invite ne dit pas si la session est élevée** : vérifier le titre de la fenêtre ou `IsInRole(Administrator)`.

## Méthode de dépannage
**Contrôle d'ACL en KO**
1. Afficher le détail du contrôle (`Format-List`) : héritage, SID présents.
2. `icacls <racine>` : repérer l'ACE en trop, manquante ou modifiée.
3. `icacls <racine> /T /C | Select-String '<compte>'` : ACE explicites plus bas (lignes sans `(I)`).
4. Causes fréquentes : « Continuer » dans l'Explorateur, héritage réactivé, droits modifiés à la main.
5. Sauvegarder (`/save`), corriger (`/remove:g`, `/grant:r` ou `/inheritance:r`), revérifier, tester sans élévation.

**VM « accès refusé » au démarrage**
1. `icacls <fichier>.vhdx` : présence de l'ACE `NT VIRTUAL MACHINE\<GUID>` ?
2. Causes fréquentes : disque copié à la main, ACE supprimée par un nettoyage.
3. Rattacher le disque par Hyper-V (`Add-VMHardDiskDrive`) ou restaurer l'ACL sauvegardée.

## Comparaison avec les alternatives
| Mécanisme | Protège contre | Ne protège pas contre |
|---|---|---|
| ACL NTFS | Accès local ou réseau par un compte non autorisé | Lecture hors ligne du disque |
| Chiffrement (BitLocker) | Vol du disque, lecture hors ligne | Accès depuis le Windows démarré par un compte autorisé |
| Permissions de partage SMB | Accès réseau | Accès local |

Les trois sont complémentaires.

## Questions d'entretien
- **Comment restreindre un dossier sensible à quelques groupes ?** Sauvegarde de l'ACL ; ACE explicites pour les groupes, désignés par SID, avec `(OI)(CI)` ; coupure de l'héritage ; contrôle ; test depuis un compte non autorisé ; documentation et contrôle régulier.
- **Pourquoi un administrateur n'accède-t-il pas à un dossier réservé au groupe Administrateurs ?** UAC : sans élévation, son jeton n'active pas le groupe Administrateurs. Il faut élever la session, pas ajouter une ACE nominative.
- **Une VM ne démarre plus après la copie de son disque : pourquoi ?** Le compte virtuel de la VM n'a pas d'ACE sur le nouveau fichier ; Hyper-V la pose seulement quand il rattache le disque.
- **Comment détecter une dérive des permissions ?** Un contrôle automatisé, en lecture seule, qui compare l'état observé à l'état attendu (héritage, SID, droits, drapeaux) et renvoie un code de sortie exploitable par la supervision ; correction par runbook, après sauvegarde.
- **Pourquoi comparer des SID plutôt que des noms ?** Les SID des groupes intégrés sont stables et identiques partout ; les noms dépendent de la langue et peuvent être renommés.

## Références
- Microsoft Learn : `icacls` (référence des commandes Windows).
- Microsoft Learn : Security identifiers (SID bien connus).
- Microsoft Learn : How User Account Control works.
- Microsoft Learn : Access control lists (ACL, ACE, héritage).
