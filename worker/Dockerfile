# Stage 1: build the application
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build

WORKDIR /src

COPY Worker.csproj .
RUN dotnet restore Worker.csproj

COPY . .
RUN dotnet publish Worker.csproj -c Release -o /app/publish --no-restore


# Stage 2: production runtime
FROM mcr.microsoft.com/dotnet/runtime:10.0 AS final

WORKDIR /app

# Copy published application with non-root ownership
COPY --from=build --chown=$APP_UID:$APP_UID /app/publish .

# Run as the built-in non-root application user
USER $APP_UID

# Exec-form entrypoint
ENTRYPOINT ["dotnet", "Worker.dll"]
