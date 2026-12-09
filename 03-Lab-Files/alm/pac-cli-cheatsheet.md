# Power Platform CLI (pac) cheat sheet for the ABSLI ALM lab

```powershell
# Sign in to DEV and UAT (interactive)
pac auth create --name absli-dev --environment https://<dev-org>.crm8.dynamics.com
pac auth create --name absli-uat --environment https://<uat-org>.crm8.dynamics.com
pac auth list
pac auth select --name absli-dev

# List solutions and export
pac solution list
pac solution export --name ABSLICustomerCareXX --path .\out\ABSLICustomerCareXX.zip
pac solution export --name ABSLICustomerCareXX --path .\out\ABSLICustomerCareXX_managed.zip --managed

# Unpack to source control, then pack again
pac solution unpack --zipfile .\out\ABSLICustomerCareXX.zip --folder .\src\ABSLICustomerCareXX --packagetype Unmanaged
pac solution pack   --zipfile .\out\rebuilt_managed.zip --folder .\src\ABSLICustomerCareXX --packagetype Managed

# Generate a deployment settings file (connection references + environment variables)
pac solution create-settings --solution-zip .\out\ABSLICustomerCareXX_managed.zip --settings-file .\deploymentSettings.UAT.json

# Bump the version
pac solution version --strategy solution --patchversion 1

# Import to UAT with settings
pac auth select --name absli-uat
pac solution import --path .\out\ABSLICustomerCareXX_managed.zip --settings-file .\deploymentSettings.UAT.json --publish-changes
```
Check `pac help` for the options in your installed version; flags can change between releases.
