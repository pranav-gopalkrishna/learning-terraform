# Learning Terraform
Learning HashiCorp Terraform.

---

It isn't about a tool. It is about IaC as a paradigm and discipline.

> IaC = Infrastructure as Code

HWAAGH!

---

Why you'd fail:

- Passive reading without hands-on practice
- No accountability or timeline
- Studying everything equally instead of focusing on gaps
- Never actually booking the exact (LOL)
- Memorising practice exams

How to succeed (not guaranteed):

- Choose study path based on experience
  - Noob?
  - Regular user?
  - Experienced practitioner?
- Book exam NOW (LOL, not a bad idea though)
- Focus on weak areas
- 70% hands-on practice, 30% theory
- Structure weekly schedule as per exam date

---

# Terraform and who needs it
It is a DECLARATIVE tool that focuses on describing WHAT is required (what resources, relationships between resources, etc.) rather than describing the process needed to create what is required. It is based on HCL (HashiCorp Configuration Language), which aims to strike a balance between human readability and machine efficiency.

> **KEY POINT**: HCL is the scripting language, Terraform is the IaC tool that uses HCL.

- CODIFY your infrastructure
  - Test your infrastructure as you would application code
    - Version control
    - Code reviews
    - Documentation
    - Collaboration
- STANDARDISE workflows
  - Reuse code
    - You can also reuse Terraform code
    - This can be done through modules and variables
    > Single tested codebase while deploying the different configurations we need.
    > 
    > Like a proven recipe that can customised to your needs and requirements.
- PLATFORM AGNOSTIC!!!

> PREVENT CONFIG DRIFT!

Benefits:

- Version control and auditability
- Automation and efficiency
- Scalability and flexibility
- Collaboration
- Consistency and repeatability
- PLATFORM AGNOSTIC!!!
  > VERY valuable in a multi-cloud environment!

HOOGH! HAAGH!

While Terraform does all this, it is up to you to understand:

- What resources are needed for your target platform
- How they work together once they are deployed

# Basics of HCL
> HashiCorp Configuration Language

- Declarative language
  > Define the desired end state, not the steps needed to reach it.
- Human readable and easy to write
- Terraform's primary interface

---

Code is organised into blocks:

- Blocks are like programmatic containers that group related config items together
- Comments can also be added prefixed by `#` or `//`
- Multi-line comments can also be added, using `/*` and `*/`
- Each block has a type and a label
- Data blocks used to retrieve data about existing resources
  > These can have zero or more parameters.
- Resource blocks define the intrastructure we want to create
  - Resources are defined using a resource type and a name
  - Resource types not user-defined, but are provided by a provider (TO BE DISCUSSED)
  - Blocks are referenced elsewhere via `<resource_type>.<resource_name>`
    > `<resource_type>.<resource_name>` combos should be unique.

Attributes:

- Set values and configs in your code

File extensions:

- All config code should be placed in files with a `.tf` extension:
  > This is the main type of file Terraform will be looking for.
- Variable definitions go in files with a `.tfvar` extension
- We can split code across multiple files for better organisation
  > Terraform does not care how code is split across files, but we humans do.

Style guide:

> Writing in a consistent style makes code easier to read and maintain.

- Naming convention: snake-case
- 2 spaces to nest items (not tab or 4 spaces)
- Alignment of equal signs in consecutive lines
  > Makes code easier to scan.
- Use empty lines to separate:
  - Blocks
  - Groups of arguments in a block

# Resource referencing
Resource referencing allows you to connect resource within your config.

-> Makes it easy to:

- Share data between resources
- Build dependencies

---

Resource referencing allows for:

- Dynamic config
  > We want to rarely, if every, hardcode values that might change.
- Automatic dependency mapping
  > Terraform automatically infers the order of resource creation based on references.
- Terraform recognising how other resources are impacted with new changes

To enable resource referencing, we need to have unique resource identifiers!!!

Note that:

- Dependencies can also be for data Terraform needs to gather
  > What is the availability zone of the subnet in which to deploy cluster?
- For this, we can use resource reference to:
  - Gather info from the relevant data block
  - Inside the resource block, we can refer to info from the data block

# Enhancing code quality
Properly formatted code increases readability and reduces errors.

- Linters or extensions in your preferred IDE
- Built-in tools like `terraform fmt`

# Core Terraform components
**Terraform Core**:

- CLI tool that provisions and manages infra resources
  > As defined in Terraform config files.
- Host program that launches providers as separate child processes
  > Talks to them over gRPC and controls their lifecycle.

**Providers**:

- Extends the functionality of Terraform for specific platforms
  > E.g.: Public cloud providers, SaaS offers, etc.
- Plugins, not libraries: standalone binaries that Terraform Core launches
  > You never import or call them from your own code.
- Wrap a platform's API behind a standard interface
  > Resource and data source schemas, with create, read, update and delete operations.
