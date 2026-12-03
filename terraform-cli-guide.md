
# `terraform fmt`

Formats all Terraform files in the working directory to align with HCL's canonical formatting style.

# `terraform init`

The first command you run in a new Terraform project, to set up your working directory.

What it does:

- Prepares environment to run other Terraform commands (see below)
- Downloads the required providers AND modules used in Terraform config files
- Backend management:
  - Creates a state file
  - Creates a lock file
    > To record what provider versions were downloaded, exactly.

When to run:

- Start of the project
- When you change (add/remove/update) your providers/modules
- When you want to change the backend settings (e.g. where to store state)

> `terraform init` does what it needs but does not touch what is already set up and unchanged.

About lock file: every time you run `terraform init`, it:

- Creates/updates the lock file `.terraform.lock.hcl` in your working directory
  > **NOTE**: Even Terraform config (`.tf`) files are in the working directory.
  - This file locks dependency versions for consistency across your environment
    > "Environment" here refers to a separate working environment (e.g. another infra setup project, another team in the same project). In other words, we can share Terraform working environments consistently.
  - You want to treat it like the rest of your config files, so you can have version control
  - Terraform manages this file automatically for you; you never need to edit it by hand
  
Terraform uses the `.terraform` directory created during `terraform init` to:

> The `.terraform` directory is ENTIRELY managed by Terraform.
>
> Treat it as a local cache that can be easily rebuilt when you need.

- Store all of the project's providers and modules
  - `.terraform/providers` - downloaded versions of your providers
    > The actual binaries Terraform uses.
  - `.terraform/modules` - downloaded versions of your modules
- STORAGE IS LOCAL TO THE WORKING ENVIRONMENT!!!
- Don't commit this to version control, as:
  - It creates easily recreatable files
  - It can get large
  - It contains platform-specific binaries
    > E.g.: Linux-specific, not usable for Windows working environment.
- Deleting it is of no functional consequence: use `terraform init` to recreate it!!!
  > Useful for troubleshooting, huh?

---

`terraform init -upgrade` is what upgrades local provider and module versions to their latest.
