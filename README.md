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

## Initialise
[`terraform init`, `terraform-cli-guide.md`](./terraform-cli-guide.md#terraform-init)