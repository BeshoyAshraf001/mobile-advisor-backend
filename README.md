# Mobile Advisor Backend

ASP.NET Core Web API for Mobile Advisor, targeting .NET 10. This repository contains the backend only: the API, business layer, SQL Server data layer, EF Core migrations, and MonsterASP deployment workflow.

## Build and run locally

Requires the .NET 10 SDK and SQL Server LocalDB (or another SQL Server instance).

```powershell
dotnet user-secrets set "ConnectionStrings:cs" "<your local SQL Server connection string>" --project .\WebApplicationIdentity\WebApplicationIdentity.csproj
dotnet user-secrets set "JwtSettings:SecretKey" "<a random development key of at least 32 bytes>" --project .\WebApplicationIdentity\WebApplicationIdentity.csproj
dotnet run --project .\WebApplicationIdentity\WebApplicationIdentity.csproj --launch-profile http
```

The API applies pending EF Core migrations and seeds demo data at startup. The included `migr` migration is a baseline for a new, empty database. Reconcile the migration history before using this branch with a database that already has tables.

## Production configuration

Configure these as environment variables in the hosting panel; do not commit credentials to settings files:

```text
ASPNETCORE_ENVIRONMENT=Production
ConnectionStrings__cs=<hosting provider's local SQL Server connection string>
JwtSettings__SecretKey=<a new random key of at least 32 bytes>
Cors__AllowedOrigins__0=https://<frontend-domain>
Google__ClientId=<frontend Google Client ID>
```

For Paymob, also configure `PaymobSettings__ApiKey`, `PaymobSettings__HmacSecret`, `PaymobSettings__IntegrationId`, `PaymobSettings__IframeId`, `PaymobSettings__NotificationUrl`, and `PaymobSettings__RedirectionUrl`.

## Deploy to MonsterASP with GitHub Actions

The workflow publishes the API for `win-x86` and deploys it using WebDeploy when changes reach `main`. Add these repository secrets from the MonsterASP WebDeploy settings:

```text
WEBSITE_NAME
SERVER_COMPUTER_NAME
SERVER_USERNAME
SERVER_PASSWORD
```

The application needs a .NET 10 website, a SQL Server database, and the production environment variables above.

Demo account seeding uses fixed credentials in DAL/Data/DbInitializer.cs; replace or disable those accounts before exposing a production site.