- Declared with a version constraint in `required_providers`
  > Installed by `terraform init`, and the exact version is locked in `.terraform.lock.hcl`.

More on providers:

- Providers give Terraform the necessary instructions to communicate with certain platforms
- Providers are what are responsible for talking to the API for their respective platforms

> **NOTE**:
> 
> - Providers are what give Terraform its versatility.
> - Providers can also offer local utilities, not just platform integrations
>   > E.g.: `random` (unique names/IDs), `tls` (keys and certs), `external`, `time`.
>   
>   > These are not tied to a specific platform!
>   >
>   > **Reference**: [Major Release for All HashiCorp Terraform Utility Providers, **www.hashicorp.com/en/blog/major-release-for-all-hashicorp-terraform-utility-providers**](https://www.hashicorp.com/en/blog/major-release-for-all-hashicorp-terraform-utility-providers)

**Resource**:

- Represent the actual infra components you want to deploy/manage with Terraform
  > VMs, VPCs, subnets, clusters, databases, IAM roles, repositories, etc.

**State**:

- How Terraform keeps track of what exists in the real world vs. the config files
  > Maps desired config with IRL config.
- It is what Terraform tracks what has been created and changes
- Ensures infra is in sync with code
- You cannot use Terraform without state

> State acts as a source of truth for your real infra.

**Modules**:

- Reusable and shareable blocks of code
- Can be called over and over
- Allow packaging and reusing common infra patterns

# Terraform editions
**Terraform Community**:

- Free
- CLI-based

**HCP Terraform** (SaaS platform) (used to be called Terraform Cloud):

> HCP = HashiCorp Cloud Platform

- Additional features:
  - Remote state management
  - Prior registry for sharing modules
  - Policy as code capabilities

**Terraform Entreprise**:

- Self-hosted managed version
- Typically use larger organisations that need complete control over environment
- Additional offerings:
  - RBAC
  - Audit logging
  - Private networking

---

> **Exam notes**:
>
> - Associate 004 exam revolves around Terraform Community and HCP Terraform
> - No questions expected for Terraform Entreprise

# Terraform vs. other tools
- Terraform is platform agnostic
  > Unlike platform-specific IaC tools like AWS CloudFormation, Azure Bicep.
  > 
  > Pulumi is an IaC tool that is platform agnostic but not as popular as Terraform.
- It is not a config management tool, which focus on post-deployment tasks:
  - Installing packages
  - Managing files
  - Automating routine tasks
  - Orchestrating multi-step tasks
  > These tools can be used WITH Terraform, though (complementary).
  > 
  > E.g.: Ansible, Chef, Puppet.
  > 
  > Terraform creates and manages infra, these tools manage what runs on the infra.

# Terraform general info
- Terraform is smart enough not to display secrets in plaintext in any outputs
- Terraform state only manages resources config'd using Terraform
  > Separate manually-created resources are NOT MANAGED by Terraform, because they were never added to the state file to begin with. E.g.: If resource A was config'd previously in Terraform then removed from the config, Terraform manages its deletion, because it was added to the state file before. But if resource A was not config'd ever in Terraform, Terraform does not concern itself with its lifecycle, because it is not present the state file.

# Terraform workflow
Official pattern:

- Write
  > Describe what infra you want, in your Terraform config files.
- Plan
  > Terraform compares your config to what actually exists and shows what is going to change. In other words, it is a dry run, i.e. preview your changes before actually applying them.
- Apply
  > Terraform now implements changes in infra as per your configs. Note, as discussed in resource referencing, that Terraform is able to sequence resource creation/change as per automatic dependency map created based on resource references.

But in practice, there is an extra step before you can plan or apply anything:

- Write
- INITIALISE
  > Before Terraform can do anything with your configs, it must download the required providers. You can run `terraform init` once per project (when you start); it is going to read your config, and identify what you need and download it. It is more of a setup step, but it is required.
- Plan
- Apply

## Write
"Developing config"

=> Create one or more Terraform config files to describe your infra's desired state.

> **NOTE**: Terraform configs are iterative; you can build and refine your configs iteratively. You don't have to get everything up or right the first time around. Terraform is built for evolving infra, not a one-time done and dusted infra setup.

Desired state =>

- Resources (infra components)
- Properties for the resources

> Terraform ensures real-world infra matches the described desired state.

## Initialise (not part of the official workflow)
[`terraform init`, `terraform-cli-guide.md`](./terraform-cli-guide.md#terraform-init)

## Plan
Gives clear preview of what is going to happen before you accept and execute. Specifically, it shows the changes Terraform will make to match the IRL infra state to the desired config. It is a dry run that allows you to verify and validate changes before applying them to the IRL infra; nothing gets modified, only previewed.

- `+` => Resource creation
- `~` => Resource update (in-place)
- `-` => Resource deletion
- `-/+` => Destroy then create a replacement

> **NOTE**:
> 
> - Terraform plan is NOT a required step; you can move to Terraform apply directly
> - Terraform plan is the first time Terraform actually reaches out to your cloud provider(s) API(s)
>   > Assuming you run Terraform plan before Terraform apply.
> - Terraform apply is not guaranteed to follow the same actions as Terraform plan... <br> ... *unless you use `terraform plan -out=...` to save the plan*
> - Terraform is smart enough not to display secrets in plaintext in any outputs

Steps performed in Terraform plan:

- Check the current state of the IRL infra
  > Reaching out through your cloud provider(s) API(s).
  > 
  > "Refreshing state...*

Saving a Terraform plan:

- Using the `-out=<output-plan-file>` flag
  > `<output-plan-file>` must have a `.tfplan` extension.
- The exact actions taken in the plan will be executed
- This enables review and approval workflows
  > Also apply it later with confidence.
- To apply saved plan: `terraform apply <output-plan-file>`

# **KEY CONCEPT**: Resource graph
Terraform automatically builds a resource graph (a dependency graph) from your config to determine in which order to create, update, or destroy resources. This ties to ["Resource referencing"](#resource-referencing); resource graph is built using resource references (when one resource references attributes from another resource, Terraform automatically creates a dependency). Key points here:

- Resource order in your `.tf` files does not matter
- Resource graph is how Terraform achieves parallel execution
- Foundation for understanding resource dependencies
  > TO BE DISCUSSED LATER.

> **KEY CONCEPT: Dependency types in Terraform**:
>
> - Implicit (automatic): Based on resource referencing
> - Explicit (manual): Based on explicit reference (using `depends_on`)
>   > Useful when a dependency is not detectable form resource references alone.
>   > 
>   > E.g.: If one VM (e.g. for a web server) depends on an app (e.g. a database) from another VM.

- Terraform processes its resource graph parallely
  > Parallely executes whatever process nodes' dependencies are satisfied.
- Terraform by default can manage 10 processes parallely
  > This can be modified using the `-parallelism=...` flag in `terraform apply`. This is useful for API rate limiting issues and debugging/troubleshooting.

## Apply
The execution phase of the workflow.

> **NOTE**: By default, `terraform apply` runs a plan first. Also by default, it will prompt you to proceed with the proposed changes. This is bypassed if we pass a saved plan to `terraform apply`, e.g. like `terraform apply myplan.tfplan`.

Key points:

- State locking
  > Terraform apply locks your state file to prevent concurrent modifications.
- Incremental state updates
  > State file is updated after each resource is sucessfully created/modified/destroyed.
  > 
  > => You can resume a partial apply from where it left off.
- No automatic rollback
  > If a resource fails during apply, Terraform does not roll back previous successful resources.
- Respects resource dependencies

Ways to run Terraform apply:

- Standard `terraform apply`
  - Runs a plan
  - Prompts user to confirm plan
- `terraform apply myplan.tfplan`
  - Skips planning and approval
  - Goes straight to apply
- `terraform apply -auto-approve`
  - Runs a plan
  - Auto-approves the plan (only shows it, does not prompt confirmation)

The `-input=false` flag:

- Prevents any prompts from hanging Terraform apply
- Useful for automation/CI/CD pipelines

Best practices:

- Before apply:
  - Always check the plan
  - Ensure you are in the right directory
  - Test in non-production
- During apply
  - Watch for unexpected changes
  - Be patient with large applies
- After apply:
  - Verify the changes
  - Commit your config
  - Document significant changes
    > In commit message, ideally.

> **NOTE**: Terraform apply also creates/updates the mapping between resource config blocks and IRL resources.

# Destroying resources
- The default `terraform destroy` destroys all infra managed by Terraform
  > - It by default prompts the user to confirm + shows destruction plan
  > - Destruction happens as per resource graph, but in reverse order as apply
  >   > Thus, it prevents dependency errors during resource deletion.
  > - Thereby clears the state file
- `terraform destroy -target=<resource-name>` destroys a targeted resource
  > - But if it is still in config files, next Terraform apply will try to recreate it
  > - Note, however, that `terraform destroy` DOES remove this resource from the state file
- Deleting/commenting out the resource blocks in config files <br> -> Destroys those specific resources when `terraform apply` is run

> **NOTE**:
> 
> - Once a resource is destroyed, Terraform removes it from its state file
>   > Hence no longer manages it.
> - Destroy operations are irreversible (unless you/cloud providers have backup mechansim)

# Terraform validate
What it does:

- Checks syntax
- Checks code structure (e.g. whether blocks are properly organised)
- Checks if resource references and variable usage are correct

What it does not do:

- Check whether your config will deploy
- Communicate with providers

> **KEY POINT**: Validate sits right after initialising. YOU MUST initialise the Terraform, because Terraform must have your schemas (info about what attributes are required for each resource type, what data types they should be, etc.) in order to validate, and Terraform initialisation sets up your working directory and downloads the providers and modules along with their schemas.