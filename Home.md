# 🚀MeChat Backend – Deployment Guide

## ⚙️ 1. Run Development Environment with Docker
`
docker-compose -f docker-compose.develop.yml up -d
`

## 🗄️ 2. Database Migration
Run migrations with Production environment:

`
set ASPNETCORE_ENVIRONMENT=Production
dotnet ef database update --startup-project MeChat.API --project MeChat.Persistence
`

📌 Notes:

--startup-project → specifies the API project to load configuration.

--project → specifies the project containing DbContext and migrations.

## 🔨 3. Publish API
Build and publish MeChat.API into the publish-api folder:

`set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.API/MeChat.API.csproj -c Release -o ./publish-api
`

## 🔔 4. Publish Consumer (Message Broker)
Build and publish the Consumer Service into the publish-consumer folder:

`set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.Infrastructure.MessageBroker.Consumer/MeChat.Infrastructure.MessageBroker.Consumer.csproj -c Release -o ./publish-consumer
`

## ✅ Quick Summary

1. Docker dev
docker-compose -f docker-compose.develop.yml up -d
2. Migration
set ASPNETCORE_ENVIRONMENT=Production
dotnet ef database update --startup-project MeChat.API --project MeChat.Persistence
3. Publish API
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.API/MeChat.API.csproj -c Release -o ./publish-api
4. Publish Consumer
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.Infrastructure.MessageBroker.Consumer/MeChat.Infrastructure.MessageBroker.Consumer.csproj -c Release -o ./publish-consumer

