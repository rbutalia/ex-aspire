-----------------
Aspire project:
-----------------
dotnet new aspire-starter --output rbutalia-aspire-starter
dotnet dev-certs https --trust

deploy Grafana:
----------------
docker run -p 3000:3000 -p 4317:4317 -p 4318:4318 --rm -ti grafana/otel-lgtm

add package for rabit MQ in the AppHost Project:
-----------------------------------------------
dotnet add package Aspire.Hosting.RabbitMQ
change AppHost.cs to add in code reference to the RabbitMQ server

add reference to RabbitMQ client in ApiService project:
-------------------------------------------------------
dotnet add package Aspire.RabbitMQ.Client.v7

create new worker process for consuming the rabbit-mq queue items:
-------------------------------------------------------------------
dotnet new worker --output ex-aspire.WorkerService
dotnet sln add ex-aspire.WorkerService\ex-aspire.WorkerService.csproj
dotnet sln list

add project reference to ex-aspire.ServiceDefaults
add a project reference of the WorkerService project in the AppHost project

add reference to RabbitMQ client in WorkerService project:
-------------------------------------------------------
dotnet add package Aspire.RabbitMQ.Client.v7


for deploying to azure using azure development cli
----------------------------------------------------
winget install microsoft.azd

run azd at the root of your application:
----------------------------------------
azd init

azd infra gen
