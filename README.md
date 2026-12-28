# TaskManagerAPI

A small REST API for tasks, built with ASP.NET Core 8 and Entity Framework Core. I wrote it during my backend internship to learn controllers, DTOs and EF Core.

| Method | Route | |
|---|---|---|
| GET | `/api/task` | list tasks, newest first |
| GET | `/api/task/{id}` | one task |
| POST | `/api/task` | create |
| PUT | `/api/task/{id}` | update |
| PATCH | `/api/task/{id}/complete` | mark as completed |
| DELETE | `/api/task/{id}` | delete |

```
cd TaskManagerAPI
dotnet run
```

Swagger UI is available at `/swagger`. Data is kept in an in-memory database, so it resets on every run.
