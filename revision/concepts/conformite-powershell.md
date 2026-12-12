# Contrôle de conformité en PowerShell — fiche de révision
> **Catégorie :** concept · **Version de référence :** Windows PowerShell 5.1 et PowerShell 7.6 LTS · **Mise à jour :** 2026-12-11 · **Projets liés :** P0 `hyperv-lab-platform` (`scripts/Test-KerlabHost.ps1`), P3 supervision et P5 automatisation (à venir)

## L'essentiel
- Un contrôle de conformité compare l'**état attendu** à l'**état observé** et **ne corrige rien** : la correction est une modification, avec relevé, validation et trace.
- Il renvoie des **objets** (un par contrôle) et un **code de sortie** (0 conforme, 1 écart) : l'appelant (humain, test, supervision, CI) choisit l'usage et le format.
- Chaque contrôle est isolé : une erreur le passe en KO sans arrêter les autres.
- Compatibilité 5.1 et 7 : CIM plutôt que WMI, pas de syntaxe propre à la 7, cas particuliers traités explicitement, tests sous les deux versions.
- Lancé par `-File`, un tableau peut ne jamais s'afficher : convertir en texte côté appelant (`Out-String`).

## Rôle et cas d'usage
- Prouver qu'un serveur est conforme après une installation (critère de fin d'un runbook).
- Détecter une dérive de configuration (réglage modifié par une mise à jour, une erreur, un outil).
- Alimenter la supervision ou une CI (intégration continue) par le code de sortie.
- À ne pas utiliser pour corriger : un outil de correction distinct (script, DSC, Ansible) applique l'état voulu, de façon tracée.

## Fonctionnement
```
Paramètres (état attendu : seuils, chemins, SID)
        │
        ▼
Invoke-Check × N ──► { Controle, Attendu, Observe, Statut }   (try/catch : erreur = KO)
        │
        ├─► pipeline : objets            → Where-Object, Pester, supervision, export JSON
        ├─► Write-Host : résumé humain   → en plus des objets, jamais à leur place
        └─► exit 0 | 1                   → Planificateur de tâches, CI, $LASTEXITCODE
```
C'est la logique de DSC (Desired State Configuration) : une fonction *Test* (constater) séparée d'une fonction *Set* (appliquer).

## Notions clés
- **Lecture seule** : le contrôle peut être lancé à tout moment, sans risque, par n'importe quel outil.
- **Objet plutôt que texte** : un objet se filtre, se trie, se compte et se sérialise ; du texte coloré ne se lit qu'à l'œil.
- **Code de sortie** : le contrat universel entre un script et ce qui le lance. `exit` dans un script fixe `$LASTEXITCODE` chez l'appelant.
- **Paramètres pour l'état attendu** : on peut simuler un écart (seuil impossible) sans toucher au système, et réutiliser le script ailleurs.
- **CIM** (Common Information Model) : `Get-CimInstance` remplace `Get-WmiObject`, absent de PowerShell 7. Exemples : `Win32_OperatingSystem`, `Win32_ComputerSystem`, `Win32_OptionalFeature`, `Win32_LogicalDisk`.
- **Aide basée sur les commentaires** : bloc `<# .SYNOPSIS .DESCRIPTION .PARAMETER .EXAMPLE .NOTES .OUTPUTS #>` en tête de script, lu par `Get-Help`.
- **`#Requires`** : prérequis vérifiés avant l'exécution (`-Version 5.1`, `-RunAsAdministrator`).

