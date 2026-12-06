# Encodage et version des scripts PowerShell — fiche de révision
> **Catégorie :** concept · **Version de référence :** Windows PowerShell 5.1 et PowerShell 7.6 LTS (Long Term Support) · **Mise à jour :** 2026-12-06 · **Projets liés :** `hyperv-lab-platform` (P0), puis tous les dépôts contenant des scripts PowerShell

## L'essentiel
- Deux moteurs coexistent sous Windows : **Windows PowerShell 5.1** (`powershell.exe`, intégré partout) et **PowerShell 7** (`pwsh.exe`, à installer).
- Sans **BOM (Byte Order Mark)**, Windows PowerShell 5.1 lit un `.ps1` en ANSI : un « é » enregistré en UTF-8 devient « Ã© ».
- Règle retenue : scripts **écrits pour 5.1, compatibles 7.6**, enregistrés en **UTF-8 avec BOM**.
- Une règle d'encodage ne compte que si elle est **appliquée par l'éditeur** et **prouvée** par les octets du fichier (`EF BB BF`).
- **Encodage** (comment les caractères deviennent des octets) et **fins de ligne** (CRLF ou LF) sont deux sujets distincts.

## Rôle et cas d'usage
- Écrire des scripts d'administration qui s'exécutent sur tout Windows, y compris Windows Server Core, sans dépendance supplémentaire.
- Garantir l'affichage correct des messages en français, et la fiabilité des comparaisons de chaînes et des chemins accentués.

## Fonctionnement
```
Fichier .ps1 sur disque                      Lecture par le moteur
─────────────────────────────────────────    ──────────────────────────────────────────
EF BB BF 23 20 C3 A9  (UTF-8 avec BOM)   →   5.1 : « # é »   7 : « # é »
23 20 C3 A9           (UTF-8 sans BOM)   →   5.1 : « # Ã© »  7 : « # é »
```
- **5.1 :** BOM présent → UTF-8 ; pas de BOM → page de code ANSI du système (1252 en français).
- **7 :** UTF-8 par défaut, avec ou sans BOM.

