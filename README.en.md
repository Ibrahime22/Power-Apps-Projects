# Power Apps applications for an association

[Français](README.md) · **English**

![Power Apps](https://img.shields.io/badge/Power%20Apps-Microsoft-blue?logo=microsoft-powerapps&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Automate-Microsoft-0066FF?logo=powerautomate&logoColor=white)

Two Microsoft Power Apps applications built for an association: managing its members and meetings, and tracking IT requests.

> Moussidale Thierno Samba was the association's first software. Its full version, in C# and JavaScript, is in the [reunion-mensuelle](https://github.com/Ibrahime22/reunion-mensuelle) repository.

## 1. Moussidale Thierno Samba: association management

- Members: last name, first name, phone, email, neighbourhood, sex
- Dues: paid or unpaid
- Attendance and absences
- Monthly meetings
- Roles: administrator, treasurer, secretary, member

![Home](captures/moussidale/accueil.png)

| Members | Meetings |
|---|---|
| ![Members](captures/moussidale/membres.png) | ![Meetings](captures/moussidale/reunions.png) |
| **Dues** | **Attendance** |
| ![Dues](captures/moussidale/cotisations.png) | ![Attendance](captures/moussidale/presences.png) |
| **Roles** | **Add** |
| ![Roles](captures/moussidale/roles.png) | ![Add](captures/moussidale/ajout.png) |

Package: [`packages/moussidale-thierno-samba.zip`](packages/moussidale-thierno-samba.zip)

## 2. Ticket management

App to create, follow and close IT requests.

| Home | IT request |
|---|---|
| ![Home](captures/tickets/accueil.png) | ![Request](captures/tickets/demande-it.png) |
| **Users** | **New ticket** |
| ![Users](captures/tickets/utilisateurs.png) | ![New ticket](captures/tickets/ajout-ticket.png) |

Package: [`packages/gestion-tickets.zip`](packages/gestion-tickets.zip)

## Main features

- All the association's data in one place
- Dues and attendance tracking
- Automatic notifications and reminders (Power Automate)
- Roles with controlled access
- Monthly meeting planning and follow-up

## Installing an app

1. Download the app's `.zip` file from the `packages` folder.
2. Open [Power Apps](https://make.powerapps.com/).
3. Go to **Apps** → **Import canvas app** (`.zip` package) and select the file.
4. Map the requested connections, then **Import**.

## Technologies

Microsoft Power Apps, Power Automate.

## License

[MIT](LICENSE)

## Author

**Ibrahima Diallo** · [GitHub](https://github.com/Ibrahime22) · [LinkedIn](https://www.linkedin.com/in/ibrahima-diallo-31b52b160)
