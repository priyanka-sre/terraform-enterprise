# Terraform on Azure with Azure DevOps

A learning project that deploys one Linux VM and its network on Azure with Terraform, driven by an Azure DevOps pipeline. It is **not production-ready**.

## What it creates

- A resource group in North Europe
- A virtual network (10.0.0.0/16) and subnet (10.0.1.0/24)
- A network security group allowing SSH (22) and HTTP (80)
- A static public IP and network interface
- An Ubuntu 22.04 VM (`Standard_D2s_v3`)

Terraform state is kept in Azure Blob Storage.

## Pipeline

| Stage | What it does |
|---|---|
| Validate | `terraform validate` |
| Plan | Saves a plan as a pipeline artifact |
| Apply | Applies that plan |
| Destroy | Waits for manual approval, then destroys the resources |

The pipeline runs on pushes to `main`, and Apply runs without an approval step.

## Files

| File | Contents |
|---|---|
| `main.tf` | Azure resources |
| `variables.tf`, `outputs.tf` | Inputs and outputs |
| `backend.tf` | Provider and remote state settings |
| `azure-pipelines.yml` | The pipeline |

## Run it

You need Terraform, the Azure CLI and an Azure subscription. **The resources cost money until you destroy them.**

The subscription ID, tenant ID and storage account name in this repo are specific to one environment. Replace them with your own in `backend.tf` and `azure-pipelines.yml`.

```bash
az login

az group create --name rg-terraform-state --location northeurope
az storage account create --name <your-storage-account> \
  --resource-group rg-terraform-state --location northeurope --sku Standard_LRS
az storage container create --name tfstate --account-name <your-storage-account>

terraform init \
  -backend-config="resource_group_name=rg-terraform-state" \
  -backend-config="storage_account_name=<your-storage-account>"

terraform plan -var="admin_password=<a-strong-password>" -out=tfplan
terraform apply tfplan

# when finished
terraform destroy -var="admin_password=<a-strong-password>"
```

## Known limits

- SSH and HTTP are open to any source address, and the VM uses password login. Use it only for short-lived tests.
- The `location` and `vm_size` variables are not used; `main.tf` hardcodes both.
- The resource group in `backend.tf` differs from the one in the pipeline, so pass it at `init` as shown.
- The Destroy job runs an extra `terraform apply tfplan` step that should be removed.

## Next steps

1. Use SSH keys and limit SSH to a known address.
2. Keep secrets in Azure Key Vault.
3. Use the unused variables and move IDs out of the code.
4. Add an approval step before Apply.
