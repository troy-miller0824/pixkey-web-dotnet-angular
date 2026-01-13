# PixKeyWeb

This is a full-stack app for managing **Pix keys** (Payment system). Backend is C# / .NET 6 with Entity Framework; frontend is Angular. The idea is simple: keep your keys organized and easy to look up.

## What it does

- Add, edit, and delete Pix keys
- Search through your keys
- Group keys by type: CPF, CNPJ, phone, email, or random key
- Responsive UI so it works fine on different screen sizes

## Tech stack

**Backend**

- C#, .NET 6
- Web API
- Entity Framework Core
- SQL Server
- Clean architecture-ish layout (layers, SOLID-friendly habits)

**Frontend**

- Angular
- ng-bootstrap

## Running it locally

### Backend

1. Clone the repo:

   ```bash
   git clone git@github.com:troy-miller0824/pixkey-web-dotnet-angular.git
   cd PixKeyWeb
   ```

2. Go to the backend solution folder:

   ```bash
   cd backend/PixWeb
   ```

3. Restore packages:

   ```bash
   dotnet restore
   ```

4. Run the API (from the same folder):

   ```bash
   dotnet run --project src/PixWeb.Presentation/PixWeb.API.csproj
   ```

   You’ll need SQL Server (or compatible connection string) configured the way the project expects — check `appsettings` in the API project if something fails on startup.

### Frontend

1. Open a new terminal and jump to the Angular app:

   ```bash
   cd frontend/PixWeb
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the dev server:

   ```bash
   ng serve
   ```

4. Hit **http://localhost:4200** in your browser.

## Contributing

Pull requests are welcome. Rough flow:

1. Fork the repo  
2. Branch off for your change: `git checkout -b my-feature`  
3. Commit with a clear message  
4. Push and open a PR  
