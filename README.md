# Indoor Farming Dotnet Suite

Full-stack indoor farming application:

- `backend/`: ASP.NET Core Web API (`IndoorFarmingBackend.sln`)
- `frontend/`: React + Vite frontend

## Tech Stack

- Backend: C#, ASP.NET Core, Entity Framework Core, MySQL
- Frontend: React, Vite, Tailwind CSS

## Run Locally

### Backend

```powershell
cd backend
dotnet restore
dotnet run --project .\IndoorFarmingBackend\IndoorFarmingBackend.csproj
```

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

## Security Notes

- Do not commit real credentials to git.
- Keep real values in environment variables or local-only config files.
- Use `backend/IndoorFarmingBackend/appsettings.json.example` as the template for local setup.
