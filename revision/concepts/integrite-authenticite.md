# Intégrité et authenticité — fiche de révision
> **Catégorie :** concept · **Version de référence :** SHA-256, GnuPG 2.x · **Mise à jour :** 2026-12-13 · **Projets liés :** hyperv-lab-platform

## L'essentiel
- **Intégrité :** le fichier n'a pas été modifié ni abîmé. Preuve : son **empreinte** (SHA-256) est identique à celle publiée.
- **Authenticité :** le fichier vient bien de l'éditeur. Preuve : une **signature** valide, faite avec la clé privée de l'éditeur et vérifiée avec sa clé publique.
- Une empreinte seule ne prouve pas l'authenticité : un attaquant qui contrôle le site remplace le fichier **et** la liste d'empreintes.
- Le maillon faible est la clé publique : son **empreinte** se contrôle par un **canal indépendant** du téléchargement.
- Secure Boot, SSH et les certificats TLS reposent sur la même chaîne de confiance.

## Rôle et cas d'usage
- Vérifier une image d'installation, un paquet ou un outil avant de l'utiliser : protection contre la corruption et contre les attaques de la chaîne d'approvisionnement.
- En entreprise : les supports vérifiés sont rangés dans une bibliothèque interne, avec leur empreinte notée dans l'inventaire.

## Fonctionnement
```
Empreinte de la clé contrôlée (canal indépendant)
        │
        ▼
Signature valide de SHA256SUMS ──► la liste est authentique
        │
        ▼
Empreinte de l'ISO = ligne de la liste ──► l'ISO est authentique et intacte
```
L'éditeur signe une **liste** d'empreintes (`SHA256SUMS` et `SHA256SUMS.gpg`) plutôt que chaque image : une signature couvre toutes les images. La vérification se fait donc en deux temps, et aucun ne suffit seul.

## Notions clés
- **Fonction de hachage :** transforme un fichier en une empreinte de taille fixe ; un seul bit modifié change toute l'empreinte.
- **Signature :** empreinte chiffrée avec la clé privée ; quiconque a la clé publique peut la vérifier, personne d'autre ne peut la produire.
- **Empreinte de clé :** identifiant complet d'une clé publique (40 caractères pour une clé OpenPGP), à comparer en entier.
- **Avertissement GnuPG « not certified » :** l'utilisateur n'a pas certifié la clé lui-même ; normal si l'empreinte a été comparée à une source indépendante.

## Commandes et chemins utiles
```bash
# Linux / WSL
gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys <empreinte>
gpg --list-keys --with-fingerprint <empreinte>
gpg --verify SHA256SUMS.gpg SHA256SUMS
sha256sum --check --ignore-missing SHA256SUMS
```
```powershell
# Windows
Get-FileHash -Path <fichier> -Algorithm SHA256
```

## Ports, protocoles et flux
| Source | Destination | Port | Protocole | Rôle |
|---|---|---|---|---|
| Poste | Serveur de clés | 11371 (ou 80) | HKP | Récupération d'une clé publique OpenPGP |
| Poste | Miroir de téléchargement | 443 / 80 | HTTPS / HTTP | Image, liste d'empreintes, signature |

## Bonnes pratiques et configuration de référence
- Télécharger l'image, la liste d'empreintes et la signature ; vérifier la signature, puis l'empreinte.
- Comparer l'empreinte complète de la clé à une source indépendante.
- Recalculer l'empreinte après une copie vers l'emplacement définitif.
- Noter l'empreinte de référence dans la documentation.

## Pièges et points d'attention
- Récupérer la clé publique sur le même site que le fichier, sans contrôle de son empreinte : la signature « valide » ne prouve rien.
- Comparer seulement les premiers caractères d'une empreinte.
- `BAD signature` : on arrête tout, on ne cherche pas à contourner.

## Méthode de dépannage
- **Empreinte différente :** téléchargement interrompu ? bon fichier (nom exact dans la liste) ? nouveau téléchargement, puis nouvelle vérification.
- **Délai dépassé sur le serveur de clés :** port 11371 filtré ; utiliser le port 80.
- **`BAD signature` :** liste ou signature modifiée ; ne pas utiliser le fichier, retélécharger depuis la source officielle.

## Comparaison avec les alternatives
- **Somme de contrôle seule (MD5, SHA-1, SHA-256) :** intégrité seulement.
- **Signature OpenPGP :** intégrité et authenticité, confiance par empreinte de clé.
- **Signature par certificat (Authenticode, TLS) :** confiance déléguée à une autorité de certification.

## Questions d'entretien
- **Différence entre intégrité et authenticité ?** L'empreinte prouve que le fichier est intact ; la signature prouve qui l'a publié.
- **Pourquoi vérifier l'empreinte de la clé publique ?** Sans ce contrôle, un attaquant fournit sa propre clé, sa liste signée et son fichier, et tout semble valide.
- **Lien avec Secure Boot ?** Même principe : le firmware vérifie la signature de chaque élément de démarrage avec les certificats qu'il connaît.

## Références
- Documentation d'Ubuntu : « Ubuntu image integrity verification ».
- Documentation GnuPG.
- Dépôt `hyperv-lab-platform` : runbook de création d'une VM Linux de génération 2, étape 1.
