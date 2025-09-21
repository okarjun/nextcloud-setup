# 🔗 OneDrive Integration (Official)

## 1. Enable App
Inside container:
```bash
php occ app:install integration_onedrive
php occ app:enable integration_onedrive
```

## 2. Register in Azure
- Go to https://portal.azure.com
- Azure Active Directory → App registrations → New registration
- Name: `Nextcloud OneDrive`
- Redirect URI: `http://localhost:8080/apps/integration_onedrive/oauth/callback`

## 3. Configure in Nextcloud
Settings → Admin → Connected Accounts → OneDrive  
Fill in Client ID + Client Secret + Tenant.

✅ A OneDrive folder appears in Files.
