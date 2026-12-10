# Terraform for GitHub OIDC

This directory contains Terraform configuration to set up Google Cloud authentication for GitHub Actions using Workload Identity Federation.

## Usage

1.  **Initialize Terraform:**
    ```bash
    terraform init
    ```

2.  **Create a `terraform.tfvars` file with the following content:**
    ```
    project_id      = "your-gcp-project-id"
    service_account = "your-service-account-name"
    repo            = "your-github-organization/your-repo-name"
    pool            = "github-pool"
    provider        = "github-provider"
    organization    = "your-github-organization"
    ```

3.  **Apply the Terraform configuration:**
    ```bash
    terraform apply
    ```

4.  **The output will provide the `workload_identity_provider` to use in your GitHub Actions workflow.**

## Re-enable scheduled GitHub Actions runs

Enable GitHub Actions for the repository and complete the authentication setup
below before restoring either schedule on the default branch.

### Google Cloud authentication

- Configure a Workload Identity Federation (WIF) provider for GitHub Actions
  OIDC. Its attribute condition must allow the repository running the workflow.
  Set the Terraform `repo` value to that repository's full `owner/repository`
  name. The [upstream configuration](vars/env.tfvars) allows `google/adk-recipes`.
- Grant the repository's federated principal `roles/iam.workloadIdentityUser`
  on the service accounts it needs to impersonate. Keep `id-token: write`
  on the jobs that authenticate.
- If the auth step reports a missing provider input, check the provider value
  passed by the workflow. If Google Cloud rejects the credential by attribute
  condition, check that the provider allows the repository running the job.

### AI Scheduled Issue Triage

In **Settings → Secrets and variables → Actions → Variables**, set
`GCP_WIF_PROVIDER` to the full WIF provider resource name,
`SERVICE_ACCOUNT_EMAIL` to the service account email, `GOOGLE_CLOUD_PROJECT`
to the project ID, and `GOOGLE_CLOUD_LOCATION` to the location used by the model.
Enable the Vertex AI API and allow the service account to invoke the model.

To use a GitHub App for labelling, set the `APP_ID` variable and
`APP_PRIVATE_KEY` secret and install the app with issue write access.
Otherwise, the workflow uses its GitHub Actions token. Run it manually
with an eligible open issue to verify authentication and labelling.

To restore the previous four-hour cadence, add this block alongside
`workflow_dispatch` under `on` in
[`ai-issue-scheduled-triage.yml`](../workflows/ai-issue-scheduled-triage.yml).

```yaml
  schedule:
    - cron: '0 */4 * * *'
```

### Recipe Images

Set `WORKLOAD_IDENTITY_PROVIDER`, `SERVICE_ACCOUNT`, and `REGISTRY_HOST` in
[`recipe-images.yml`](../workflows/recipe-images.yml) to match your Google Cloud
setup. Enable the Artifact Registry API, create a Docker repository, grant the
service account `roles/artifactregistry.writer` on that repository, and update
the image prefix in [`recipe_images_matrix.py`](../scripts/recipe_images_matrix.py)
to point to it.

Run the workflow manually with one deployable recipe and `dry_run: true` to
verify authentication and the build. Set `dry_run: false` to verify publishing.

To restore the previous Tuesday 04:23 UTC cadence, add this block under `on`
alongside `push` and `workflow_dispatch` in `recipe-images.yml`. The scheduled
run builds and publishes images for all eligible recipes.

```yaml
  schedule:
    - cron: '23 4 * * 2'
```
