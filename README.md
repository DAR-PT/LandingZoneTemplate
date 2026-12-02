# LandingZoneTemplate

Template for creating sandbox spokes, including their networking, Container App,
and hub connectivity.

## Region for new deployments

The landing-zone Terraform configuration is now deployed in Sweden Central.
The successful Terraform Apply at `DAR-PT/dar-eu-sandbox-landing-zone` commit
`e1ef172` reported no infrastructure drift on 2 December 2026.

New repositories generated from this template create their resource group,
spoke VNet and Container App in Sweden Central (`swedencentral`). The app uses
the shared `cae-shared-swc` environment in `RG-Hub-SBX`.

**Prerequisite:** Verify that the shared Sweden Central Container Apps
environment is available and that the subscription has the required regional
service capacity and permissions before planning or creating a spoke. Review
the landing-zone plan carefully: changes to shared infrastructure can affect
existing spokes. Generating a repository does not create the shared environment.

The hub, core services and gateway are configured for Sweden Central, while
their resource groups retain their existing metadata locations. The previous
North Europe Container Apps environment and existing North Europe spokes remain
separate resources until deliberately migrated. Existing storage and workload
resources are not migrated by this template. Sweden Central spokes depend on
the shared hub and services; consider cross-region latency, transfer costs and
availability for any dependencies that remain elsewhere. The example app uses
external ingress; private endpoints or private ingress may need additional
region-specific DNS and networking configuration.

Existing cloned spoke repositories are not updated by changes to this template.
Do not apply this configuration to an existing North Europe spoke as a migration:
location changes can require destructive replacements. Plan a separate migration
and review the state and workload before any such change.

## Spoke naming

Choose a short, unique spoke name, such as `certificationmanagement`. Enter only
the name, **without** the `spoke-` prefix. The repository-generation workflow
converts it to lowercase and uses it to create:

| Item | Example |
| --- | --- |
| GitHub repository | `DAR-PT/spoke-certificationmanagement` |
| Azure resource group | `RG-Spoke-certificationmanagement-SBX` |
| Container App | `certificationmanagement-app` |
| Internal hostname | `certificationmanagement.dar.internal` |
| Terraform state blob | `tfstate/certificationmanagement.tfstate` |

Spoke Terraform state and the spoke allocation registry are stored in the
`tfstate` and `spokeregcontainer` containers of storage account
`coresbxstorageswc` in `RG-Core-SBX-SWC`. The infrastructure repository owns
creation of these containers; the spoke workflows require them to exist. The
allocation workflow starts with an empty registry if `spokes.json` is absent
and saves it after setup succeeds. The cleanup workflow only bootstraps a
missing registry when there are no spoke resource groups; if groups exist,
restore the registry before cleanup to avoid losing allocations.

The creation workflow derives the spoke name from the repository name by
removing the `spoke-` prefix. Use a name that starts with a letter, ends with a
letter or digit, contains only lowercase letters, digits and single hyphens,
and is at most 28 characters long. This is a conservative recommendation to
accommodate the generated Azure Container App name; the repository-generation
workflow does not enforce these naming rules.

## Create a repository and deploy a spoke

### Prerequisites

- Access to run workflows in `DAR-PT/LandingZoneTemplate` and the generated spoke
  repository.
- The template repository's `GH_PAT`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and
  `AZURE_SUBSCRIPTION_ID` secrets configured. The token must be able to create a
  private repository in `DAR-PT`, push its contents, and configure its secrets.
- Azure authentication configured for the generated repository, including any
  required federated identity trust and permissions to manage the spoke, hub
  resources, state storage, and spoke registry.
- A valid-looking `@emeal.nttdata.com` email address for the person creating the
  spoke. The address is supplied by the workflow user; neither the mailbox nor
  its ownership is verified.

### Step by step

1. In `DAR-PT/LandingZoneTemplate`, open **Actions** and select
   **Generate_Repo_From_Template**.
2. Select **Run workflow**, enter the `spoke_name` without the `spoke-` prefix,
   and enter `Owner_Email`, for example `user@emeal.nttdata.com`. Run the
   workflow and check that it succeeds. Invalid email addresses are rejected
   before repository creation.
3. The workflow creates a private `DAR-PT/spoke-<name>` repository, copies the
   contents of the **default branch** of `DAR-PT/LandingZoneTemplate` into it,
   and removes the platform-only repository-generation and cleanup workflows.
   It also configures the three Azure secrets in the new repository. Selecting
   another workflow branch does not change the template repository being cloned.
4. Open the generated repository and verify that `owner.auto.tfvars.json`
   contains the intended `Owner_Email` and that Azure authentication is ready.
   Terraform loads this file automatically and uses the email for the resource
   group's `Owner_Email` tag. The email is stored in the repository, Terraform
   state, and the Azure tag; it is not a secret.
