# ACL NTFS et héritage — fiche de révision
> **Catégorie :** concept · **Version de référence :** NTFS (New Technology File System), Windows 11 et Windows Server 2025 · **Mise à jour :** 2026-12-06 · **Projets liés :** `hyperv-lab-platform` (P0), `active-directory-infrastructure` (P2)

## L'essentiel
- Chaque fichier et chaque dossier NTFS porte une **ACL (Access Control List)**, c'est-à-dire une liste d'**ACE (Access Control Entries)** : qui, autoriser ou refuser, quels droits, comment ils se propagent.
- Un nouvel objet **hérite** des ACE héritables de son parent. Une ACE héritée est marquée `(I)`.
- Les comptes se désignent par leur **SID (Security Identifier)**, qui ne dépend pas de la langue de Windows.
- Pour durcir un dossier : **sauvegarder** l'ACL, **ajouter** les ACE explicites, **puis couper** l'héritage, et enfin **prouver** le résultat par un test d'accès.

## Rôle et cas d'usage
- Restreindre l'accès aux données sensibles : disques de VM (machines virtuelles), partages de fichiers, dossiers d'application.
- Appliquer le moindre privilège : chaque compte n'obtient que les droits dont il a besoin.
- Les ACL NTFS se combinent avec les permissions de partage (SMB (Server Message Block)) : c'est la plus restrictive des deux qui s'applique.

## Fonctionnement
```
C:\                         ACE héritables de la racine (dont Utilisateurs authentifiés : modification)
└── Dossier (héritage actif)   → reçoit ces ACE, marquées (I)
    └── Sous-dossier           → les reçoit à son tour

Après durcissement :
C:\
└── Dossier (héritage coupé)   → 3 ACE explicites (OI)(CI)F : Système, Administrateurs, Administrateurs Hyper-V
    └── Sous-dossier           → hérite de ces 3 ACE, marquées (I)
        └── fichier.vhdx       → les 3 ACE héritées + une ACE explicite posée par l'application (compte de la VM)
```
L'évaluation des droits combine toutes les ACE qui s'appliquent au compte et à ses groupes. Un **refus explicite** l'emporte sur une autorisation.

## Notions clés
- **ACE explicite / héritée :** l'ACE explicite est posée sur l'objet lui-même ; l'ACE héritée provient d'un parent, et `icacls` l'affiche avec `(I)`.
- **Indicateurs de propagation :**

| Indicateur | Signification |
|---|---|
| `(OI)` Object Inherit | s'applique aux fichiers contenus |
| `(CI)` Container Inherit | s'applique aux sous-dossiers |
| `(IO)` Inherit Only | ne s'applique pas au dossier lui-même, seulement à son contenu |

- **Droits courants :** `R` lecture, `RX` lecture et exécution, `M` modification (dont la suppression), `F` contrôle total (dont la modification des permissions).
- **Propriétaire :** il peut toujours modifier l'ACL. C'est un filet de sécurité contre le blocage.
- **SID bien connus :**

| SID | Compte |
|---|---|
| `S-1-5-18` | SYSTEM |
| `S-1-5-32-544` | Administrateurs |
| `S-1-5-32-545` | Utilisateurs |
| `S-1-5-11` | Utilisateurs authentifiés |
| `S-1-5-32-578` | Administrateurs Hyper-V |
| `S-1-5-83-0` | Machines virtuelles (`NT VIRTUAL MACHINE\Virtual Machines`) |

- **UAC (User Account Control) :** un administrateur en session non élevée n'utilise pas les droits du groupe Administrateurs. Un dossier réservé aux Administrateurs lui est donc refusé sans élévation.

