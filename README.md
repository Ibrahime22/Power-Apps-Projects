# Applications Power Apps pour l'association

**Français** · [English](README.en.md)

![Power Apps](https://img.shields.io/badge/Power%20Apps-Microsoft-blue?logo=microsoft-powerapps&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-Microsoft-0066FF?logo=powerautomate&logoColor=white)

Deux applications Microsoft Power Apps développées pour une association : la gestion de ses membres et de ses réunions, et le suivi des demandes informatiques.

> Moussidale Thierno Samba a été la première version du logiciel de l'association. Sa version complète, en C# et JavaScript, est dans le dépôt [reunion-mensuelle](https://github.com/Ibrahime22/reunion-mensuelle).

---

## 1. Moussidale Thierno Samba : gestion de l'association

- Membres : nom, prénom, téléphone, courriel, quartier, sexe
- Cotisations : payé ou non payé
- Présences et absences
- Réunions mensuelles
- Rôles : administrateur, trésorier, secrétaire, membre

![Accueil](captures/moussidale/accueil.png)

| Membres | Réunions |
|---|---|
| ![Membres](captures/moussidale/membres.png) | ![Réunions](captures/moussidale/reunions.png) |
| **Cotisations** | **Présences** |
| ![Cotisations](captures/moussidale/cotisations.png) | ![Présences](captures/moussidale/presences.png) |
| **Rôles** | **Ajout** |
| ![Rôles](captures/moussidale/roles.png) | ![Ajout](captures/moussidale/ajout.png) |

Package : [`packages/moussidale-thierno-samba.zip`](packages/moussidale-thierno-samba.zip)

---

## 2. Gestion de tickets

Application pour créer, suivre et clôturer les demandes informatiques.

| Accueil | Demande informatique |
|---|---|
| ![Accueil](captures/tickets/accueil.png) | ![Demande](captures/tickets/demande-it.png) |
| **Utilisateurs** | **Ajout d'un ticket** |
| ![Utilisateurs](captures/tickets/utilisateurs.png) | ![Ajout](captures/tickets/ajout-ticket.png) |

Package : [`packages/gestion-tickets.zip`](packages/gestion-tickets.zip)

---

## Fonctionnalités principales

- Centralisation des données de l'association
- Suivi des cotisations et des présences
- Notifications et rappels automatiques (Power Automate)
- Rôles avec accès contrôlé
- Organisation et suivi des réunions mensuelles

## Installer une application

1. Télécharger le fichier `.zip` de l'application dans le dossier `packages`.
2. Ouvrir [Power Apps](https://make.powerapps.com/).
3. Choisir **Applications** → **Importer une application** (package `.zip`) et sélectionner le fichier.
4. Associer les connexions demandées, puis **Importer**.

## Technologies

Microsoft Power Apps, Power Automate.

## Licence

[MIT](LICENSE)

## Auteur

**Ibrahima Diallo** · [GitHub](https://github.com/Ibrahime22) · [LinkedIn](https://www.linkedin.com/in/ibrahima-diallo-31b52b160)
