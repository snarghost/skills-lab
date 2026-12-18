# ACL NTFS — fiche de révision
> **Catégorie :** concept · **Version de référence :** NTFS, Windows 11 et Windows Server 2025 · **Mise à jour :** 2026-12-18 · **Projets liés :** hyperv-lab-platform ; active-directory-infrastructure (à venir)

## L'essentiel
- Chaque fichier ou dossier porte une **ACL** (liste) composée d'**ACE** (entrées) : qui (un SID), quels droits, quelle propagation, autoriser ou refuser.
- Les ACE sont **explicites** (posées sur l'objet) ou **héritées** `(I)` (venues du parent). On corrige une ACE héritée sur le parent.
- Durcir un dossier : ajouter les ACE explicites **avant** de couper l'héritage, désigner les groupes par **SID**, éviter les ACE nominatives.
- Un administrateur non élevé a un **jeton filtré** : une ACE à son nom contourne le durcissement par groupes (bouton « Continuer » de l'Explorateur).
- Un fichier **copié** prend les ACL de la destination ; un fichier **déplacé** sur le même volume garde les siennes.

## Rôle et cas d'usage
- Restreindre l'accès aux données sensibles : fichiers des VM, partages, journaux.
- Appliquer le moindre privilège par groupes, plutôt que par utilisateurs.
- Vérifier une configuration de sécurité par script (comparaison des SID et des droits).

## Fonctionnement
```
Descripteur de sécurité d'un objet
├── Propriétaire
├── DACL (Discretionary ACL) : qui peut faire quoi
│   ├── ACE explicites   (refus, puis autorisations)
│   └── ACE héritées (I) (refus, puis autorisations)
└── SACL (System ACL)   : ce qui est journalisé (audit)
```
Windows compare le jeton du processus (SID de l'utilisateur et de ses groupes) aux ACE, dans l'ordre : refus avant autorisations, explicites avant héritées.

## Notions clés
- **SID :** identifiant unique d'un compte ou d'un groupe, indépendant de la langue (`S-1-5-18` Système, `S-1-5-32-544` Administrateurs, `S-1-5-32-578` Administrateurs Hyper-V).
- **Drapeaux d'héritage :**

| Drapeau | Sens |
|---|---|
| `(I)` | ACE héritée du parent |
| `(OI)` | se propage aux fichiers |
| `(CI)` | se propage aux sous-dossiers |
| `(IO)` | ne s'applique qu'aux descendants, pas à l'objet lui-même |
| `(NP)` | se propage aux enfants directs seulement |

- **Droits courants :** `F` contrôle total, `M` modification, `RX` lecture et exécution, `R` lecture, `W` écriture.
- **CREATEUR PROPRIETAIRE :** gabarit remplacé, sur chaque nouvel objet, par le SID de celui qui le crée.
- **Jeton filtré (UAC) :** sans élévation, un administrateur n'a pas les droits du groupe Administrateurs, mais garde ceux accordés à son nom. Détail : [jeton d'accès et élévation](jeton-acces-windows.md).

## Commandes et chemins utiles
```powershell
icacls <dossier>                                          # lire l'ACL
icacls <dossier> /save <fichier> /T /C                    # sauvegarder (pas de mode simulation)
icacls <parent> /restore <fichier>                        # restaurer depuis le parent
icacls <dossier> /grant:r '*S-1-5-32-544:(OI)(CI)F'       # remplacer les droits d'un SID
icacls <dossier> /inheritance:r                           # couper l'héritage et retirer les ACE héritées
icacls <dossier> /remove:g '*<SID>'                       # retirer les autorisations d'un compte
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole('Administrators')   # session élevée ?
```

## Ports, protocoles et flux
Sans objet : contrôle local. Sur un partage réseau, les droits effectifs sont l'intersection des droits du partage (SMB) et des ACL NTFS.

## Bonnes pratiques et configuration de référence
- Droits par groupes, désignés par SID dans les scripts.
- Sauvegarder l'ACL avant toute modification.
- Ajouter les ACE explicites, puis couper l'héritage.
- Contrôler la conformité par script ; corriger seulement après diagnostic de la cause.

## Pièges et points d'attention
- Bouton « Continuer » de l'Explorateur sur un dossier protégé : ajoute le compte personnel en contrôle total.
- Couper l'héritage avant d'avoir posé les ACE explicites : on peut se retirer tout accès.
- Fichier déplacé dans un dossier durci : il garde ses anciens droits.
- Hyper-V pose ses propres ACE (compte virtuel de chaque VM, SID de capacité, groupe `Virtual Machines`) : ne pas les supprimer en « nettoyant ».

## Méthode de dépannage
- **Accès refusé inattendu :** session élevée ? ACE héritée ou explicite ? refus explicite ? propriétaire ?
- **Durcissement contourné :** chercher une ACE nominative (`icacls <dossier> /T /C | Select-String '<compte>'`), sauvegarder, `/remove:g`, revérifier.
- **VM « accès refusé » sur son disque :** ACE du compte virtuel absente (disque copié) : rattacher le disque par Hyper-V.

## Comparaison avec les alternatives
- **Droits POSIX (Linux) :** propriétaire, groupe, autres, avec des ACL POSIX en complément ; pas d'héritage dynamique comme NTFS.
- **Droits de partage SMB :** s'ajoutent aux ACL NTFS ; le plus restrictif l'emporte.

## Questions d'entretien
- **Différence entre ACL et ACE ?** L'ACL est la liste attachée à l'objet ; l'ACE est une entrée (SID, droits, propagation, type).
- **Pourquoi désigner les groupes par SID ?** Les noms changent avec la langue de Windows ; le SID est stable, donc vérifiable par script.
- **Comment un administrateur non élevé peut-il garder l'accès à un dossier réservé aux Administrateurs ?** Par une ACE à son nom, que son jeton filtré conserve.

## Références
- Documentation Microsoft : `icacls`, contrôle de compte d'utilisateur (UAC), SID connus.
- Dépôt `hyperv-lab-platform` : ADR-004 et runbook de dépannage des ACL des dossiers Hyper-V.
