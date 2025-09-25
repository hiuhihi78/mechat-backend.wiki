# 🚀MeChat Backend – Deployment Guide

## ⚙️ 1. Run Development Environment with Docker
```````
docker-compose -f docker-compose.develop.yml up -d
```````

## 🗄️ 2. Database Migration
Run migrations with Production environment:

`````````
set ASPNETCORE_ENVIRONMENT=Production
dotnet ef database update --startup-project MeChat.API --project MeChat.Persistence
`````````

📌 Notes:

--startup-project → specifies the API project to load configuration.

--project → specifies the project containing DbContext and migrations.

## 🔨 3. Publish API
Build and publish MeChat.API into the publish-api folder:

```````
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.API/MeChat.API.csproj -c Release -o ./publish-api
```````

## 🔔 4. Publish Consumer (Message Broker)
Build and publish the Consumer Service into the publish-consumer folder:

`````````
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.Infrastructure.MessageBroker.Consumer/MeChat.Infrastructure.MessageBroker.Consumer.csproj -c Release -o ./publish-consumer
`````````

## ✅ Quick Summary

`````````````
# 1. Docker dev
docker-compose -f docker-compose.develop.yml up -d
# 2. Migration
set ASPNETCORE_ENVIRONMENT=Production
dotnet ef database update --startup-project MeChat.API --project MeChat.Persistence
# 3. Publish API
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.API/MeChat.API.csproj -c Release -o ./publish-api
# 4. Publish Consumer
set ASPNETCORE_ENVIRONMENT=Production
dotnet publish src/MeChat.Infrastructure.MessageBroker.Consumer/MeChat.Infrastructure.MessageBroker.Consumer.csproj -c Release -o ./publish-consumer
`````````````

## Setting VM
### NSSM

#### 1. Install
`````
# Temporary paths for download and extraction
$zipPath = "$env:TEMP\nssm.zip"
$extractPath = "$env:TEMP\nssm"

# Download NSSM package
Invoke-WebRequest -Uri "https://nssm.cc/release/nssm-2.24.zip" -OutFile $zipPath

# Extract the downloaded archive
Expand-Archive $zipPath -DestinationPath $extractPath -Force

# Copy 64-bit nssm.exe to System32 so it is available globally
Copy-Item "$extractPath\nssm-2.24\win64\nssm.exe" -Destination "C:\Windows\System32" -Force

# Clean up temporary files
Remove-Item $zipPath -Force
Remove-Item $extractPath -Recurse -Force

# Verify installation
nssm version
`````

#### 2. Create service
`````
nssm install MeChatConsumer "C:\inetpub\wwwroot\MeChat\api.consumer.mechat.com\MeChat.Infrastructure.MessageBroker.Consumer.exe"

`````

#### 3. Config service
`````
nssm set MeChatConsumer AppDirectory "C:\inetpub\wwwroot\MeChat\api.consumer.mechat.com"
nssm set MeChatConsumer Start SERVICE_AUTO_START
nssm set MeChatConsumer AppStdout "C:\inetpub\wwwroot\MeChat\api.consumer.mechat.com\consumer.log"
nssm set MeChatConsumer AppStderr "C:\inetpub\wwwroot\MeChat\api.consumer.mechat.com\consumer-error.log"

`````

#### 4. Start service
``````
nssm start MeChatConsumer
``````

#### 5. Stop service

CMD
``````
net stop MeChatConsumer
``````

Powershell
``````
Stop-Service -Name "MeChatConsumer"
``````

NSSM
`````
nssm stop MeChatConsumer
`````

#### 6. Remove service
``````
nssm remove MeChatConsumer confirm
``````