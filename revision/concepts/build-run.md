# Build, Run et niveaux de support — fiche de révision
> **Catégorie :** concept · **Version de référence :** ITIL 4 (Information Technology Infrastructure Library) pour le vocabulaire · **Mise à jour :** 2026-12-09 · **Projets liés :** hors projet (s'applique à tous les projets Kerlab)

## L'essentiel
- Une DSI (direction des systèmes d'information) sépare souvent son activité en **Build** (construire et faire évoluer le SI (système d'information) par projets) et **Run** (le faire fonctionner au quotidien).
- Le Build a un début, une fin et un livrable ; le Run est continu : c'est le MCO (maintien en condition opérationnelle).
- **Un bon Build se juge en Run** : un projet n'est terminé que lorsqu'il est documenté, supervisé, sauvegardé et transmis à l'exploitation.
- Le support est organisé en **niveaux (N0 à N4)** : chaque niveau traite ce qu'il peut et escalade le reste.
- L'équipe Build porte le plus souvent le niveau 3 sur ce qu'elle a construit.

## Rôle et cas d'usage
- **Build :** migration de serveurs de fichiers, refonte d'une architecture d'accès distant, remplacement de pare-feu, déploiement d'un nouveau site, mise en place d'une politique de prévention des fuites de données.
- **Run :** supervision, incidents, demandes courantes (comptes, droits), correctifs, sauvegardes et tests de restauration.
- **Usage du vocabulaire :** comprendre une fiche de poste (« orienté Build », « expérience significative en Build »), se situer dans une organisation, organiser la passation d'un projet.

## Fonctionnement
```
            BUILD (projet)                                    RUN (continu)
Cadrage → Conception → Déploiement → Recette → Passation  ──►  Supervision · Incidents · Demandes
(besoin,   (architecture, (installation, (tests avant   (doc, runbooks,  · Correctifs · Sauvegardes
 budget,    choix          migration)     mise en        supervision,
 planning)  justifiés)                    production)    formation)
                                              ▲                     │
                                              └── retours du Run ◄──┘ (problèmes récurrents → évolutions)
```

## Notions clés
- **MCO (maintien en condition opérationnelle) :** ensemble des activités qui gardent le SI disponible et performant.
- **MCS (maintien en condition de sécurité) :** même logique pour la sécurité (correctifs, revues de droits, durcissement).
- **Recette :** phase de vérification avant la mise en production ; elle s'appuie sur des critères définis à l'avance.
- **Passation (transition vers le Run) :** documentation, procédures d'exploitation (runbooks), supervision et sauvegarde en place, transfert de connaissances.
- **Incident et problème (vocabulaire ITIL) :**
  - un *incident* est une interruption ou une dégradation de service : on rétablit vite, éventuellement par un contournement ;
  - un *problème* est la cause, souvent inconnue, d'un ou plusieurs incidents : on l'analyse et on la corrige durablement.
- **Niveaux de support :**

| Niveau | Qui | Ce qu'il fait | Exemple |
|---|---|---|---|
| N0 | L'utilisateur | Self-service : base de connaissances, portail, réinitialisation de son mot de passe | Retrouver seul la procédure de connexion VPN |
| N1 | Service desk | Réception et qualification, procédures connues, escalade | Compte verrouillé, imprimante, accès à un partage |
| N2 | Techniciens, administrateurs | Diagnostic approfondi, intervention sur postes et serveurs | GPO qui ne s'applique pas, session de bureau à distance bloquée |
| N3 | Ingénieurs, experts | Problèmes complexes, cause racine, changements d'architecture | Réplication d'annuaire en échec, panne d'un serveur de base de données |
| N4 | Éditeur, constructeur | Bug produit, correctif, matériel sous garantie | Ticket ouvert chez l'éditeur ou le fabricant |

- **Escalade :** fonctionnelle (vers un niveau plus expert) ou hiérarchique (vers un responsable, quand l'impact ou le délai l'exige).

## Commandes et chemins utiles
Sans objet : notion d'organisation. Les livrables associés sont des documents :
- ADR (Architecture Decision Record) pour justifier les choix du Build ;
- runbooks pour l'exploitation ;
- script de vérification pour la recette.

## Ports, protocoles et flux
Sans objet.

## Bonnes pratiques et configuration de référence
- Définir les critères de recette **avant** le déploiement.
- Ne pas mettre en production sans supervision, sauvegarde testée et runbook.
- Relevé de l'état avant et après chaque changement, pour pouvoir revenir en arrière.
- Associer l'équipe Run dès la conception : elle connaît les incidents réels.
- Transformer les incidents récurrents en problèmes, puis en évolutions (retour du Run vers le Build).

## Pièges et points d'attention
- Un projet « livré » sans documentation ni supervision devient une source d'incidents pour le Run.
- Confondre incident et problème : rétablir le service ne supprime pas la cause.
- « Orienté Build » ne signifie pas « sans Run » : l'équipe Build traite souvent les incidents majeurs (N3) sur son périmètre.
- Escalader trop tôt surcharge les experts ; escalader trop tard rallonge l'interruption.

## Méthode de dépannage
- **Symptôme :** le même incident revient régulièrement.
  - Vérifier l'historique des tickets et leur regroupement.
  - Ouvrir un problème, chercher la cause racine.
  - Corriger durablement, éventuellement par un projet Build.
  - Causes fréquentes : contournement jamais suivi d'une correction, configuration non documentée, capacité insuffisante.

## Comparaison avec les alternatives
- **Organisation Build / Run séparée :** spécialisation, mais risque de « mur » entre les équipes.
- **DevOps / SRE (Site Reliability Engineering) :** la même équipe construit et exploite (« you build it, you run it »), avec une forte automatisation ; réduit le mur, demande des profils polyvalents.
- **Petites équipes :** les mêmes personnes font Build et Run, avec un partage du temps.

## Questions d'entretien
- **« Que représente le Build pour vous ? »**
  - Faire évoluer le SI par projets : cadrage, conception, déploiement, recette, passation.
  - Insister sur la passation : documentation, supervision, procédures.
- **« Plutôt Build ou Run ? »**
  - Une préférence argumentée (par exemple le Build, pour concevoir et déployer).
  - Montrer qu'on construit en pensant au Run.
  - Reconnaître la valeur du Run (connaissance du terrain, des incidents réels).
- **« À quel niveau de support êtes-vous intervenu ? »**
  - Situer son rôle (N2, N3) avec un exemple concret d'incident résolu.
  - Expliquer quand et vers qui on escaladait.
- **« Quelle différence entre un incident et un problème ? »**
  - Incident : rétablir le service vite.
  - Problème : trouver et supprimer la cause.
  - Donner un exemple.

## Références
- AXELOS, *ITIL 4 Foundation* : pratiques de gestion des incidents, des problèmes et des changements.
- Google, *Site Reliability Engineering* (sre.google) : approche « you build it, you run it ».
