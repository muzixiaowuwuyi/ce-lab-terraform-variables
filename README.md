
# Lab M4.02 - Terraform Variables & Parameterization

## 🎯 Overview
Successfully implemented a multi-environment (Dev/Prod) S3 deployment using a single Terraform configuration parameterized with variables and managed via Workspaces.

## 🏗️ Environments Managed
- **Dev Environment:** `myapp-guangzheng-li-dev-bucket`
  - Versioning: Disabled
  - Tags: Development specific
- **Prod Environment:** `myapp-guangzheng-li-prod-bucket`
  - Versioning: Enabled (AES256)
  - Tags: Production specific (including Backup: Daily)

## 🔧 Technical Implementation
- **Variable Validation:** Implemented `condition` rules to restrict `environment` to specific values and `bucket_prefix` to regex-compliant strings.
- **Workspaces:** Utilized `terraform workspace` to maintain isolated state files for different environments.
- **Dynamic Naming:** Used string interpolation `${var.prefix}-${var.env}` to ensure consistent naming conventions.

## 💻 Key Commands Used
- `terraform workspace new prod`: Created isolated state for production.
- `terraform apply -var-file="dev.tfvars"`: Deployed using dev-specific parameters.
- `terraform state list`: Verified resources within the active workspace.

## 📸 Screenshots
- Dev Apply Output: ![dev](./screenshots/dev-outputs.png)
- Prod Apply Output: ![prod](./screenshots/prod-outputs.png)
- Console Verification: ![console](./screenshots/buckets.png)
- Versioning Comparison: ![versioning](./screenshots/compare-enviroments.png)