5. In the generated repository, open **Actions**, select **Initial_Setup**, and
   select **Run workflow**. Set `keepalive` to `true` to
   protect the spoke for the next cleanup cycle, or leave the default `false`
   to allow cleanup. Run the workflow.
6. Check the workflow logs and Azure resources. The workflow allocates a spoke
   index, initializes the spoke's Terraform state, plans and applies Terraform,
   creates Application Gateway objects, and attempts to upload the updated spoke
   registry. A repository being created does not by itself mean the Azure spoke
   was deployed.
7. For subsequent Terraform changes, commit the changes to the spoke repository.
   To preview them without applying, open **Actions**, select **Plan Spoke
   Terraform**, select **Run workflow**, and review the plan in the run logs.
8. When ready to apply changes, select **Apply Spoke Terraform** in the spoke
   repository's Actions tab and select **Run workflow**. Check the run logs
   and Azure resources afterward. This workflow creates and immediately applies
   a fresh plan; it does not reuse or require approval of the plan from step 7.

If deployment fails, inspect the logs, Azure resources, Terraform state, and
spoke registry before retrying: a failed run may have already created resources
or partially completed the setup.

For an existing repository using this template, add `owner.auto.tfvars.json`
before deploying:

```json
{
  "Owner_Email": "user@emeal.nttdata.com"
}
```

For direct Terraform use, provide the required `Owner_Email` variable through
a `.tfvars` file, environment variable, or command-line argument.

## Delete Spokes and keepalive

**Clear_Spokes** (`.github/workflows/Clear_Spokes.yml`) is a platform workflow
in the template repository. It runs daily at **20:12 UTC** and can also be
started manually from **Actions → Clear_Spokes → Run workflow**.

**Warning:** This is a bulk cleanup, not a delete-by-name operation. Each run
selects every resource group in the configured Azure subscription whose name
contains `RG-Spoke-` and whose `keepalive` tag is not exactly `true`, including
groups where the tag is missing. Do not run it manually unless all eligible
spokes can be deleted.

For each selected group, the workflow attempts to remove associated hub peering,
private DNS links and CNAME, and Application Gateway objects, then requests
asynchronous resource-group deletion. After successful cleanup steps, it compares
a fresh `spokes.json` with the resource groups in the configured subscription.
A registry entry is removed when its `RG-Spoke-<name>-SBX` resource group is
absent; existing groups, including keepalive groups and groups still being
deleted, are retained. A later successful run removes entries once deletion
has completed. The workflow does **not** delete the GitHub repository or
Terraform state blob.

The workflow identity must be able to list all spoke resource groups in the
subscription: an incomplete listing can cause valid entries to be removed.
An ETag-conditional upload prevents overwriting a registry that changed during
reconciliation; a conflict fails the workflow and requires a retry. It does
not protect an allocation already written by an in-progress rehydration before
its resource group exists. **Do not run spoke creation or rehydration during
cleanup**, including the scheduled run; coordinate those workflows separately.
Cleanup errors can prevent reconciliation entirely. Check the workflow logs,
Azure resources and registry after every run.

A resource group tagged `keepalive=true` is skipped for that cleanup run. The
workflow then attempts to reset that tag to `false`, so protection lasts only
one successful cleanup cycle unless the tag is set to `true` again before the
next run. To protect a spoke, update the `keepalive` tag on its Azure resource
group before cleanup; verify the tag and workflow outcome rather than assuming
the reset succeeded.

To clean up eligible spokes manually:

1. Review **all** matching resource groups and their `keepalive` tags in the
   configured subscription. Set `keepalive=true` on any spoke that must survive
   this run; groups already tagged `true` will be reset to `false` afterward.
2. Run **Clear_Spokes** from the template repository's Actions tab.
3. Inspect the run logs and verify resource-group deletion and registry updates
   in Azure. Resolve any failed or incomplete cleanup before reusing a spoke
   name or index.
4. Manage the remaining GitHub repository and Terraform state separately,
   according to your organization's retention and recovery procedures.

## Planning and applying changes to an existing spoke

Run **Plan Spoke Terraform** or **Apply Spoke Terraform** manually from the
generated `spoke-<name>` repository. Both workflows use the existing Azure
credentials, spoke registry entry, Terraform state, resource group `keepalive`
tag, and `owner.auto.tfvars.json`. They fail if the registry entry or state is
missing; they do not allocate an index or rehydrate a spoke.

The plan workflow displays a plan without applying it. The apply workflow
creates a fresh plan and immediately applies that plan; it does not reuse or
require approval of a prior plan workflow run. Neither workflow reconciles
Application Gateway objects.

Newly generated repositories include both workflows and the shared
`.github/actions/prepare-spoke` action. To use them in an existing repository,
copy both workflow files and the shared action into it.
