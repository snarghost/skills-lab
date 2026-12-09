# Active Directory et stratégies de groupe — fiche de révision
> **Catégorie :** outil · **Version de référence :** AD DS (Active Directory Domain Services), Windows Server 2025 · **Mise à jour :** 2026-12-09 · **Projets liés :** hors projet pour l'instant ; sera rattachée à `active-directory-infrastructure` (P2)

## L'essentiel
- AD DS est l'**annuaire central** d'un réseau Windows : identités (comptes, groupes, ordinateurs), authentification unique et autorisations.
- Organisation : **forêt → domaines → OU (unités d'organisation)** ; l'annuaire est hébergé et répliqué par **au moins 2 DC (contrôleurs de domaine)**.
- **Le DNS (Domain Name System) est la première dépendance** : les postes trouvent les DC par des enregistrements SRV. Deuxième dépendance : **l'heure** (Kerberos refuse plus de 5 minutes d'écart).
- Les **GPO (Group Policy Objects)** appliquent une configuration à des ordinateurs ou à des utilisateurs, dans l'ordre **LSDOU** ; la dernière appliquée l'emporte.
- Droits sur les ressources : méthode **AGDLP**, jamais d'utilisateur directement dans une ACL (Access Control List).

## Rôle et cas d'usage
- Ouverture de session et authentification (Kerberos) sur tout le domaine.
- Gestion centralisée des comptes, des groupes et des droits sur les partages.
- Configuration et sécurité des postes et des serveurs par GPO.
- Source d'identité pour d'autres services : Wi-Fi en 802.1X via RADIUS (Remote Authentication Dial-In User Service), VPN, applications (LDAP (Lightweight Directory Access Protocol)), synchronisation vers Entra ID.
- Pas adapté seul aux identités cloud ou externes : on l'étend avec Entra ID (hybride).

## Fonctionnement
```
Forêt  ad.exemple.internal
└── Domaine  ad.exemple.internal
    ├── DC1 ◄──── réplication multimaître ────► DC2      (DNS intégré à l'AD sur chaque DC)
    ├── OU Siège
    │   ├── OU Utilisateurs  ◄── GPO « Lecteurs réseau » (configuration utilisateur)
    │   └── OU Ordinateurs   ◄── GPO « Sécurité postes » (configuration ordinateur)
    └── OU Serveurs

Ouverture de session d'un poste :
1. Requête DNS (SRV _ldap._tcp.dc._msdcs.<domaine>) → adresse d'un DC
2. Authentification Kerberos (TGT (Ticket Granting Ticket), puis tickets de service)
3. Application des GPO ordinateur (démarrage) puis utilisateur (ouverture de session), lues dans SYSVOL
```

