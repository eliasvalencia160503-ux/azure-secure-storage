# Azure Secure Storage

**Status:** ✅ Deployed with Terraform and tested end to end. All validation scripts pass, and CI scans every change and runs a real `terraform plan` on each pull request.

[![Terraform CI](https://github.com/eliasvalencia160503-ux/azure-secure-storage/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/eliasvalencia160503-ux/azure-secure-storage/actions/workflows/terraform-ci.yml)

> 🎬 **Video walkthrough:** _coming soon_

---

## 📖 Overview

Picture a small accounting firm that moves its client files (tax returns, payroll exports, signed contracts) from an office file server to Azure Storage. Moving them is easy. Keeping them safe is hard, because the most common cloud storage breaches don't come from clever hackers. They come from simple mistakes:

- A storage container accidentally left **public**, so anyone with the link can download client files.
- An **account key** or SAS link pasted into a script, an email or a Git repo. That one string gives full access to everything, and it doesn't expire.
- Storage that's reachable **from anywhere on the internet**, so a leaked credential works from any location.
- A file **deleted or overwritten** by mistake or by ransomware, with no way to get it back.
- Records that must be **kept unchanged** for a set period, but that anyone with access can edit or delete.
- Infrastructure changed by hand in the portal, so a risky setting slips into production and **nobody reviewed it**.

This project builds a storage setup that blocks each of these mistakes by design, then **proves** the protections work with automated tests. It's all defined in Terraform, so the same secure setup can be rebuilt the same way every time.

**What the system does:**

- **Stores client files** in a private blob container and an Azure Files share.
- **Requires a real identity for every request.** Account keys, SAS links and anonymous access are turned off. Users and apps sign in with Entra ID and need an RBAC role that matches their job.
- **Limits where requests can come from.** The firewall denies everything by default. Inside the company network (a VNet), traffic uses a **private endpoint**, so it never touches the public internet.
- **Lets apps reach data without passwords.** An app server (a Linux VM) uses a **managed identity**, so there is no secret to store or leak.
- **Protects data from loss.** Versioning, soft delete, a WORM (write once, read many) retention policy, and lifecycle rules that move old data to cheaper storage.
- **Checks every infrastructure change before it ships.** GitHub Actions formats, validates and security-scans the code, then shows a `terraform plan` on each pull request. It logs in to Azure with **OIDC**, so no Azure password is stored in GitHub.

**Business outcome:** client data is reachable only by approved people and apps, only from approved networks, and every access is tied to an identity. A mistake or an attack can be undone, and no infrastructure change reaches Azure without being scanned and reviewed. The Azure services are how it's built, not the point.

### 🎯 Business risk → control

| Business risk | What could go wrong | Control in this project |
|---|---|---|
| Public exposure | A container is set to public, and client files are indexed or downloaded | Anonymous access disabled at the account level; container is `private` |
| Leaked credentials | An account key or SAS link leaks and gives full access | Shared-key access **disabled**; only Entra ID tokens are accepted |
| Too much access | Every employee or app can read and write everything | RBAC data roles per identity: the app server can only **read** |
| Secrets on servers | Passwords stored on the app server get stolen | **Managed identity**: Azure issues short-lived tokens, nothing to store |
| Open network | A stolen identity works from anywhere | Firewall `Deny` by default + **private endpoint** + service endpoint |
| Data loss / ransomware | Files are deleted or overwritten | Versioning + 7-day soft delete for blobs and containers |
| Record retention | Records are changed before the retention period ends | Container **immutability (WORM)** policy |
| Storage costs grow | Old files sit forever on the most expensive tier | Lifecycle rule: Cool after 30 days, delete after 365 |
| Unreviewed changes | A risky setting is pushed straight to Azure | CI: fmt, validate, **Checkov** scan, `plan` on every PR |
| CI credentials leak | A stored cloud password in GitHub gets stolen | **OIDC** federated login, no client secret; read-only CI role |

### Skills demonstrated

- **IaC (Infrastructure as Code)** with Terraform: `azurerm` 5.x, `azuread`, variables, outputs, **remote state** and a separate bootstrap config
- **Azure Storage security**: shared key off, public access off, TLS 1.2, HTTPS only, infrastructure encryption, firewall, versioning, soft delete, immutability, lifecycle management
- **Azure networking**: VNet, subnets, NSGs, service endpoint, **private endpoint**, private DNS zone
- **Identity & access**: Entra ID, RBAC (management plane vs. data plane), **managed identity**, app registration, service principal, **OIDC federated credentials**
- **Compute**: Linux VM, running scripts on it with `az vm run-command`, getting a token from IMDS (the VM's metadata service)
- **Scripting & testing**: PowerShell + Azure CLI checks of the settings, Bash + `curl` tests of real behavior (both allowed and blocked)
- **CI/CD & DevSecOps**: GitHub Actions, Checkov security scanning, `plan` on pull requests
- **Troubleshooting**: 401 vs. 403, firewall vs. RBAC errors, RBAC propagation delay, stuck state locks, OIDC subject mismatch, VM quota limits

---

## 🏗️ Architecture

### How the pieces connect

```mermaid
flowchart LR
    subgraph GH["GitHub Actions"]
        CI["CI job<br/>fmt · validate · Checkov"]
        PLAN["plan job (PRs only)<br/>OIDC login"]
    end

    subgraph BOOT["securestg-tfstate-rg (bootstrap, never destroyed)"]
        STATE[("sttfstate&lt;random&gt;<br/>container: tfstate")]
        APP["Entra app registration<br/>+ federated credential"]
    end

    subgraph RG["securestg-rg (main config)"]
        subgraph VNET["VNet securestg-vnet 10.0.0.0/16"]
            subgraph VMSUB["subnet securestg-vm 10.0.1.0/24<br/>NSG · service endpoint: Storage"]
                VM["🖥️ Linux VM (app server)<br/>system-assigned managed identity"]
            end
            subgraph PESUB["subnet securestg-pe 10.0.2.0/24 · NSG"]
                PE["🔒 Private endpoint (blob)<br/>10.0.2.4"]
            end
        end
        DNS["Private DNS zone<br/>privatelink.blob.core.windows.net"]
        SA[("🗄️ Storage account<br/>container: privatecont (WORM)<br/>file share: sharefile")]
    end

    ME(["👤 Admin laptop<br/>(allowed IP)"])
    X(["🚫 Anyone else"])

    PLAN -- "OIDC token" --> APP
    PLAN -- "read + lock state" --> STATE
    ME -- "az login · terraform" --> STATE
    ME -- "firewall IP rule" --> SA
    VM -- "blob via private endpoint" --> PE --> SA
    VM -- "files via service endpoint" --> SA
    DNS -. "blob name → 10.0.2.4" .- VNET
    X -. "blocked by firewall" .-> SA
```

### Who can reach the data, and how

| Who | Path | Allowed by |
|---|---|---|
| App server (blob) | `<account>.blob.core.windows.net` resolves to **10.0.2.4**, the private endpoint | Private endpoint + private DNS, then the **Storage Blob Data Reader** role |
| App server (file share) | Public endpoint, but over the Azure backbone from the `vm` subnet | **Service endpoint** + subnet firewall rule, then the **Storage File Data Privileged Reader** role |
| Admin laptop | Public endpoint | Firewall **IP rule**, then the **Storage Blob Data Contributor** role |
| Anyone else | Public endpoint | ❌ Blocked: the firewall denies by default; anonymous and shared-key access are off |

### What happens when the app server reads a file

```mermaid
sequenceDiagram
    autonumber
    participant VM as Linux VM
    participant IMDS as IMDS (169.254.169.254)
    participant DNS as Private DNS zone
    participant PE as Private endpoint (10.0.2.4)
    participant SA as Storage account

    VM->>IMDS: "Give me a token for https://storage.azure.com/"
    IMDS-->>VM: Short-lived Entra ID token (managed identity)
    VM->>DNS: Resolve <account>.blob.core.windows.net
    DNS-->>VM: 10.0.2.4 (private IP, not the public one)
    VM->>PE: GET list blobs + "Authorization: Bearer <token>"
    PE->>SA: Private traffic over the Azure network
    SA->>SA: Token valid? (else 401)<br/>RBAC data role? (else 403)
    SA-->>VM: 200 OK + blob list
```

No password is stored on the VM, and the request never leaves the private network.

### What happens when someone proposes a change

```mermaid
sequenceDiagram
    autonumber
    participant DEV as Engineer
    participant GH as GitHub Actions
    participant ENTRA as Entra ID
    participant ST as State storage
    participant AZ as Azure (read-only)

    DEV->>GH: Open pull request
    GH->>GH: Job 1: fmt -check · validate · Checkov scan
    alt Any check fails
        GH-->>DEV: ❌ Red check: fix before merging
    else All checks pass
        GH->>ENTRA: Job 2: signed GitHub OIDC token<br/>(subject = this repo's pull request)
        ENTRA-->>GH: Short-lived Azure token (no stored secret)
        GH->>ST: terraform init: read state, take the lock (blob lease)
        GH->>AZ: terraform plan: compare code with real resources (Reader role)
        GH-->>DEV: ✅ Plan shown in the PR: exactly what would change
    end
    DEV->>DEV: Review, merge, then run terraform apply by hand
```

### Who builds what

```mermaid
flowchart TB
    BS["🟤 bootstrap/ (run once, local state)"] --> B1[State RG + storage account + container]
    BS --> B2[App registration + service principal + federated credential]
    BS --> B3[CI roles: Reader + state container access]

    TF["🟣 terraform/ (created and destroyed each session)"] --> R1[Storage account, container, file share]
    TF --> R2[Lifecycle + immutability policies]
    TF --> R3[VNet, subnets, NSGs, private endpoint, DNS]
    TF --> R4[Linux VM + managed identity]
    TF --> R5[RBAC data roles]

    GHS["⚫ GitHub settings (once)"] --> G1[Secrets + variables for the plan job]

    SC["🟢 scripts/"] --> S1[Prove the controls work]
```

---

## 🏷️ Naming conventions

Every main resource name starts with `var.prefix` (default `securestg`).

| Resource | Pattern | Value |
|---|---|---|
| Resource group | `${prefix}-rg` | `securestg-rg` |
| Storage account | `${prefix}<8 random chars>` (lowercase letters and numbers, no hyphens) | `securestg<random>` |
| Blob container | fixed | `privatecont` |
| File share | fixed | `sharefile` |
| Virtual network | `${prefix}-vnet` | `securestg-vnet` |
| Subnets | `${prefix}-vm`, `${prefix}-pe` | `securestg-vm`, `securestg-pe` |
| NSGs | `${prefix}-vmnsg`, `${prefix}-pensg` | `securestg-vmnsg`, `securestg-pensg` |
| Private endpoint | `${prefix}-pe` | `securestg-pe` |
| Private DNS zone | fixed (set by Azure) | `privatelink.blob.core.windows.net` |
| VM / NIC | `${prefix}-linuxvm`, `${prefix}-nic` | `securestg-linuxvm`, `securestg-nic` |
| State resource group | fixed | `securestg-tfstate-rg` |
| State storage account | `sttfstate<8 random chars>` | `sttfstate<random>` |
| State container / key | fixed | `tfstate` / `securestg.tfstate` |
| CI app registration | fixed | `github-azure-secure-storage-ci` |

Every resource gets the same tags: `project`, `environment`, `owner`, `managed_by`.

---

## 🛡️ Security controls and how each one is proven

| Control | How it's implemented | How it's verified |
|---|---|---|
| No shared-key (account key / SAS) access | `shared_access_key_enabled = false`, `default_to_oauth_authentication = true` | `validate-config.ps1` (setting) · `test-negative.ps1` → `KeyBasedAuthenticationNotPermitted` (behavior) |
| No anonymous / public access | `allow_nested_items_to_be_public = false`, container `private` | `validate-config.ps1` · `test-negative.ps1` → `PublicAccessNotPermitted` |
| Encryption in transit | `min_tls_version = "TLS1_2"`, `https_traffic_only_enabled = true` | `validate-config.ps1` |
| Double encryption at rest | `infrastructure_encryption_enabled = true` | `az storage account show` / portal |
| Firewall, deny by default | `network_rules`: `default_action = "Deny"`, one IP rule, one subnet rule | `validate-config.ps1` |
| Private connectivity | Blob private endpoint + private DNS zone linked to the VNet | `test-blob.sh`: DNS resolves to `10.0.2.4` from inside the VM |
| Least-privilege data access | Admin = Blob Data Contributor; VM = Blob Data **Reader** + File Data Privileged **Reader** | `test-blob.sh` / `test-file.sh` → `200`; removing the role → `403` (break-fix test) |
| No secrets on the VM | System-assigned managed identity, token from IMDS | `test-blob.sh` / `test-file.sh` |
| Recovery from deletes | Blob versioning + 7-day blob and container soft delete | Portal |
| WORM retention | Container immutability policy, 1 day, **unlocked** so the lab can be torn down | Portal (deleting a protected blob fails) |
| Lifecycle / cost | Cool after 30 days, delete after 365, old versions deleted after 90 | Portal |
| Subnet protection | One NSG per subnet | Checkov `CKV2_AZURE_31` passes |
| Hardened state store | Same hardening as the data account + `prevent_destroy` | Checkov scan in CI |
| No CI passwords | OIDC federated credential pinned to this repo's PRs by immutable IDs | `plan` job logs in with no client secret |
| Least-privilege CI | `Reader` on the subscription + Blob Data Contributor on the `tfstate` container only | CI can plan, but cannot change resources |

---

## ⚙️ CI/CD

Workflow: [.github/workflows/terraform-ci.yml](.github/workflows/terraform-ci.yml)

| Trigger | Job 1: `terraform` (no Azure credentials) | Job 2: `plan` |
|---|---|---|
| Pull request | `fmt -check -recursive` · `init -backend=false` + `validate` for `terraform/` and `bootstrap/` · Checkov scan of the whole repo | Runs only if job 1 passes. OIDC login → `init` with remote state → `plan -input=false` |
| Push to `main` | Same checks | — |

**Design choices**

- **No stored Azure password.** For each run, GitHub issues a short-lived signed token. Entra ID accepts it only if the subject exactly matches `repo:<owner>@<ownerId>/<repo>@<repoId>:pull_request`. IDs are used instead of names because a name can be renamed or taken over by someone else; an ID can't.
- **Plan in CI, apply by hand (on purpose).** Every PR shows exactly what would change, and a person runs `terraform apply` after review. Automatic deployment behind an approval step is listed under [Known gaps](#️-known-gaps-and-next-improvements).
- **Every Checkov finding is fixed or skipped with a written reason**, using an inline `#checkov:skip=<ID>:<reason>` next to the resource so the reason gets reviewed along with the code:
  - `CKV2_AZURE_31` (subnet without an NSG): **fixed** by adding an NSG to each subnet.
  - `CKV_AZURE_206` (geo-replication): LRS is enough for disposable lab data.
  - `CKV2_AZURE_1` (customer-managed keys): would need Key Vault; double Microsoft-managed encryption is used instead.
  - `CKV_AZURE_59` / `CKV_AZURE_35` / `CKV2_AZURE_33` on the state account: GitHub-hosted runners have changing public IPs and sit outside any VNet, so the state store is protected by **identity instead of network** (keys off, no anonymous access, RBAC required).
  - `CKV_AZURE_249`: a **false positive**. The rule's regex was written before GitHub's ID-based OIDC subject format existed. I confirmed this by reading the rule's source code.

**GitHub settings used by the `plan` job**

| Name | Type | Purpose |
|---|---|---|
| `AZURE_CLIENT_ID` | Variable | App registration client ID → `ARM_CLIENT_ID` |
| `AZURE_TENANT_ID` | Variable | Entra tenant ID → `ARM_TENANT_ID` |
| `AZURE_SUBSCRIPTION_ID` | Secret | → `ARM_SUBSCRIPTION_ID` and `TF_VAR_subscription_id` |
| `MY_PUBLIC_IP` | Secret | Firewall IP rule → `TF_VAR_my_public_ip` |
| `SSH_PUBLIC_KEY` | Variable | VM admin public key → `TF_VAR_ssh_public_key` |

The repo is public, so the subscription ID and IP are stored as **secrets**, which are masked in logs.

---

## 📁 Repository layout

```text
.
├── bootstrap/                 # Run once, local state (git-ignored), never destroyed
│   ├── main.tf                #   state RG + storage + container, CI app registration,
│   │                          #   service principal, federated credential, CI roles
│   ├── outputs.tf             #   state account name, client_id, tenant_id
│   └── providers.tf · variables.tf · versions.tf
├── terraform/                 # Main lab (created and destroyed each session)
│   ├── backend.tf             #   remote state in the bootstrap account (Entra ID auth)
│   ├── main.tf                #   storage, network, private endpoint, DNS, VM, RBAC
│   ├── outputs.tf             #   names and IDs used by the scripts
│   ├── terraform.tfvars.example
│   └── providers.tf · variables.tf · versions.tf
├── scripts/
│   ├── validate-config.ps1    # Setting checks: TLS, HTTPS, shared key, public access, firewall
│   ├── test-negative.ps1      # Behavior: anonymous + shared-key requests must be BLOCKED
│   ├── test-blob.sh           # Runs ON the VM: DNS → private endpoint, list blobs via managed identity
│   └── test-file.sh           # Runs ON the VM: list the file share via managed identity
├── docs/
│   └── learning-notes.md      # Stage-by-stage notes, mistakes and break-fix challenges
└── .github/workflows/
    └── terraform-ci.yml       # Static checks + Checkov + plan on PRs
```

---

## ✅ Prerequisites (Windows / PowerShell)

- An Azure subscription where you can create resources **and** role assignments (Owner, or Contributor + User Access Administrator), plus permission to create app registrations in Entra ID
- [Terraform](https://developer.hashicorp.com/terraform/install) 1.16 or newer
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), signed in:

```powershell
az login
```

```powershell
az account show
```

- An SSH key pair. Only the **public** key is used.
- vCPU quota for `Standard_D2as_v4` in the region (default `eastus`). Check with:

```powershell
az vm list-usage --location eastus -o table
```

---

## 🪜 Deploy steps

### Step 1: Bootstrap the state store and CI identity (once)

If you fork this repo, first change the federated credential `subject` in [bootstrap/main.tf](bootstrap/main.tf) to **your** owner and repo IDs:

```powershell
gh api users/<owner> --jq .id
```

```powershell
gh api repos/<owner>/<repo> --jq .id
```

Create `bootstrap/terraform.tfvars` (git-ignored) containing `subscription_id = "<your-subscription-id>"`, then:

```powershell
cd bootstrap
```

```powershell
terraform init
```

```powershell
terraform apply
```

```powershell
terraform output
```

> 💡 Bootstrap keeps its state **locally** (`bootstrap/terraform.tfstate`, git-ignored). This config creates the place where the main config's state lives, so it can't store its own state there. Back the file up outside the repo.

### Step 2: Point the main config at the state store

Put the `storage_account_name` output into [terraform/backend.tf](terraform/backend.tf).

> 💡 Backend blocks are read during `init`, before variables exist, so the name is written directly in the file. It isn't a secret.

### Step 3: Configure GitHub (for the `plan` job)

Add the secrets and variables from the [CI/CD table](#️-cicd) under **Settings → Secrets and variables → Actions**. Use the `client_id` and `tenant_id` outputs from Step 1.

### Step 4: Deploy the lab

```powershell
cd ..\terraform
```

```powershell
Copy-Item terraform.tfvars.example terraform.tfvars
```

Fill in `terraform.tfvars` with your subscription ID, your **current** public IP, and your SSH public key. Then:

```powershell
terraform init
```

```powershell
terraform plan
```

```powershell
terraform apply
```

Expected plan: **22 to add**. The VM is the main cost, so destroy everything when you finish (Step 6).

### Step 5: Prove the controls work

Run these from the **repo root**. The scripts read resource names from `terraform output`.

```powershell
cd ..
```

```powershell
.\scripts\validate-config.ps1
```

```powershell
.\scripts\test-negative.ps1
```

These two run **inside** the VM with `run-command`, so they use the VM's managed identity:

```powershell
az vm run-command invoke -g securestg-rg -n securestg-linuxvm --command-id RunShellScript --scripts "@scripts/test-blob.sh" --parameters (terraform -chdir=terraform output -raw storage_account_name)
```

```powershell
az vm run-command invoke -g securestg-rg -n securestg-linuxvm --command-id RunShellScript --scripts "@scripts/test-file.sh" --parameters (terraform -chdir=terraform output -raw storage_account_name)
```

Expected: every line says `PASS`.

### Step 6: Clean up

```powershell
terraform -chdir=terraform destroy
```

The bootstrap resources stay on purpose. `prevent_destroy` stops the state account from being deleted by accident, and it costs a few cents a month.

Confirm the lab is gone:

```powershell
az group exists -n securestg-rg
```

Expected: `false`.

---

## ☑️ Verification checklist

- [ ] `terraform plan` in CI shows the expected changes on a test PR
- [ ] `validate-config.ps1` → 5 × `PASS` (TLS 1.2, HTTPS only, shared key off, public access off, firewall `Deny`)
- [ ] `test-negative.ps1` → anonymous request **blocked**, shared-key request **blocked**
- [ ] `test-blob.sh` → blob name resolves to `10.0.2.4`, the managed identity can list blobs (`200`)
- [ ] `test-file.sh` → the managed identity can list the file share (`200`)
- [ ] Portal: `privatecont` shows an immutability policy, the account shows versioning + soft delete, and the lifecycle rule `autocleanup` exists
- [ ] After `destroy`: `securestg-rg` is gone and `securestg-tfstate-rg` is still there

---

## 🛠️ Troubleshooting

These are real errors from building this project.

| Error / symptom | Cause | Fix |
|---|---|---|
| `403 AuthorizationFailure` from the laptop | Home public IP changed, so the firewall blocks it | Update `my_public_ip` (and the `MY_PUBLIC_IP` secret), apply again |
| `403 AuthorizationPermissionMismatch` | Signed in, but no data-plane RBAC role (Owner/Contributor are management plane only) | Assign a Storage Blob/File Data role, then wait a few minutes for it to apply |
| Test passes, then fails minutes later (or the other way round) | RBAC changes take minutes to take effect | Wait and test again before trusting the result |
| `KeyBasedAuthenticationNotPermitted` when using `az storage` | Shared keys are off (this is intended) | Add `--auth-mode login` |
| `MissingRequiredHeader` on the file share | Azure Files with OAuth needs an extra header | Send `x-ms-file-request-intent: backup` |
| VM size quota error (409) | New subscriptions often have 0 quota for some VM families | `az vm list-usage`, then choose a size with quota (`Standard_D2as_v4` here) |
| Storage account name rejected | 3–24 characters, lowercase letters and numbers only, no hyphens | `${var.prefix}${random_string.suffix.result}` |
| `expected min_tls_version to be one of ["TLS1_2"]` | azurerm 5.x only allows TLS 1.2 | Keep `TLS1_2` |
| `AADSTS700213: No matching federated identity record` | The OIDC subject doesn't match. GitHub now uses an ID-based subject | Copy the exact subject from the error into the federated credential |
| `state blob is already locked`, empty lock ID | A run stopped between taking the lease and writing the lock info | Make sure no run is active, then `az storage blob lease break ... --auth-mode login` |
| `destroy` fails on the container | Blobs in `privatecont` are under the 1-day WORM retention | Wait for the retention to expire (keep the container empty in the lab) |

---

## ⚠️ Known gaps and next improvements

These are honest limits of a lab, and what a production version would add:

1. **Public IP rule for the admin.** Admin access goes through the firewall from a home IP. *Next:* remove it and manage the account only from inside the VNet (Azure Bastion or VPN), and add a private endpoint for the **file** service too.
2. **Manual apply.** CI plans but doesn't deploy. *Next:* an `apply` job on merge to `main`, behind a GitHub environment with a required reviewer, plus **branch protection** that requires CI to pass before merging.
3. **No access logs.** *Next:* send storage diagnostic logs to Log Analytics and alert on unusual access (`CKV2_AZURE_21`).
4. **Microsoft-managed keys.** *Next:* customer-managed keys in Azure Key Vault (`CKV2_AZURE_1`).
5. **State account is reachable from the internet** (protected by identity only). *Next:* self-hosted or VNet-injected runners, so the state account can sit behind a private endpoint too.
6. **Lab-only settings.** The immutability policy is **unlocked**, retention is 1 day, and replication is LRS. *Next:* a locked policy with the real retention period, and GRS/GZRS replication.

---

## 💰 Cost note

The Linux VM (`Standard_D2as_v4`) is the main cost while the lab runs. Storage costs cents, Entra objects and RBAC are free, and GitHub Actions is free for public repos. Run `terraform destroy` at the end of every session.

---

## 💡 Key takeaways

- **Most breaches are configuration mistakes.** Turning off public access and shared keys removes the two most common ways cloud storage leaks.
- **Identity is the new perimeter, and the network is a second layer.** Every request needs a token *and* an RBAC role, and must come from an allowed network.
- **401 vs. 403 tells you which layer failed.** 401 means "who are you?", 403 means "I know who you are, but no". A firewall block and a missing role are both 403, but with different error codes, so read the code.
- **Test behavior, not just settings.** A setting can say "disabled", but only a blocked request proves it.
- **No secrets anywhere.** The managed identity (VM) and OIDC (CI) use the same idea: short-lived tokens instead of stored passwords.
- **Scanners help, and they can be wrong.** Fix what's real, and write down *why* you skip anything else.
- **State is sensitive.** It holds IDs, IPs and settings in plain text, so the state store gets the same hardening as the data.

Full stage-by-stage notes, mistakes and break-fix challenges: [docs/learning-notes.md](docs/learning-notes.md)

---

**Author:** Elias Valencia · **Project:** Azure Secure Storage
