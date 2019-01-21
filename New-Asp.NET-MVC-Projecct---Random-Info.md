
### Add Sqllite to your project

```
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

### Register DataContext with SqlLite in Startup

```
services.AddDbContext<BloggingContext>(options => options.UseSqlite(connection));
```

### Add migrations to database

```
dotnet ef migrations add InitialCreate
dotnet ef database update
```
The migrations command scaffolds a migration to create the initial set of tables for the model. The database update command creates the database and applies the new migration to it.

### Install code generator if it doesn't work

```
dotnet tool install -g dotnet-aspnet-codegenerator
dotnet add package Microsoft.VisualStudio.Web.CodeGeneration.Design
```

Reverse Engineering Database table to Create Models

```
Scaffold-DbContext "Server=(localdb)\mssqllocaldb;Database=Blogging;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```
This will create models for all the databases and save them to Models folder.

