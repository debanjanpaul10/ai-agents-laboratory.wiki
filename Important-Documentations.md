# Deployment for Database:
- While creating a new database, make sure to run this query on the Azure Portal using the Azure Cloud Shell

```pwsh
az ad sp create-for-rbac --name AiAgentsLabDBDeploy --role contributor --scopes /subscriptions/84cffac0-cf36-40be-a860-aefe843f6a77/resourceGroups/rg-ai-agents-lab --sdk-auth
```

- Once this step is done, a JSON is retrieved containing the tenantid, subscriptionid, clientid, etc. Copy the required values and add them to the Github Actions Secure Secrets

<img width="734" height="351" alt="image" src="https://github.com/user-attachments/assets/d4e2bc69-2f5a-4f54-b67e-eff01f697f95" />