## Commandes et chemins utiles
**Structure minimale**
```powershell
#Requires -Version 5.1
#Requires -RunAsAdministrator

<#
.SYNOPSIS
    Vérifie ...
#>
[CmdletBinding()]
param([int]$MinFreeSpaceGB = 70)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

function Invoke-Check {
    param([Parameter(Mandatory)][string]$Name, [Parameter(Mandatory)][string]$Expected, [Parameter(Mandatory)][scriptblock]$Test)
    try   { $r = & $Test; $observed = [string]$r.Observe; $passed = [bool]$r.Ok }
    catch { $observed = "Erreur : $($_.Exception.Message)"; $passed = $false }
    [pscustomobject]@{ Controle = $Name; Attendu = $Expected; Observe = $observed; Statut = $(if ($passed) { 'OK' } else { 'KO' }) }
}

$results = @( Invoke-Check -Name 'Espace libre C:' -Expected ">= $MinFreeSpaceGB Go" -Test {
    $free = [math]::Round((Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'").FreeSpace / 1GB, 1)
    @{ Observe = "$free Go"; Ok = ($free -ge $MinFreeSpaceGB) } } )

$results
exit $(if (@($results | Where-Object Statut -eq 'KO').Count -gt 0) { 1 } else { 0 })
```
**Exploiter**
```powershell
.\Test-X.ps1 ; $LASTEXITCODE                                  # interactif
.\Test-X.ps1 | Where-Object Statut -eq 'KO' | Format-List     # écarts, sans troncature
.\Test-X.ps1 -MinFreeSpaceGB 100000                           # test négatif : KO et code 1
```
**Tester sous les deux versions, sans profil**
```powershell
powershell.exe -NoProfile -Command "& '.\Test-X.ps1' | Format-Table -AutoSize | Out-String -Width 300; exit `$LASTEXITCODE"
pwsh.exe       -NoProfile -Command "& '.\Test-X.ps1' | Format-Table -AutoSize | Out-String -Width 300; exit `$LASTEXITCODE"
```
**Vérifier l'aide**
```powershell
Get-Help .\Test-X.ps1 -Examples
```

## Ports, protocoles et flux
Sans objet en local. À distance : `Invoke-Command` sur WinRM (TCP 5985 en HTTP, 5986 en HTTPS), ou PowerShell Direct vers une VM Hyper-V depuis l'hôte (sans réseau).

## Bonnes pratiques et configuration de référence
- Lecture seule, un objet par contrôle, un code de sortie.
- Chaque contrôle dans un `try/catch` ; `Set-StrictMode -Version Latest` et `$ErrorActionPreference = 'Stop'` pour que les erreurs soient attrapées.
- État attendu en paramètres, avec des valeurs par défaut documentées.
- Comparer des identifiants stables (SID, numéros de build, états numériques CIM) plutôt que des libellés localisés.
- Aide intégrée avec des exemples, dont l'appel non interactif.
- Tester les deux versions de PowerShell, le cas conforme et un cas non conforme simulé.

## Pièges et points d'attention
- **`#Requires` collé au bloc `<#`** : les commentaires adjacents forment un seul groupe, et `Get-Help` n'affiche que la syntaxe. Laisser une ligne vide.
- **Affichage différé** : sans format défini pour l'objet, PowerShell attend avant d'afficher un tableau. Si le processus se termine avant (`-File`, `-Command`), le tableau est perdu ; le code de sortie reste correct. Solution : `| Format-Table | Out-String` dans le pipeline de l'appelant.
- **Colonnes tronquées (`…`)** : `Format-List` affiche toutes les propriétés.
- **`Get-WmiObject`** n'existe plus en 7 : utiliser `Get-CimInstance`.
- **Syntaxe propre à la 7** (`? :`, `??`, `&&`, `||`) : erreur d'analyse sous 5.1.
- **`Get-Content -Encoding Byte`** (5.1) devient `-AsByteStream` (7).
- **Chemins relatifs** : ils dépendent du dossier courant ; lire l'invite avant de lancer.
- **Corriger dans le contrôle** : masque la cause et rend le script dangereux à lancer en automatique.

## Méthode de dépannage
**Un contrôle passe en KO**
1. `| Where-Object Statut -eq 'KO' | Format-List` pour lire `Observe` en entier.
2. Relancer la commande sous-jacente à la main (`icacls`, `Get-VMHost`, `Get-CimInstance`).
3. Distinguer un vrai écart (suivre le runbook de correction) d'une erreur du contrôle (message « Erreur : … » dans `Observe`).

**`Get-Help` n'affiche que la syntaxe**
1. Lire le début du fichier : bloc en tête, mots-clés valides, ligne vide après `#Requires`.

**Rien ne s'affiche avec `-File`**
1. Vérifier `$LASTEXITCODE` : s'il est cohérent, c'est l'affichage différé ; utiliser `Out-String`.

## Comparaison avec les alternatives
| Outil | Usage | Limite |
|---|---|---|
| Script de contrôle PowerShell | Simple, sans dépendance, lisible | À planifier et à superviser soi-même |
| Pester | Tests structurés, rapports pour la CI | Module à installer ; s'appuie volontiers sur un script de contrôle |
| DSC / Azure Machine Configuration | Test et application de l'état voulu, à l'échelle | Plus lourd à mettre en place |
| Ansible (mode `--check`) | Contrôle et application multi-systèmes | Infrastructure d'automatisation nécessaire |

## Questions d'entretien
- **Pourquoi un script de contrôle ne doit-il pas corriger ?** Il doit pouvoir tourner partout sans risque ; une correction est une modification qui exige relevé, validation et trace ; corriger en silence masque la cause d'une dérive.
- **Pourquoi des objets et un code de sortie plutôt que des messages colorés ?** Les objets se filtrent et s'exploitent par d'autres outils ; le code de sortie est compris par le Planificateur de tâches, la CI et la supervision.
- **Comment rendre un script compatible PowerShell 5.1 et 7 ?** Viser 5.1, éviter la syntaxe et les cmdlets propres à une version, préférer CIM, traiter explicitement les différences, encoder en UTF-8 avec BOM, tester sous les deux.
- **Comment prouver qu'un contrôle détecte vraiment un écart ?** Un test négatif : simuler un écart par un paramètre, sans modifier le système, et vérifier le KO et le code 1.

## Références
- Microsoft Learn : about_Comment_Based_Help.
- Microsoft Learn : about_Requires.
- Microsoft Learn : Differences between Windows PowerShell 5.1 and PowerShell 7.x.
- Microsoft Learn : Get-CimInstance.
- Microsoft Learn : Desired State Configuration overview.
