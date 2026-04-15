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
