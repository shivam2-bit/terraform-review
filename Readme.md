# AVD_PoC Terraform Repo Review

**Scope:** Repository structure and Terraform hygiene/readiness for scaling into a production-grade AVD deployment.

## 1) High-level assessment
This repo is currently a **PoC skeleton**: environment folders exist, but it is **not yet structured or sanitized** for production-grade Terraform (state management, modularity, portability, and governance controls are incomplete).

## 2) What’s good / already in place
- Clear environment separation exists (`env-ado-mac2`, `env-gss-mac1` with `devtest/` and `prod/`).
- `.gitignore` exists and includes Terraform ignore patterns (good intent).

## 3) Findings (issues/gaps)
### F1 — Terraform state and local runtime artifacts are included
- `terraform.tfstate*` and `.terraform/` provider binaries appear inside env folders.
- This is a **blocker** for enterprise Terraform repos (state may contain sensitive infra metadata; committing it causes drift and governance issues).

### F2 — Provider configuration is placed in `versions.tf` and includes hardcoded values
- `versions.tf` includes both `terraform.required_providers` and `provider "azurerm"`.
- `subscription_id` and `environment = "usgovernment"` are hardcoded.
- This reduces portability and complicates multi-env/multi-subscription execution.

### F3 — Devtest/Prod duplication and naming collision risk
- `devtest` and `prod` folders appear duplicated.
- Resource naming appears identical across environments in the current PoC → collision/drift risk as the repo grows.

### F4 — Module/backend scaffolding exists but is unused/empty
- `modules/avd-wrapper/` exists but is empty.
- `backend.tf` and `providers.tf` exist but are empty.
- Suggests intended architecture (remote backend + modular design) but it is not implemented yet.

### F5 — Documentation/compliance scaffolding present but empty
- Root README is generic and does not document repo purpose, how to run, or env-to-subscription mapping.
- `compliance/` exists but does not contain actionable standards/controls.

## 4) Recommendations (actionable)
### A) Required fixes (High Priority)
1. **Remove all local state + `.terraform/` from version control and repo packages**
   - Remove: `**/terraform.tfstate*`, `**/.terraform/`
   - Ensure `.gitignore` is enforced and future zip shares are sanitized.

2. **Implement remote backend per environment**
   - Populate `backend.tf` using Azure Storage backend (state container + unique state key per env).
   - Required for collaboration, locking, and preventing local-state drift.

3. **Parameterize subscription/environment**
   - Avoid hardcoding subscription ID and environment in code.
   - Use pipeline variables / variable groups / tfvars (not committed) to set environment-specific values.

### B) Structure improvements (Recommended for scale)
4. **Move provider block to `providers.tf`; keep `versions.tf` only for versions/providers**
   - `versions.tf`: `required_version` + `required_providers`
   - `providers.tf`: `provider "azurerm" { ... }`

5. **Convert env folders into thin wrappers; implement real modules**
   - Introduce modules such as:
     - `networking` (vnet/subnets/nsg/route tables/private endpoints if needed)
     - `avd` (host pool/workspace/app group/scaling plan)
     - `session-hosts` (VMs/extensions/domain join/image strategy)
     - `monitoring` (diagnostic settings/log analytics)
     - `identity` (RBAC, managed identities)
   - Prevents env-level copy/paste growth as AVD resources expand.

6. **Reduce dev/prod duplication**
   - Reuse module calls; isolate env differences in tfvars.
   - Ensure naming conventions include environment identifiers.

### C) Governance / quality (Nice-to-have but valuable)
7. **Add standard tags** (owner/app/env/cost-center/etc.) and enforce consistently.
8. **Update README** with:
   - current deployed scope,
   - target scope (full AVD),
   - how to init/plan/apply,
   - backend/state strategy,
   - env-to-subscription mapping.

## 5) Clarifications needed (to proceed beyond structural review)
- Please confirm the **ticket number** for tracking this review.
- If deeper validation is desired, provide a **sandbox subscription** (or pipeline runner access) so we can run `terraform fmt/validate/plan` using the remote backend.
