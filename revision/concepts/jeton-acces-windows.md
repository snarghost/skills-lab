# Jeton d'accès Windows et élévation (UAC) — fiche de révision
> **Catégorie :** concept · **Version de référence :** Windows 11, Windows Server 2025 · **Mise à jour :** 2026-12-18 · **Projets liés :** P0 `hyperv-lab-platform` (dossiers Hyper-V) ; P2 (Active Directory) à venir

## L'essentiel
- Le **jeton** dit **qui tu es** (SID (Security Identifier), groupes, privilèges) ; l'**ACL (Access Control List)** de l'objet dit **qui a le droit**. Windows compare les deux à l'ouverture.
- Le jeton est fabriqué à l'ouverture de session ; chaque programme lancé en reçoit une copie.
- Avec l'UAC (User Account Control), un administrateur reçoit **deux jetons** : un filtré pour l'usage courant, un complet après élévation.
- Dans le jeton filtré, le groupe Administrateurs est en **refus uniquement** : il n'autorise plus rien.
- **Le droit d'un groupe d'administrateurs demande l'élévation ; un droit nominatif ne la demande pas.**

## Rôle et cas d'usage
Le jeton sert à tous les contrôles d'accès locaux : fichiers, registre, services, processus. Il explique :
- un « accès refusé » alors que le compte est administrateur ;
- un ajout à un groupe qui ne s'applique pas tout de suite ;
- le risque d'une ACE (Access Control Entry) posée au nom d'une personne.

## Fonctionnement
```
Ouverture de session (compte membre des Administrateurs)
        |
        v
LSA (Local Security Authority) fabrique deux jetons liés
        |
        +--> jeton FILTRÉ  --> Explorateur --> programmes lancés normalement
        |
        +--> jeton COMPLET --> utilisé après l'élévation (UAC)

Ouverture d'un fichier
programme --(copie du jeton)--> contrôle d'accès <--(ACL)-- fichier
                                      |
                              autorisé ou refusé
```

| Contenu | Jeton filtré | Jeton complet |
|---|---|---|
| SID de l'utilisateur | actif | actif |
| Groupe Administrateurs (`S-1-5-32-544`) | refus uniquement | actif |
| Privilèges | réduits | complets |
| Niveau d'intégrité | moyen | élevé |

Exemple, sur un dossier réservé aux administrateurs et sans élévation :
1. **ACE « Administrateurs » seule :** le groupe est en refus uniquement, donc accès refusé.
2. **ACE nominative en plus :** le SID de l'utilisateur est actif dans les deux jetons, donc accès accordé, y compris à un logiciel malveillant lancé dans la session.

## Notions clés
- **SID :** identifiant unique d'un compte ou d'un groupe. Les ACL stockent des SID, pas des noms.
- **Refus uniquement (deny-only) :** le SID reste dans le jeton, mais ne compte que pour les ACE de refus.
- **Élévation :** lancement d'un **nouveau** processus avec le jeton complet. Un programme déjà ouvert ne change pas de jeton.
- **Héritage du jeton :** un programme lancé depuis une console élevée est élevé lui aussi.
- **Jeton figé :** l'appartenance aux groupes est lue à l'ouverture de session.
- **Privilège et permission :** un privilège porte sur le système (sauvegarder, déboguer) ; une permission porte sur un objet précis.

## Commandes et chemins utiles
```powershell
whoami /user      # SID de l'utilisateur
whoami /groups    # groupes ; comparer S-1-5-32-544 avec et sans élévation
whoami /priv      # privilèges

# La session est-elle élevée ?
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

Start-Process powershell -Verb RunAs    # ouvrir une console élevée
icacls <dossier>                        # lire les ACE
```

## Ports, protocoles et flux
Sans objet en local. Pour un accès distant (partage, WinRM (Windows Remote Management)), le serveur cible fabrique un jeton pour la session réseau, après l'authentification Kerberos ou NTLM (New Technology LAN Manager).

## Bonnes pratiques et configuration de référence
- Donner les droits à des **groupes**, jamais à une personne.
- Élever une console pour une tâche précise, puis la fermer.
- Séparer le compte courant et le compte d'administration.
- Conserver l'UAC active ; contrôler régulièrement les ACL des dossiers sensibles.

## Pièges et points d'attention
- **« Continuer » dans l'Explorateur** sur un dossier protégé ajoute une ACE nominative permanente.
- Le dossier courant de l'invite ne prouve pas l'élévation.
- Un ajout à un groupe n'a d'effet qu'après une nouvelle session.
- Le compte Administrateur intégré n'est pas filtré par défaut : tout ce qu'il lance est élevé.
- À distance, un compte **local** administrateur est filtré par défaut : accès refusé possible avec le bon mot de passe.

## Méthode de dépannage
- **« Accès refusé » avec un compte administrateur :** session élevée ? groupes du jeton (`whoami /groups`) ? ACL (`icacls`) ? groupe ajouté après l'ouverture de session ? ACE de refus ?
- **Accès accordé sans élévation à un dossier réservé :** chercher une ACE nominative, sauvegarder les ACL (`/save`), la retirer (`/remove:g "*<SID>"`), retester.

## Comparaison avec les alternatives
| | Windows (jeton et UAC) | Linux (sudo) |
|---|---|---|
| Identité d'un processus | jeton | UID, GID et capacités |
| Élévation | jeton complet après accord UAC | commande exécutée en `root` |
| Ajout à un groupe | effectif à la session suivante | effectif à la session suivante |

## Questions d'entretien
- **Un administrateur reçoit « accès refusé » sur un dossier réservé aux Administrateurs. Pourquoi ?** Jeton filtré par l'UAC, groupe en refus uniquement : il faut une console élevée.
- **Pourquoi éviter une ACE nominative ?** Le SID personnel est actif sans élévation : tout programme de la session obtient le droit.
- **J'ai ajouté un utilisateur à un groupe, il n'a toujours pas accès.** Le jeton date de l'ouverture de session : la rouvrir, puis vérifier avec `whoami /groups`.

## Références
- Microsoft Learn : « Access tokens », « How User Account Control works », `whoami`, `icacls`.
- Fiche liée : [ACL NTFS](acl-ntfs.md).