## Notions clés
- **UTF-8 :** encodage Unicode sur 1 à 4 octets. « é » s'écrit `C3 A9`.
- **BOM :** signature de 3 octets (`EF BB BF`) au début d'un fichier UTF-8. Elle annonce l'encodage.
- **ANSI (page de code 1252) :** ancien encodage Windows sur un octet. Il lit `C3 A9` comme deux caractères, « Ã » et « © ».
- **LTS / STS (Standard Term Support) :** PowerShell 7 alterne des versions LTS (7.4, puis 7.6, supportée jusqu'au 14 novembre 2028) et des versions STS (7.5, puis 7.7). En production, on standardise sur une LTS.
- **`.editorconfig` :** fichier standard, lu par la plupart des éditeurs, qui fixe l'encodage, les fins de ligne et l'indentation par type de fichier.
- **`.gitattributes` :** fixe les fins de ligne dans le dépôt Git (`eol=crlf`, `eol=lf`). Il ne gère pas l'encodage.

## Commandes et chemins utiles
**Versions installées**
```powershell
powershell -NoProfile -Command '$PSVersionTable.PSVersion.ToString()'   # 5.1.x
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.ToString()'         # 7.6.x
```
**Installer une LTS et la figer**
```powershell
winget show --id Microsoft.PowerShell --exact --versions
winget install --id Microsoft.PowerShell --exact --version 7.6.10 --source winget
winget pin add --id Microsoft.PowerShell --version '7.6.*'
winget pin list
```
**Vérifier l'encodage d'un fichier (premiers octets)**
```powershell
(Get-Content .\script.ps1 -Encoding Byte -TotalCount 3) -join ' '        # 5.1 : 239 187 191 = BOM
(Get-Content .\script.ps1 -AsByteStream -TotalCount 3) -join ' '         # 7 : même contrôle
```
**Configuration de l'éditeur (VS Code)**
```jsonc
// .vscode/settings.json, versionné dans le dépôt
{ "[powershell]": { "files.encoding": "utf8bom" } }
```
```ini
# .editorconfig
[*.{ps1,psm1,psd1}]
charset = utf-8-bom
end_of_line = crlf
```

## Ports, protocoles et flux
Sans objet.

## Bonnes pratiques et configuration de référence
- Écrire pour le **plus petit dénominateur commun** (5.1) quand les scripts doivent tourner sur des serveurs tels qu'ils sont livrés, puis les tester sous 5.1 et sous 7.
- Enregistrer `.ps1`, `.psm1` et `.psd1` en **UTF-8 avec BOM**.
- Appliquer la règle à deux niveaux : `.editorconfig` (multi-éditeurs) et `.vscode/settings.json` (VS Code).
- Aligner `.editorconfig` sur `.gitattributes` pour les fins de ligne.
- Installer PowerShell 7 dans sa version **LTS**, et **l'épingler** pour éviter une montée de version subie.
- En équipe, contrôler automatiquement les scripts (PSScriptAnalyzer) dans une chaîne d'intégration continue.

## Pièges et points d'attention
- **VS Code enregistre par défaut en UTF-8 sans BOM.**
- **L'extension EditorConfig de VS Code peut ne pas appliquer `charset` :** il faut vérifier les octets, et utiliser au besoin `files.encoding` dans `.vscode/settings.json`.
- **Les réglages d'un dossier `.vscode` ne s'appliquent que si le dossier est ouvert comme espace de travail** (`code .`).
- **winget installe la dernière version stable,** qui peut être une STS : vérifier la version installée.
- **Le BOM règle l'encodage, pas la portabilité :** un script qui utilise des modules ou des commandes propres à Windows ne tourne pas sous Linux.
- **Des différences existent entre les moteurs :** par exemple, `Get-Content -Encoding Byte` (5.1) devient `-AsByteStream` (7).
- **Windows PowerShell 5.1 :** `echo … > fichier` produit de l'UTF-16. Créer les fichiers avec l'éditeur.

## Méthode de dépannage
- **Caractères accentués altérés à l'exécution (« Ã© »)**
  1. Vérifier le moteur utilisé (`$PSVersionTable`).
  2. Lire les 3 premiers octets du fichier.
  3. Cause fréquente : fichier en UTF-8 sans BOM, exécuté par 5.1. Correction : réenregistrer en UTF-8 avec BOM (barre d'état de VS Code, puis « Save with Encoding »).
- **Avertissements CRLF/LF à chaque commit**
  1. Comparer `.gitattributes` et `.editorconfig`.
  2. Cause fréquente : des fins de ligne imposées par l'éditeur, différentes de celles imposées par Git.

## Comparaison avec les alternatives
| Option | Avantages | Inconvénients |
|---|---|---|
| 5.1 + compatible 7, UTF-8 avec BOM | fonctionne partout sans installation | langage limité aux fonctions de la 5.1 |
| PowerShell 7 seul, UTF-8 sans BOM | langage moderne, encodage standard | PowerShell 7 à déployer et à maintenir sur chaque serveur |
| Scripts en ASCII uniquement | aucun problème d'encodage | pas d'accents dans les messages et les commentaires |

## Questions d'entretien
- **« Vos scripts affichent "Ã©" sur un serveur : pourquoi ? »**
  Le fichier est en UTF-8 sans BOM, et Windows PowerShell 5.1 l'a lu en ANSI. Il faut l'enregistrer en UTF-8 avec BOM, et imposer cette règle par la configuration de l'éditeur.
- **« Windows PowerShell 5.1 ou PowerShell 7 pour vos scripts d'administration ? »**
  Cela dépend du parc. 5.1 est présent partout, Core compris, sans dépendance ; PowerShell 7 apporte un langage moderne, mais doit être déployé, mis à jour et suivi en version. Un bon compromis consiste à écrire pour 5.1 et à tester sous 7.
- **« LTS ou STS pour PowerShell 7 en production ? »**
  La LTS : un support plus long, et uniquement des correctifs de sécurité et de maintenance. On l'épingle pour éviter les montées de version non maîtrisées.

## Références
- Microsoft Learn : [about_Character_Encoding](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_character_encoding).
- Microsoft Learn : [cycle de vie du support de PowerShell](https://learn.microsoft.com/powershell/scripting/install/powershell-support-lifecycle).
- EditorConfig : [editorconfig.org](https://editorconfig.org).
