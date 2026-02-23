# KeyVaultTest

A simple ASP.NET Core web application for testing Azure App Service integration with Azure Key Vault.

## Setup

1. Create an Azure Key Vault in your Azure subscription.
2. Add a secret named `TestSecret` with your desired value.
3. Update `appsettings.json` with your Key Vault URI:
   ```json
   "KeyVaultUri": "https://yourkeyvaultname.vault.azure.net/"
   ```
4. For local testing, ensure you have Azure CLI installed and logged in (`az login`), or use Visual Studio with Azure account.
5. For Azure App Service deployment, enable managed identity on the App Service and grant it access to the Key Vault.

## Running Locally

```bash
dotnet run
```

Navigate to https://localhost:5001 to see the secret value.

## Deployment to Azure App Service

1. Publish the app to Azure App Service.
2. Configure the App Service to use Key Vault references or managed identity.
3. Update the KeyVaultUri in App Service configuration if needed.

Note: Replace the placeholder KeyVaultUri with your actual Key Vault URL.