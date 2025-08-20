# Net Hospital Management System

This folder structure represents a layered architecture approach for the hospital management system API.

## Installing

1. Clone the repository

```shell
git clone https://github.com/BerkayMehmetSert/net.HospitalManagementSystem.git
```

2. Install dependencies

```shell
dotnet restore
```

3. Create database

```shell
dotnet ef database update
```

4. Run the project

```shell
dotnet run
```

## Prerequisites ⚙️

* .NET 6.0
* Entity Framework Core 6.0
* Microsoft SQL Server
* Swagger
* AutoMapper
* RabbitMQ
* AspNetCoreRateLimit
* Docker
* Docker Compose

### Docker Compose

1. Build the project

```shell
docker-compose build
```

2. Run the project

```shell
docker-compose up
```