## Commandes et chemins utiles
**Lire**
```powershell
icacls C:\Dossier
(Get-Acl C:\Dossier).Owner
```
**Sauvegarder et restaurer**
```powershell
icacls C:\Dossier /save "$env:USERPROFILE\Documents\acl-dossier.txt" /T
icacls C:\ /restore "$env:USERPROFILE\Documents\acl-dossier.txt"   # /restore prend le dossier PARENT
```
**Durcir (ajouter, puis couper l'héritage)**
```powershell
icacls C:\Dossier /grant:r '*S-1-5-18:(OI)(CI)F' '*S-1-5-32-544:(OI)(CI)F'
icacls C:\Dossier /inheritance:r     # r : retire les ACE héritées ; d : les convertit en explicites ; e : réactive l'héritage
```
**Prouver**
```powershell
# Dans une session NON élevée : doit renvoyer un accès refusé
Get-ChildItem C:\Dossier
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
  [Security.Principal.WindowsBuiltInRole]::Administrator)   # False = session non élevée
```

## Ports, protocoles et flux
Sans objet : les ACL NTFS sont évaluées localement par le système de fichiers. À distance, elles s'appliquent en plus des permissions de partage SMB (port 445/TCP).

## Bonnes pratiques et configuration de référence
- Accorder les droits à des **groupes**, jamais à des comptes nominatifs.
- Désigner les comptes intégrés par leur **SID** dans les scripts, pour qu'ils fonctionnent dans toutes les langues de Windows.
- Ne pas créer de données sensibles à la racine d'un volume sans revoir l'héritage : la racine de `C:` accorde la modification de son contenu aux Utilisateurs authentifiés.
- Toujours **sauvegarder** une ACL avant de la modifier (`icacls` n'a pas d'option de simulation).
- **Ajouter les ACE explicites avant de couper l'héritage**, pour que l'objet ne se retrouve jamais sans droits.
- En production, poser les ACL par script ou par GPO (Group Policy Object), et chiffrer les volumes sensibles (BitLocker).

## Pièges et points d'attention
- **L'Explorateur et le bouton « Continuer » :** sur un dossier refusé, il propose « Continuer », puis ajoute le compte personnel en contrôle total dans une ACE explicite. Le durcissement est alors annulé sans qu'on le voie.
- **`/restore` prend le dossier parent,** pas le dossier sauvegardé : les chemins enregistrés y sont relatifs.
- **Le dossier courant d'une invite ne dit pas si la session est élevée :** se fier au titre de la fenêtre, ou à `IsInRole`.
- **Un fichier copié** prend les ACE héritées du dossier de destination, et perd les ACE explicites posées par une application.
- **Les noms de groupes sont localisés** (« Administrateurs », « Administrators ») : un script qui les utilise ne fonctionne que dans une seule langue.

## Méthode de dépannage
- **Accès refusé inattendu**
  1. Vérifier que la session est élevée, si le droit passe par le groupe Administrateurs.
  2. Lire l'ACL (`icacls`) et l'appartenance aux groupes (`whoami /groups`).
  3. Rechercher un refus explicite, ou une ACE manquante après une copie.
  4. Causes fréquentes : session non élevée, fichier copié depuis un autre emplacement, héritage coupé sans ACE explicite.
- **Droits trop larges**
  1. Repérer les ACE héritées `(I)` qui viennent de la racine du volume.
  2. Couper l'héritage après avoir posé les ACE nécessaires.

## Comparaison avec les alternatives
| | ACL NTFS | Permissions POSIX (Linux) | ACL POSIX (`setfacl`) |
|---|---|---|---|
| Granularité | nombreuses ACE par objet, droits fins | propriétaire, groupe, autres | ACE supplémentaires par utilisateur ou groupe |
| Héritage | natif, par indicateurs `(OI)(CI)` | aucun (sauf bit setgid sur les dossiers) | ACL par défaut sur les dossiers |
| Refus explicite | oui | non | non |

## Questions d'entretien
- **« Que se passe-t-il si un dossier de VM est lisible par tous les utilisateurs de l'hôte ? »**
  N'importe quel compte peut copier un disque virtuel et l'exploiter hors ligne : pour un contrôleur de domaine, la base `NTDS.dit` et les empreintes de mots de passe, sans authentification ni journal sur le contrôleur. Il peut aussi altérer le disque.
- **« Comment durcissez-vous les permissions d'un dossier sans vous bloquer ? »**
  Sauvegarder l'ACL, ajouter les ACE explicites nécessaires, couper l'héritage, puis vérifier par un test d'accès en session non élevée. Le propriétaire peut toujours rétablir les droits.
- **« Pourquoi utiliser des SID dans les scripts ? »**
  Les noms des comptes intégrés dépendent de la langue de Windows ; les SID sont identiques partout.

## Références
- Microsoft Learn : [commande `icacls`](https://learn.microsoft.com/windows-server/administration/windows-commands/icacls).
- Microsoft Learn : [identificateurs de sécurité bien connus](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/understand-security-identifiers).
