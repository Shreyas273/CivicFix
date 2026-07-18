# CivicFix

A smart civic complaint management system that lets citizens report street-level issues, admins assign work by department, and technicians resolve and document fixes — with maps, ratings, comments, and gamified scoreboards.

**Repo:** [github.com/Shreyas273/CivicFix](https://github.com/Shreyas273/CivicFix)

---

## Features

### Citizens
- Register / login and manage a profile
- File complaints with problem type, description, photo, and map location
- Track complaint status (`Pending` → `In Progress` → `Fixed`)
- Comment on complaints and rate resolved work
- View nearby issues on a map
- Earn badges and appear on the public scoreboard

### Admins
- Separate admin login and dashboard
- Filter, search, sort, and export complaints (CSV)
- Assign complaints to departments and technicians
- Role management (promote users, assign departments)
- Create technician accounts
- Admin map view of all complaints
- User and technician scoreboards

### Technicians
- Dedicated technician login and dashboard
- Browse available work and assigned jobs
- Upload work-in-progress and fixed photos
- Mark complaints as fixed
- Technician scoreboard

### Shared
- Cookie-based role authentication
- Department routing by problem type (Public Works, Utilities, Traffic Management)
- Comments with optional attachments
- Leaflet-based interactive maps

---

## Tech Stack

| Layer | Technology |
|--------|------------|
| Framework | ASP.NET Core MVC 8 |
| ORM | Entity Framework Core 8 |
| Database | SQL Server / LocalDB |
| Auth | Cookie authentication + role policies |
| UI | Bootstrap 5, jQuery |
| Maps | Leaflet |

---

## Roles

| Role | Access |
|------|--------|
| **User** | File and track complaints, nearby map, badges, ratings |
| **Technician** | Work queue, photo uploads, mark fixed |
| **Department Manager** | Department complaint queue and assignment |
| **Admin** | Full dashboard, roles, map, exports, technician creation |

---

## Project Structure

```
CivicFix/
├── CivicComplaintSystem.sln
├── README.md
└── CivicComplaintSystem/
    ├── Controllers/       # Account, Admin, Complaint, Technician, Map, etc.
    ├── Models/            # Entities and enums
    ├── Data/              # ApplicationDbContext
    ├── Migrations/        # EF Core migrations
    ├── Services/          # Password hashing
    ├── Views/             # Razor UI by role
    ├── Scripts/           # Optional SQL helpers
    └── wwwroot/           # CSS and uploaded files
```

---

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server LocalDB (included with Visual Studio) **or** SQL Server Express
- Optional: Visual Studio 2022 / VS Code with C# extension

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Shreyas273/CivicFix.git
cd CivicFix
```

### 2. Configure the database (optional)

Default connection uses LocalDB and is already set in `CivicComplaintSystem/appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=CivicFixDb;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true"
}
```

Update this string if you use a different SQL Server instance.

### 3. Run the app

```bash
cd CivicComplaintSystem
dotnet restore
dotnet run
```

The app listens on:

- **HTTPS:** https://localhost:7225  
- **HTTP:** http://localhost:5225  

On startup, EF migrations are applied automatically. If no admin exists, one is seeded from `appsettings.json`.

---

## Default Admin Credentials

Configured in `CivicComplaintSystem/appsettings.json`:

| Field | Value |
|-------|--------|
| Email | `admin@local` |
| Password | `Admin@1` |

> Change these before any real deployment. Prefer user secrets or environment variables for production.

**Login URLs**

| Portal | Path |
|--------|------|
| Citizen | `/Account/Login` |
| Admin | `/Account/AdminLogin` |
| Technician | `/Account/TechnicianLogin` |

---

## Complaint Workflow

```text
Citizen files complaint (+ photo & location)
        ↓
Admin / Department assigns technician
        ↓
Technician uploads WIP & fixed photos
        ↓
Status set to Fixed
        ↓
Citizen rates the resolution
```

**Problem types** (routed to departments):

- Pothole, Streetlight, Bridges → Public Works  
- Water Disposal, Sewer Lids → Utilities  
- Traffic Signal → Traffic Management  

---

## Useful Commands

```bash
# Run the web app
dotnet run --project CivicComplaintSystem

# Apply migrations manually (if needed)
dotnet ef database update --project CivicComplaintSystem

# Create a new migration
dotnet ef migrations add <Name> --project CivicComplaintSystem
```

---

## License

This project is provided for educational and portfolio use.
