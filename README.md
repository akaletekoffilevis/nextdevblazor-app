# NextDev Blazor App — Dan Kassawoua

Application Blazor WebAssembly .NET 9 — Site vitrine pour le groupe **Dan Kassawoua** (MSA Niger — NextDev).

## Pages

| Route | Description |
|---|---|
| `/` | Accueil — présentation du programme NextDev |
| `/Team` | Liste des membres de l'équipe |
| `/Team/Detail/{ID}` | Fiche détaillée d'un membre |

## Données

Les données des membres sont chargées depuis un fichier JSON statique (`wwwroot/Data/TeamMembersData.json`).

## Prérequis

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

## Utilisation

```bash
dotnet run
```

## Structure

```
├── Program.cs
├── App.razor
├── Models/TeamMember.cs
├── Pages/
│   ├── Home.razor
│   ├── Team.razor
│   └── Detail.razor
├── Layout/
│   ├── MainLayout.razor
│   └── NavMenu.razor
└── wwwroot/
    ├── index.html
    ├── css/app.css
    ├── Data/TeamMembersData.json
    └── images/
```

## Licence

DistribuÃ© sous licence **MIT**. Voir le fichier [LICENSE](LICENSE).