## Notions clés
- **DC (contrôleur de domaine) :** serveur qui héberge une copie de l'annuaire (`NTDS.dit`) et le dossier `SYSVOL` (scripts et GPO). Réplication **multimaître** : chaque DC accepte des modifications.
- **Rôles FSMO (Flexible Single Master Operations) :** 5 opérations confiées à un seul DC.
  - Par domaine : PDC Emulator (source de temps du domaine, changements de mot de passe, verrouillages), RID Master (distribue les blocs d'identifiants relatifs), Infrastructure Master.
  - Par forêt : Schema Master, Domain Naming Master.
- **Sites :** découpage physique (sous-réseaux) pour que les postes s'authentifient auprès d'un DC proche et pour maîtriser la réplication entre sites distants.
- **Groupes :**
  - type : sécurité (droits) ou distribution (messagerie) ;
  - étendue : domaine local (permissions sur les ressources), global (rôles métier), universel (usage multidomaine).
- **AGDLP :** comptes (**A**) → groupes **G**lobaux métier → groupes de **D**omaine **L**ocal de droits → **P**ermissions. Changer les droits d'une personne revient à changer ses appartenances, sans toucher aux ACL.
- **GPO :**
  - deux parties, Configuration ordinateur (au démarrage) et Configuration utilisateur (à l'ouverture de session) ;
  - ordre **LSDOU** : Local, Site, Domaine, OU (de la plus haute à la plus proche) ;
  - **Enforced** : force une GPO malgré un conflit plus bas ; **Block Inheritance** : une OU refuse les GPO héritées (sauf celles en Enforced) ;
  - filtrage par groupe de sécurité (droits « Lecture » et « Appliquer la stratégie de groupe ») ou par filtre WMI (Windows Management Instrumentation) ;
  - rafraîchissement automatique toutes les 90 minutes environ, avec un décalage aléatoire de 0 à 30 minutes (5 minutes sur les DC).
- **Corbeille AD :** permet de restaurer un objet supprimé avec ses attributs ; à activer (irréversible) dès la création de la forêt.

## Commandes et chemins utiles
**Vérifier l'application des GPO (sur le poste)**
```powershell
gpupdate /force                     # forcer l'application immédiate
gpresult /r                         # résumé : GPO appliquées et refusées
gpresult /h C:\Temp\gpo.html        # rapport détaillé (session élevée pour la partie ordinateur)
```
**Santé de l'annuaire (sur un DC)**
```powershell
dcdiag /v                           # tests de santé du DC
repadmin /replsummary               # état de la réplication entre DC
repadmin /showrepl                  # détail par partenaire de réplication
netdom query fsmo                   # qui détient les rôles FSMO
nltest /dsgetdc:ad.exemple.internal # quel DC le poste utilise
```
**Administration en PowerShell (module ActiveDirectory)**
```powershell
Get-ADUser -Identity jdupont -Properties MemberOf
Get-ADGroupMember -Identity "GG-Compta"
New-ADOrganizationalUnit -Name "Siege" -Path "DC=ad,DC=exemple,DC=internal"
Get-GPO -All | Select-Object DisplayName, GpoStatus
Get-GPResultantSetOfPolicy -ReportType Html -Path C:\Temp\rsop.html
```
**Chemins**
- Base de l'annuaire : `C:\Windows\NTDS\NTDS.dit`
- GPO et scripts : `\\<domaine>\SYSVOL\<domaine>\Policies\`
- Console : GPMC (Group Policy Management Console, `gpmc.msc`), Utilisateurs et ordinateurs AD (`dsa.msc`).

## Ports, protocoles et flux
| Source | Destination | Port | Protocole | Rôle |
|---|---|---|---|---|
| Poste | DC | 53 | UDP/TCP | DNS : localisation des DC (SRV) |
| Poste | DC | 88 | UDP/TCP | Kerberos : authentification |
| Poste | DC | 389 / 636 | TCP (et UDP 389) | LDAP / LDAPS (LDAP sur TLS) |
| Poste | DC | 445 | TCP | SMB (Server Message Block) : lecture de SYSVOL (GPO, scripts) |
| Poste | DC | 123 | UDP | NTP (Network Time Protocol) : synchronisation de l'heure |
| Poste | DC | 135 + 49152–65535 | TCP | RPC (Remote Procedure Call) |
| DC | DC | 389, 88, 135, 445, RPC dynamique | TCP/UDP | Réplication de l'annuaire et de SYSVOL (DFSR (Distributed File System Replication)) |
| Global Catalog | Poste | 3268 / 3269 | TCP | Recherche dans toute la forêt |

## Bonnes pratiques et configuration de référence
- Au moins **2 DC** par domaine, idéalement en Server Core, et un DC par site distant si le lien est fragile.
- Les postes et serveurs pointent leur DNS **vers les DC**, jamais vers un DNS public.
- Le PDC Emulator se synchronise sur une source de temps externe fiable ; les autres machines suivent la hiérarchie du domaine.
- Une OU par type d'objet et par site ; ne pas laisser les objets dans les conteneurs par défaut (`Users`, `Computers`) qui ne reçoivent pas de GPO d'OU.
- GPO petites et nommées clairement (par fonction), documentées ; ne pas modifier la « Default Domain Policy » au-delà des mots de passe et du verrouillage.
- AGDLP et conventions de nommage (`GG-` global, `DL-` domaine local).
- Moindre privilège : comptes d'administration séparés des comptes de travail ; les administrateurs du domaine ne se connectent qu'aux DC.
- Corbeille AD activée ; sauvegarde de l'état du système (System State) des DC, testée par une restauration.

## Pièges et points d'attention
- **DNS du poste vers un DNS public ou la box :** le poste ne trouve pas le domaine (échec de jonction, GPO non appliquées).
- **Objet dans le mauvais conteneur :** un utilisateur dans `Users` ne reçoit pas la GPO liée à une OU.
- **Paramètre du mauvais côté :** une GPO qui contient seulement des paramètres ordinateur, liée à une OU d'utilisateurs, ne fait rien.
- **Filtrage de sécurité :** retirer « Utilisateurs authentifiés » sans donner la **lecture** au groupe ciblé ou aux ordinateurs bloque l'application de la GPO.
- **Écart d'heure supérieur à 5 minutes :** échecs Kerberos.
- **Qui peut lire `NTDS.dit` (ou le disque virtuel d'un DC) possède tous les comptes du domaine.**
- Restaurer un DC à partir d'un instantané de VM non prévu pour l'AD peut corrompre la réplication : utiliser une sauvegarde de l'état du système.

## Méthode de dépannage
- **Symptôme : une GPO ne s'applique pas.**
  1. `gpresult /r` (ou `/h`) sur le poste : GPO appliquée, refusée (sécurité, WMI) ou absente ?
  2. Lien : GPO liée à la bonne OU, objet bien placé dans cette OU ?
  3. Côté : paramètre ordinateur ou utilisateur, cohérent avec l'objet visé ?
  4. Filtrage : droits « Lecture » et « Appliquer » pour le groupe ciblé ; filtre WMI.
  5. Conflit : GPO plus proche qui l'écrase, Block Inheritance, Enforced.
  6. Infrastructure : DNS du poste vers un DC, réplication de SYSVOL (`dcdiag`, `repadmin /replsummary`).
  - Causes fréquentes : objet hors de l'OU, filtrage de sécurité incomplet, paramètre du mauvais côté.
- **Symptôme : « relation d'approbation » perdue entre le poste et le domaine.**
  1. Se connecter avec un compte local, vérifier le DNS et l'heure.
  2. `Test-ComputerSecureChannel -Repair -Credential <admin du domaine>`.
  - Causes fréquentes : poste restauré d'une ancienne image, longue période hors réseau.
- **Symptôme : modifications non visibles d'un site à l'autre.**
  1. `repadmin /replsummary`, puis `/showrepl` sur le DC en échec.
  2. Vérifier DNS, heure, flux réseau entre DC.
  - Causes fréquentes : flux filtré par un pare-feu, DNS incorrect sur un DC, DC hors ligne depuis trop longtemps.

## Comparaison avec les alternatives
- **Entra ID (ex-Azure AD) :** annuaire cloud, authentification moderne (OAuth 2.0, SAML), pas d'OU ni de GPO ; gestion des postes par Intune. En pratique, hybride avec AD via Entra Connect.
- **Samba AD :** implémentation libre compatible AD, adaptée aux petits environnements Linux.
- **FreeIPA :** annuaire et Kerberos pour les environnements Linux.
- **OpenLDAP :** annuaire LDAP générique, sans GPO ni intégration Windows native.

## Questions d'entretien
- **« Une GPO ne s'applique pas, que faites-vous ? »** → La méthode de dépannage ci-dessus, en commençant par `gpresult` et en finissant par la santé de l'infrastructure (DNS, SYSVOL).
- **« `gpresult` indique une GPO refusée (sécurité). Cause probable ? »** → Le filtrage de sécurité : le compte ou l'ordinateur n'a pas les droits « Lecture » et « Appliquer la stratégie de groupe ».
- **« Pourquoi AGDLP ? »** → Droits gérés par l'appartenance aux groupes : moins d'ACL à modifier, audit plus simple, moins d'erreurs ; les ACL restent stables.
- **« Que sont les rôles FSMO ? Que se passe-t-il si le PDC Emulator tombe ? »** → 5 rôles à maître unique ; sans PDC Emulator : synchronisation de l'heure et changements de mot de passe perturbés ; on transfère le rôle, ou on le saisit si le DC est perdu.
- **« Pourquoi au moins deux DC ? »** → Disponibilité de l'authentification et du DNS, et possibilité de maintenance sans interruption.
- **« Quel lien entre AD et DNS ? »** → Les postes localisent les DC par des enregistrements SRV ; un DNS mal configuré est la première cause de panne AD.

## Références
- Microsoft Learn, *Active Directory Domain Services overview* et *Group Policy overview*.
- Microsoft Learn, *FSMO roles in Active Directory*.
- Microsoft Learn, *Service overview and network port requirements for Windows*.
