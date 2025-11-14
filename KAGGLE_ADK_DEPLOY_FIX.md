# Fixing ADK Deploy Permission Error in Kaggle

## Error Description

When deploying an agent using ADK (Agent Development Kit) in Kaggle, you may encounter:

```
Deploy failed: 403 PERMISSION_DENIED. {'error': {'code': 403, 'message': 'Request had insufficient authentication scopes.', 'status': 'PERMISSION_DENIED', 'details': [{'@type': 'type.googleapis.com/google.rpc.ErrorInfo', 'reason': 'ACCESS_TOKEN_SCOPE_INSUFFICIENT', 'metadata': {'method': 'google.cloud.aiplatform.v1beta1.ReasoningEngineService.CreateReasoningEngine', 'service': 'aiplatform.googleapis.com'}}]}}
```

## Root Cause

The error occurs because the authentication token used in Kaggle doesn't have sufficient scopes to create a ReasoningEngine (Agent Engine) in Google Cloud's Vertex AI platform.

## Solutions

### Solution 1: Use Service Account with Proper IAM Roles

1. **Create a Service Account** in your Google Cloud Project:
   ```bash
   # In Google Cloud Console or Cloud Shell
   gcloud iam service-accounts create kaggle-adk-deployer \
       --display-name="Kaggle ADK Deployer"
   ```

2. **Grant Required IAM Roles**:
   ```bash
   export PROJECT_ID="your-project-id"
   export SA_EMAIL="kaggle-adk-deployer@${PROJECT_ID}.iam.gserviceaccount.com"

   # Grant Vertex AI User role
   gcloud projects add-iam-policy-binding $PROJECT_ID \
       --member="serviceAccount:${SA_EMAIL}" \
       --role="roles/aiplatform.user"

   # Grant Storage Admin (for staging files)
   gcloud projects add-iam-policy-binding $PROJECT_ID \
       --member="serviceAccount:${SA_EMAIL}" \
       --role="roles/storage.admin"

   # Grant Service Account User (required for deployment)
   gcloud projects add-iam-policy-binding $PROJECT_ID \
       --member="serviceAccount:${SA_EMAIL}" \
       --role="roles/iam.serviceAccountUser"
   ```

3. **Create and Download Service Account Key**:
   ```bash
   gcloud iam service-accounts keys create kaggle-key.json \
       --iam-account=${SA_EMAIL}
   ```

4. **Upload Key to Kaggle**:
   - In your Kaggle notebook, go to "Add-ons" → "Secrets"
   - Create a new secret named `GOOGLE_APPLICATION_CREDENTIALS`
   - Upload the `kaggle-key.json` file content

5. **Authenticate in Kaggle Notebook**:
   ```python
   import os
   from kaggle_secrets import UserSecretsClient
   import json

   # Get the credentials from Kaggle secrets
   user_secrets = UserSecretsClient()
   credentials_json = user_secrets.get_secret("GOOGLE_APPLICATION_CREDENTIALS")

   # Write to a temporary file
   with open('/kaggle/working/credentials.json', 'w') as f:
       f.write(credentials_json)

   # Set environment variable
   os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = '/kaggle/working/credentials.json'
   ```

### Solution 2: Enable Required APIs

Ensure the following APIs are enabled in your Google Cloud Project:

```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage-api.googleapis.com
gcloud services enable compute.googleapis.com
```

Or via the Cloud Console:
- Vertex AI API
- Cloud Storage API
- Compute Engine API

### Solution 3: Re-authenticate with Correct Scopes

If using `gcloud auth application-default login`, make sure to include all required scopes:

```bash
gcloud auth application-default login \
    --scopes=https://www.googleapis.com/auth/cloud-platform,\
https://www.googleapis.com/auth/aiplatform
```

## Verification Steps

After applying the fixes:

1. **Verify Authentication**:
   ```python
   from google.cloud import aiplatform

   # This should not raise an error
   aiplatform.init(project='your-project-id', location='us-central1')
   print("Authentication successful!")
   ```

2. **Check Service Account Permissions**:
   ```bash
   gcloud projects get-iam-policy $PROJECT_ID \
       --flatten="bindings[].members" \
       --filter="bindings.members:serviceAccount:${SA_EMAIL}"
   ```

3. **Retry Deployment**:
   ```bash
   !adk deploy agent_engine \
       --project=$PROJECT_ID \
       --region=$deployed_region \
       sample_agent \
       --agent_engine_config_file=sample_agent/.agent_engine_config.json
   ```

## Recommended Approach for Kaggle

The **most reliable method** for Kaggle is **Solution 1** (Service Account with proper IAM roles):

```python
# Complete Kaggle notebook setup
import os
from kaggle_secrets import UserSecretsClient

# 1. Get credentials from Kaggle secrets
user_secrets = UserSecretsClient()
credentials_json = user_secrets.get_secret("GOOGLE_APPLICATION_CREDENTIALS")

# 2. Save to file
with open('/kaggle/working/gcp-credentials.json', 'w') as f:
    f.write(credentials_json)

# 3. Set environment variable
os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = '/kaggle/working/gcp-credentials.json'

# 4. Set project variables
PROJECT_ID = "your-project-id"
deployed_region = "us-central1"

# 5. Now deploy
!adk deploy agent_engine \
    --project=$PROJECT_ID \
    --region=$deployed_region \
    sample_agent \
    --agent_engine_config_file=sample_agent/.agent_engine_config.json
```

## Required IAM Roles Summary

Your service account needs these minimum roles:

| Role | Purpose |
|------|---------|
| `roles/aiplatform.user` | Create and manage Vertex AI resources |
| `roles/storage.admin` | Upload staging files to Cloud Storage |
| `roles/iam.serviceAccountUser` | Act as the service account during deployment |

## Troubleshooting

### Still Getting 403 Error?

1. **Wait for IAM propagation**: IAM changes can take up to 5 minutes
2. **Check API enablement**: Verify APIs are enabled in Cloud Console
3. **Verify project ID**: Ensure `$PROJECT_ID` matches your GCP project
4. **Check quotas**: Verify your project has available quota for Vertex AI

### Alternative: Use Cloud Shell Instead

If issues persist in Kaggle, consider deploying from Google Cloud Shell:

```bash
# In Cloud Shell (authenticated automatically)
git clone your-repository
cd your-repository
adk deploy agent_engine \
    --project=$PROJECT_ID \
    --region=us-central1 \
    sample_agent \
    --agent_engine_config_file=sample_agent/.agent_engine_config.json
```

## Additional Resources

- [Vertex AI IAM Roles](https://cloud.google.com/vertex-ai/docs/general/access-control)
- [Service Account Best Practices](https://cloud.google.com/iam/docs/best-practices-service-accounts)
- [ADK Documentation](https://cloud.google.com/vertex-ai/docs/agent-builder/agent-development-kit)
