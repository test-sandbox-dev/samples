# Use the official .NET SDK image for building the application
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /app

# Copy the project files
COPY pem-files.csproj ./
RUN dotnet restore

# Copy the rest of the application files
COPY . ./
RUN dotnet publish -c Release -o /out

# Use the official .NET runtime image for running the application
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app

# Copy the HTTPS certificate and key into the container
COPY cert.pem /app/cert.pem
COPY keyenc.pem /app/keyenc.pem

# Copy the published app from the build stage
COPY --from=build /out ./

# Expose the HTTPS port
EXPOSE 8080

# Set the entry point for the container
ENTRYPOINT ["dotnet", "pem-files.dll"]
#ENTRYPOINT ["tail", "-f", "/dev/null"]
