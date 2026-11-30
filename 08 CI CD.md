# 1. Azure CI/CD Architecture

```mermaid
flowchart TB
    subgraph CI ["CI"]
        direction TB
        GIT["GIT / DevOps"] --> LIVE["ADF LIVE MODE"]
        LIVE --> ARM_DEV["ARM Template<br/>(Code behind ADF)"]
        GIT --> MAIN["main"]

        MAIN --> RAHUL["(Commits 1)"]
        MAIN --> SAHIL["(Commits 2)"]

        RAHUL --> MAIN_M["main<br/>(Merged)"]
        SAHIL --> MAIN_M

        MAIN_M --> PUB(["Publish"])
        PUB -.->|Changes| LIVE
    end

    PUB --> ARM["ARM Template<br/>(IaC)"]

    subgraph CD ["CD"]
        direction TB
        QA["ADF QA"] -->|approval| PROD["ADF PROD"]
    end

    ARM --> QA
```

## 1.1 The Core Problem: Why Do We Need Git in ADF?
* In real-world industry projects, **5 to 20+ developers** often work on the same Azure Data Factory (ADF) simultaneously.
* Without version control, if multiple developers edit the same pipeline or create unsaved pipelines directly in ADF, it causes **conflicts**, overwrites, and broken workflows.
* **Solution:** Connect Azure Data Factory to **Git** (via **Azure DevOps**) to enable version control and isolated development.

## 1.2 Key Version Control Terms
* **Git:** A Version Control System (VCS) software that tracks code changes, lets you revert to previous versions, and allows multiple developers to work in parallel without conflicts.
* **Repository (Repo):** The centralized storage location where all project code is stored. It acts as the **Source of Truth**.
* **Azure DevOps (ADO) vs. GitHub:**
  * Both are Git-based platforms with free tiers.
  * In real-world Azure projects, **Azure DevOps** is the industry standard (used in ~99% of Azure ecosystems) because it integrates natively with Azure services.
* **Branch:** An isolated copy of the codebase. Changes made in one branch do not affect other branches, ensuring **isolation** and zero conflicts between developers.
* **Commit:** Saving your work/changes to your branch in the repository.
* **Merge:** Combining completed, tested changes from a developer's branch back into the main branch.

## 1.3 ADF Modes & Branching Strategy
Even though ADF uses a drag-and-drop UI, everything you build is stored as **code behind the scenes**. Connecting ADF to Git introduces a structured workflow:

| Term | Definition & Role |
| :--- | :--- |
| **ADF Live Mode** | The actual live Data Factory instance that executes pipelines. Once Git is enabled, developers **never** make direct edits here. |
| **Main Branch** | Formerly called `master`. The **Source of Truth** branch in Git that mirrors ADF's code. Developers **never** edit `main` directly. |
| **Feature Branch** | A dedicated, isolated branch created *from* `main` (e.g., `feature_sahil`, `feature_rahul`) where a developer builds pipelines, adds triggers, and makes commits. |

**Standard Developer Flow:**
1. Create a **Feature Branch** from `main`.
2. Build pipelines/triggers and **commit** changes in your isolated branch.
3. **Merge** your feature branch back into `main` (the feature branch can then be deleted).

## 1.4 Publishing & Continuous Integration (CI)
* Merging code into `main` does **not** automatically update ADF Live Mode.
* **Publish Button:** Clicked **only from the `main` branch** (typically by a senior developer) once development is ready.
* **Two actions happen when you click Publish:**
  1. Changes are pushed **immediately to Dev ADF Live Mode**.
  2. **ARM Templates** are automatically generated.
* **Continuous Integration (CI):** The complete workflow of developers building in feature branches, merging into `main`, and publishing/generating ARM templates in the Dev environment.
* *Note:* Manual publishing is still used in ~50% of industry setups, though modern teams automate ARM template generation using CI YAML pipelines.

## 1.5 ARM Templates & Infrastructure as Code (IaC)
* **ARM Template (Azure Resource Manager Template):** The JSON code representation of everything built in the ADF UI (pipelines, datasets, linked services, triggers).
* **Infrastructure as Code (IaC):** The practice of representing your entire cloud infrastructure (e.g., your Dev ADF) as code so it can be reliably and repeatedly deployed to other environments.

## 1.6 Continuous Delivery (CD), Testing & Approval Gates
* **Continuous Delivery (CD):** Taking the generated ARM templates from Dev and deploying them to higher environments (**QA** and **Prod**).
* **QA Environment & UAT:**
  * ARM templates are deployed to **QA ADF**.
  * Instead of unit testing the templates here, QA teams and business users perform **UAT (User Acceptance/Approval Testing)** to verify the data and business test cases.
* **Approval Gate (Before Prod):**
  * Code is **never** deployed directly to Production without verification.
  * An **Approval Gate** pauses the CD pipeline until QA/business users verify the data and explicitly approve the release to **Prod ADF**.

# 2. Azure Data Factory, Data Lake, & Key Vaults

## 2.1 Resource Groups & Multi-Environment Setup
* **Resource Group:** A logical container (like a folder or directory) in Azure used to group and manage related resources for a project.
* **Industry Standard Practice:** Create **three separate Resource Groups** to isolate environments:
  1. `adf-cicd-dev` (Development)
  2. `adf-cicd-qa` (Quality Assurance / Testing)
  3. `adf-cicd-prod` (Production)

## 2.2 Core Azure Resources (Created in Dev)

| Resource | Naming Example | Purpose & Key Settings |
| :--- | :--- | :--- |
| **Azure Data Factory (V2)** | `adf-dev` | Orchestrates data pipelines. **Skip Git configuration** during creation (we configure it later). |
| **Azure Data Lake Storage Gen2** | `storagedev` | Stores raw/processed data. Choose **LRS** (Locally Redundant Storage) and **MUST enable `Hierarchical namespace`** under the *Advanced* tab (otherwise it is just Blob Storage, not a Data Lake). Create a `raw` container inside it. |
| **Azure Key Vault** | `key-dev` | Securely stores secrets, passwords, and sensitive credentials so they are **never hardcoded** in pipelines. |

> **Tip (Naming Convention):** In real-world projects, always include the **service**, **project/domain/org name**, and **environment** (e.g., `adf-<project>-dev`).

## 2.3 Access Control (IAM) & Managed Identities
* **The Problem:** ADF, Data Lake, and Key Vault are separate, protected Azure resources. By default, ADF **cannot** read from or write to Data Lake or Key Vault.
* **Access Control (IAM / RBAC):** Role-Based Access Control permissions that allow one resource (or user) to access another.
* **Authentication Options:** Access Keys, Service Principal, or **Managed Identity**.
* **System-Assigned Managed Identity (Recommended by Azure):**
  * Automatically created by Azure whenever you create a resource (like ADF) and linked to its lifecycle.
  * Has a unique **Object ID** (found under ADF → **Settings → Managed identities**).
  * Always prefer **System-Assigned** over **User-Assigned** managed identities for ADF.

```mermaid
flowchart LR
    ADF["Azure Data Factory<br/>(adf-dev)<br/>+ System-Assigned Managed Identity"]
    ADLS["Azure Data Lake Gen2<br/>(storagedev)<br/>Container: raw"]
    KV["Azure Key Vault<br/>(key-dev)"]

    ADF -->|"RBAC: Storage Blob Data Contributor"| ADLS
    ADF -->|"Vault Access Policy / IAM"| KV
```
## 2.4 Configuring Permissions Step-by-Step

### A. Allow ADF to Access Data Lake (ADLS Gen2)
1. Open the Storage Account (`storagedev`) → **Access Control (IAM)** → **+ Add** → **Add role assignment**.
2. Select Role: **`Storage Blob Data Contributor`**.
3. Assign access to: **Managed identity** → **+ Select members** → Category: **Data Factory** → select `adf-dev`.
4. Click **Review + assign**.

### B. Configure Azure Key Vault Access
Key Vault is "double secured"—even the user who created it gets an RBAC error (`operation is not allowed by RBAC`) when trying to create secrets.
1. **Grant yourself access to create secrets:**
   * Go to Key Vault → **Access Control (IAM)** → **Add role assignment**.
   * Select Role: **`Key Vault Administrator`** → assign it to your own user account.
2. **Switch Access Configuration:**
   * Go to Key Vault → **Settings → Access configuration**.
   * Change from *Azure role-based access control* to **`Vault access policy`** and click **Apply** (this allows ADF Web Activities to make API calls to Key Vault).

## 2.5 Viewing ARM Templates in Azure & ADF Studio
* **In Azure Portal:** After deploying any resource, go to **Deployments → Template** to see the underlying **ARM Template (JSON)** that Azure used to create it.
* **In ADF Studio:** Launch Studio → **Manage → ARM template → Export ARM template**.
  * This downloads JSON files representing your ADF resources (linked services, pipelines, datasets, triggers)—not UI HTML, just the **Infrastructure as Code (IaC)** definitions.

# 3. Azure DevOps Setup

## 3.1 Accessing Azure DevOps (ADO)
* **Best Practice:** Always access and create your Azure DevOps account **directly from your Azure Portal** (search `Azure DevOps` in the Azure Portal search bar) using the **exact same email ID** (root user) as your Azure subscription.
* This keeps your Azure DevOps workspace automatically linked to your Azure Portal resources.

## 3.2 Organization & Default Directory (Critical Step)
* **Organization:** The top-level container in Azure DevOps that holds all your projects, repositories, and pipelines.
* **Default Directory vs. Microsoft Account:**
  * On the left-hand side of the Azure DevOps setup page, there is a directory dropdown that defaults to **Microsoft Account**.
  * You **MUST switch it to `Default Directory`** before clicking **Create new organization** (because `Default Directory` is the directory linked to your Azure Portal account).
* **Common Gotcha:** If you log in the next day and your organization seems to have disappeared (showing *Create new organization* instead), check the left dropdown—it likely switched back to `Microsoft Account`. Switch it back to `Default Directory` to see your organization.
* **How to Fix if You Created It Under the Wrong Directory:**
  1. Go to **Organization settings** (bottom-left).
  2. Click **Microsoft Entra**.
  3. Click **Disconnect directory**, then reconnect it to **`Default Directory`**.

## 3.3 Creating a Project & Key ADO Sections
1. Inside your Organization, click **+ New project**.
2. Enter a project name (e.g., `adf-cicd`).
3. Expand **Advanced**:
   * **Version control:** `Git`
   * **Work item process:** `Agile` (or `Basic`)
4. Click **Create**.

### Key Sections for Data Engineers
While Azure DevOps also has project-management boards (similar to Jira), Data Engineers primarily work in **two core areas**:

| Section | Sub-Areas Used | Purpose |
| :--- | :--- | :--- |
| **Repos** | Files, Branches, Pull Requests | Stores ADF code, YAML files, and manages Git branching. |
| **Pipelines** | **Pipelines**, **Environments**, **Library** | **Pipelines:** Runs YAML CI/CD workflows.<br>**Environments:** Manages Prod approval gates.<br>**Library:** Stores Variable Groups (environment variables). |

> **Why "Releases" Is Hidden / Not Used:** Classic **Release Pipelines** (along with Task Groups and Deployment Groups) are legacy/outdated and turned off by default in newer ADO projects. Microsoft and the industry now standardize on **YAML-based pipelines** because they are easier to version-control and maintain long-term.

## 3.4 Creating a Git Repository
* Creating a project automatically creates a default repo with the same name, but you can create a dedicated repo for your ADF project:
  1. Go to **Repos** → click the repository dropdown at the top → **+ New repository**.
  2. Name it (e.g., `adf_cicd_repo`).
  3. Keep **Add a README** checked (ensures the repository has at least one initial commit).
  4. Click **Create**.
* **Default Branch:** Under **Repos → Branches**, Azure DevOps automatically creates the **`main`** branch.

```mermaid
flowchart LR
    DIR["Default Directory<br/>(Linked to Azure Portal)"] --> ORG["ADO Organization"]
    ORG --> PROJ["Project<br/>(adf-cicd)"]
    PROJ --> REPO["Repos<br/>(adf_cicd_repo -> main branch)"]
    PROJ --> PIPE["Pipelines<br/>(Pipelines / Environments / Library)"]
```
# 4. Configure Git With Azure Data Factory

## 4.1 Before vs. After Connecting Git
* **Before Git:** The top-left dropdown in ADF Studio only shows **`Data Factory`** (no branches, no Live Mode separation).
* **After Git:** ADF Studio syncs with your Azure DevOps repo and unlocks **`main`**, **Feature Branches**, **`adf_publish`**, and **`Data Factory (Live Mode)`**.

## 4.2 Connecting ADF to Azure DevOps Git
1. Open **ADF Studio** → **Manage** (toolbox icon) → **Git configuration** → **Configure**.
2. **Repository type:** Select **Azure DevOps Git** → **Continue**.
3. Select your **Azure Active Directory** (Default Directory is auto-fetched), **Organization name**, **Project name**, and **Repository name** (`adf_cicd_repo`).
4. Configure the key repository properties:

| Property | Value / Setting | Explanation |
| :--- | :--- | :--- |
| **Collaboration branch** | `main` | The primary branch where all developers merge their completed work. |
| **Publish branch** | `adf_publish` *(default)* | A special branch **managed by Azure** (developers have zero direct edit access). Whenever you click **Publish**, ADF automatically stores the generated ARM template artifacts here. |
| **Import existing resources** | Checked *(if needed)* | Best practice is to configure Git *before* building pipelines. If you already built resources in ADF beforehand, checking this box imports them into the Git repo automatically. |

5. Click **Apply**.

> **Important Note on `adf_publish`:** Even though `adf_publish` appears in the ADF dropdown (greyed out), it will **not** appear in Azure DevOps → **Repos → Branches** yet. Azure creates it automatically the **first time you click Publish**.

## 4.3 Protecting the `main` Branch (Branch Policy)
* By default, developers *can* edit `main` directly—which defeats the purpose of isolated development.
* **Branch Policy:** A rule in Azure DevOps that locks `main` so no one can push changes directly; all changes must go through a **Pull Request (PR)** and review.

**How to Enable Branch Policy in ADO:**
1. Go to **Azure DevOps → Repos → Branches**.
2. Click the three dots (`...`) next to **`main`** → **Branch policies**.
3. Toggle ON **Require a minimum number of reviewers** → set to **`1`**.
4. Check **Allow requestors to approve their own changes** *(only for solo practice/learning; disabled in real team projects)*.

## 4.4 Creating a Feature Branch from ADF Studio
Once Git is connected, developers don't even need to leave ADF Studio to create branches:
1. In ADF Studio, click the top-left branch dropdown (`main`) → **+ New branch**.
2. Enter a branch name (e.g., `feat_ansh`), base it on `main`, and click **Create**.
3. All pipelines, datasets, and triggers built in the **Author** tab now live strictly inside `feat_ansh` without affecting `main` or other developers.

### Verifying the Sync in Azure DevOps
* **Repos → Branches:** `feat_ansh` appears automatically because ADF is live-synced with ADO.
* **Repos → Files:** You will see a `factory/` folder containing a JSON file for your Data Factory (storing metadata like region/location and system-assigned managed identity).

```mermaid
flowchart LR
    ADO["Azure DevOps Repo<br/>(adf_cicd_repo)"] <-->|"Git Configuration"| ADF["ADF Studio"]
    ADO --> MAIN["main<br/>(Protected by Branch Policy)"]
    MAIN -->|"Create New Branch"| FEAT["feat_ansh<br/>(Isolated Dev Work)"]
    ADF -.->|"Created on First Publish"| PUB["adf_publish<br/>(Azure-Managed)"]
```
# 5. Azure Data Factory Ingestion Pipeline

## 5.1 Scenario & Data Source
* **Goal:** Build a production-style, **dynamic** ingestion pipeline in our feature branch (`feat_aps`) that pulls multiple CSV files (`bookings.csv` and `passengers.csv`) from an HTTP API and lands them into Azure Data Lake Gen2 (`raw` container).
* **Public API (via GitHub):** A separate GitHub repository is used purely as a free public HTTP API to host the CSV files (simulating a real-world API like Oracle or a hosted server). *Do not confuse this with our Azure DevOps Git repo.*

## 5.2 Linked Services (Connections)
A **Linked Service** defines the connection string and authentication needed for ADF to connect to an external data store or service.

| Linked Service | Type | Key Configuration & Best Practice |
| :--- | :--- | :--- |
| **`ls_adls`** | Azure Data Lake Storage Gen2 | Points to `storageanshdev`. **MUST use `System-assigned managed identity`** (critical for smooth CI/CD deployments across environments). |
| **`ls_http`** | HTTP | **Base URL:** `https://raw.githubusercontent.com` (the `Raw` file URL up to `.com`). **Authentication:** `Anonymous` (public API). |
| **`ls_keyvault`** | Azure Key Vault | Points to `key-ansh-dev` using **`System-assigned managed identity`**. Created even for a public API to simulate real-world production setups where passwords/secrets are never hardcoded and Key Vault linked services must be deployed via CI/CD. |

## 5.3 Pipeline Parameters vs. External Parameter File
Production pipelines should be **dynamic** (not hardcoded/static). There are two types of parameters used here:

### A. Pipeline-Scoped Parameters (Runtime Flags)
* Defined directly on the pipeline canvas (e.g., `backfill_flag = no`, `incremental_flag = no`).
* **Purpose:** Used for **on-demand runtime overrides** (e.g., backfilling late-arriving data or running a full load instead of an incremental load) without modifying or redeploying pipeline code.
* These flags stay the same across Dev, QA, and Prod.

### B. External Parameter File (`params.json` in Data Lake)
* **Why not hardcode file/URL lists in the pipeline?** In production, new tables or API URLs are added frequently. Storing them in a JSON file inside ADLS Gen2 (`parameters` container → `params.json`) lets you add/edit sources **without changing code or redeploying**.
* **Structure of `params.json`:**
```json
{
  "params": [
    {
      "source_url": "Apoorvasmr/My_azure_notes/refs/heads/main/bookings.csv",
      "sink_file": "bookings.csv"
    },
    {
      "source_url": "Apoorvasmr/My_azure_notes/refs/heads/main/passengers.csv",
      "sink_file": "passengers.csv"
    }
  ]
}
```

## 5.4 Dynamic Pipeline Architecture & Activities

```mermaid
flowchart LR
    JSON["ADLS: parameters/params.json"] --> LOOKUP["Lookup Activity<br/>(Get Parameters)"]
    LOOKUP -->|"@activity('Get Parameters').output.value[0].params"| FOREACH["ForEach Loop"]
    subgraph FOREACH ["ForEach Activity"]
        COPY["Copy Data Activity<br/>Source: @item().source_url<br/>Sink: @item().sink_file"]
    end
    COPY --> RAW["ADLS: raw/<br/>bookings.csv & passengers.csv"]
```

1. **Lookup Activity (`Get Parameters`):**
   * Reads `params.json` using a JSON dataset (`ds_parameters` linked to `ls_adls`).
   * Returns a `value` array; index `0` contains the `params` list.
2. **ForEach Activity:**
   * **Items expression:** `@activity('Get Parameters').output.value[0].params`
   * Loops through each JSON object in the `params` array.
3. **Parameterized Datasets & Copy Activity (inside ForEach):**
   * **Source Dataset (`ds_source`):** HTTP CSV dataset (`ls_http`) with a parameter **`url`** mapped to the *Relative URL*. Inside Copy Activity, pass `@item().source_url`.
   * **Sink Dataset (`ds_sink`):** ADLS Gen2 CSV dataset (`ls_adls`) pointing to the `raw` container with a parameter **`file`** mapped to the *File name* (always specify the file name to avoid ADF creating unwanted nested folders). Inside Copy Activity, pass `@item().sink_file`.
4. **Testing (Debug):**
   * Click **Debug** (prompts to confirm/override runtime flags).
   * Verify both `bookings.csv` and `passengers.csv` are written into the `raw` container in ADLS Gen2.

## 5.5 Adding a Schedule Trigger
* **Trigger:** Automates pipeline execution on a schedule (in production, pipelines run on triggers rather than manual runs).
* Created **`trigger_daily`** (Type: *Schedule*, Recurrence: *Every 1 day*).
* Leave **Start trigger on creation** unchecked—triggers remain stopped until published.

## 5.6 Merging Changes to `main` via Pull Request (PR)
* **Rule:** All development so far lives **only** in the feature branch (`feat_ansh`). `main` still has 0 pipelines. Azure **blocks publishing from feature branches**—you can only publish from `main`.
* **Pull Request (PR) Workflow in Azure DevOps:**
  1. Go to **Azure DevOps → Repos → Branches** → click **Create a pull request** on `feat_ansh` (merging `feat_ansh` → `main`).
  2. Add a title (e.g., `Merge changes into main`), assign a reviewer, and click **Create**.
  3. Reviewer clicks **Approve** → **Complete**.
  4. Choose **Fast-forward merge** (cleanest merge strategy) and click **Complete merge**.
  5. **Post-merge behavior:** Azure DevOps automatically **deletes the feature branch** after merging. Refresh ADF Studio, select the existing **`main`** branch, and your pipeline, datasets, linked services, and trigger will now be in `main`.

# 6. Generate ARM Templates Manually

## 6.1 Before Clicking Publish
* After merging your Pull Request into **`main`**, your pipeline, datasets, linked services, and trigger are now in the `main` branch.
* However, if you switch to **ADF Live Mode**, it is still **empty**—merging into `main` only updates Git, not the live Data Factory.
* **Why learn Manual Publish first?** Even though the industry is shifting toward automated CI pipelines, **~50% of real-world setups** still use the manual Publish button because it is simple and convenient for verifying changes before deployment.

## 6.2 Manual Export vs. Clicking Publish
* **Manual Export (`Manage → ARM template → Export ARM template`):** Downloads the ARM template JSON files to your **local machine** (you would then have to upload them to your Git repo manually).
* **Publish Button (from `main` branch):** Performs the **exact same export automatically** behind the scenes and pushes the files directly into the Azure-managed **`adf_publish`** branch.

### What Happens When You Click Publish?
When you click **Publish** (from `main`) → **OK**, ADF performs **two actions**:
1. **Deploys changes to Dev ADF Live Mode** (making your pipelines/triggers live in Dev).
2. **Generates ARM Templates** and automatically creates/updates the **`adf_publish`** branch in Azure DevOps.

```mermaid
flowchart LR
    MAIN["main branch<br/>(Merged Code)"] --> PUB(["Click Publish"])
    PUB -->|"1. Deploy Changes"| LIVE["Dev ADF<br/>(Live Mode)"]
    PUB -->|"2. Auto-Generate & Save"| ADFPUB["adf_publish branch<br/>(Azure-Managed)"]
    ADFPUB --> FOLDER["Folder: adf-ansh-dev/"]
    FOLDER --> F1["ARMTemplateForFactory.json<br/>(Full ADF Code)"]
    FOLDER --> F2["ARMTemplateParametersForFactory.json<br/>(Environment Parameters)"]
```

## 6.3 Inside the `adf_publish` Branch
After publishing, go to **Azure DevOps → Repos → Branches** and open the newly created **`adf_publish`** branch. Inside, you will find a folder named after your Data Factory (e.g., `adf-ansh-dev/`) containing:

| File / Folder | Purpose & Explanation |
| :--- | :--- |
| **`ARMTemplateForFactory.json`** | **Main ARM Template.** Contains the complete JSON code representation of everything built in the ADF UI (pipelines, datasets, linked services, triggers) and references parameter placeholders. |
| **`ARMTemplateParametersForFactory.json`** | **Parameters File.** Stores all environment-specific values (e.g., `factoryName`, Key Vault URL, ADLS Gen2 account URL, HTTP base URL). |
| **`linkedTemplates/`** & **`globalParameters/`** | Auxiliary folders used automatically when an ADF project grows very large (exceeding single ARM template size limits). |

## 6.4 Why the Parameters File Is the Backbone of CD
* By default, `ARMTemplateParametersForFactory.json` holds values pointing strictly to your **Dev** resources (Dev Data Factory, Dev Key Vault, Dev Data Lake).
* When deploying to **QA** or **Prod** in the CD pipeline, you **must override these parameters** so that QA and Prod Data Factories connect to their respective QA/Prod Key Vaults and Data Lakes instead of accidentally pointing back to Dev.

# 7. Automate ARM Templates with CI Pipeline (Detailed Notes)

## 7.1 Why Automate CI & What Is the npm Package?
* **The Shift:** In the traditional flow, a developer has to manually open ADF Studio and click **Publish** to generate ARM templates. In the modern industry standard, we automate this using an **Azure DevOps CI YAML Pipeline**.
* **How Microsoft Makes This Possible:** Microsoft provides and maintains an official **npm package** (Node Package Manager, built on Node.js) called **`@microsoft/azure-data-factory-utilities`**.
  * You do **not** need to know what's inside it or maintain it—Microsoft handles it.
  * It brings the ADF UI's **Validate All** and **Export ARM Template** buttons into a command-line tool that your pipeline can run automatically.
* **Warning:** This step is very error-prone if your folder paths or factory IDs are slightly off—pay close attention to root paths and spacing.

## 7.2 CI/CD Agents & Requesting a Free Parallel Job
* **What is an Agent?** *(Not an AI agent!)* When you write a declarative YAML pipeline, you still need an actual computer/virtual machine (VM) to execute those commands. That VM is called a **CI/CD Agent**.
* **Two Types of Agents:**
  1. **Microsoft-Hosted Agent (Free Tier):** Microsoft lends you a fresh, empty virtual machine (e.g., `ubuntu-latest` or `windows-latest`) from a shared pool.
     * **Critical Behavior:** The moment your job finishes, **the agent VM is destroyed/dead**. Anything created on that VM disappears unless you explicitly **publish it as an Artifact** before the job ends.
  2. **Self-Hosted Agent:** Your organization's own dedicated VM/machine.
* **Why You Must Request a Free Parallel Job:**
  * New Azure DevOps accounts start with **0 parallel jobs** by default—your pipeline will fail to run until you request one.
  * **How to request:** Search for **Azure DevOps Parallelism Request Form** and submit:
    1. Your account name & the **exact same email** as your Azure account.
    2. Your **full ADO Organization URL** (`https://dev.azure.com/<your-org>`, not just the org name).
    3. Select **Private** project.
  * **Approval:** Takes **24–48 hours** (confirmation emails sometimes land in spam, so check manually).
  * **How to verify:** Go to **Organization Settings → Parallel jobs**. Once approved, you'll see **1 parallel job (up to 1,800 minutes/month)**, which resets every month.

## 7.3 Azure YAML Pipelines: Core Architecture & Hierarchy
* **What is YAML?** (`YAML Ain't Markup Language`). It is a **declarative** format—instead of writing step-by-step programming logic (*how*), you simply declare *what* you want to happen.
* **Strict Indentation Rule:** YAML does not use semicolons `;` or curly braces `{}`. It relies **100% on spaces/indentation** (use 2 spaces, not tabs). One extra or missing space will break the entire pipeline.

```mermaid
flowchart TB
    GIT["Azure DevOps Git Repo"] -->|"Auto-Checkout (Clones Repo)"| AGENT["Agent VM (ubuntu-latest)"]
    subgraph PIPE ["YAML Pipeline Hierarchy"]
        STAGE["Stage (1 Major Goal: e.g., Build / Deploy)"] --> JOB["Job (Assigned to an Agent VM)"]
        JOB --> STEP["Steps / Tasks (Small Commands: Install Node, Validate, Export)"]
    end
    AGENT --> PIPE
```

| Level | Detailed Explanation |
| :--- | :--- |
| **Stage** | Represents **one major goal** (e.g., Build ARM Template, Validation, Deploy to Dev, Deploy to QA). |
| **Job** | A group of work inside a stage to achieve that goal. Each **Job** is assigned an **Agent VM** to run on. *(Data engineering analogy: if "Ingest Data" is a Stage, the individual ingestion pipelines are Jobs).* |
| **Steps / Tasks** | Small, individual commands inside a job (e.g., install Node, run one npm command, publish a folder). YAML is flexible—some teams write multiple tasks under one `steps:` block, while others split them. |

* **Automatic Checkout Step:** Whenever a pipeline is linked to a Git repo, Azure DevOps **automatically clones (`checkout`) your entire repository** onto the agent VM as its very first hidden step. *(We used to write this manually, and only need to write it manually now for complex cross-branch setups).*

## 7.4 Modular Repo Structure (Parent-Child Pattern)
Before writing YAML, Ansh sets up the repo using industry best practices:
1. **Temporarily Turn Off Branch Policy on `main`:** Go to **Repos → Branches → `main` → Branch policies** and disable it while building/testing your YAML files, otherwise you'd have to create a Pull Request for every tiny typo fix. *(Re-enable it after testing!)*
2. **Create a Dedicated `cicd/` Folder:** Never create YAML files directly in the root directory—it clutters your ADF folders (`pipeline/`, `dataset/`, `linkedService/`).
3. **Why Split Into Parent & Child Files?**
   * Putting both CI and CD logic into one giant YAML file makes debugging a nightmare.
   * **Parent (`cicd/cicd_pipeline.yml`):** The main orchestrator (like a main Python script that imports modules). Holds the trigger, agent pool, stages, and variable groups.
   * **Child (`cicd/ci_build.yml`):** Holds the reusable CI build steps.
4. **The `trigger: mainn` Trick:** While building and testing `cicd_pipeline.yml`, Ansh intentionally writes `trigger: mainn` (a typo) so that committing YAML edits to `main` does **not** auto-trigger the pipeline until he is ready to test it manually.

## 7.5 Inside `cicd/ci_build.yml` — Parameters & The 5 Tasks

### Why Use `parameters:` Instead of `variables:` in `ci_build.yml`?
* We **never** run `ci_build.yml` directly—the parent pipeline (`cicd_pipeline.yml`) calls it and **hands over** values (`data_factory`, `resource_group`, `subscription_id`) as `parameters:`. This keeps the child template 100% dynamic and free of hardcoded names.

### Required File: `package.json` (in Repo Root)
* Works just like Python's `requirements.txt` (`pip install`).
* **Where to place it:** Always in the **root directory** of your repo (standard Node.js practice), containing `@microsoft/azure-data-factory-utilities`.

### System Variable: `$(Build.Repository.LocalPath)`
* A built-in Azure DevOps variable that points to the exact root folder on the agent VM where ADO cloned your Git repository.
* We pass this as `workingDir` so the agent knows where `package.json` and your ADF folders (`pipeline/`, `dataset/`, etc.) are located.

### The 5 Tasks Executed in Order:
1. **Install Node.js (`UseNode@1`):** The Microsoft-hosted agent VM is blank—it doesn't have Node installed. This installs Node (`18.x` or `20.x`) so we can run `npm`.
2. **Install npm Package (`Npm@1` → `command: install`):** Reads `package.json` from `$(Build.Repository.LocalPath)` and downloads `@microsoft/azure-data-factory-utilities` onto the agent VM.
3. **Validate ARM Template (`Npm@1` → `run build validate`):**
   * Validates all ADF JSON files against your `subscription_id`, `resource_group`, and `data_factory` parameters before building.
   * **CRITICAL GOTCHA (The Trailing Space):** Even though your ADF folders sit directly in the root (no subfolder), you **must put a slash followed by a space** (`$(Build.Repository.LocalPath)/ `) before `/subscriptions/...`. Missing that space causes validation errors.
4. **Export ARM Template (`Npm@1` → `run build export`):**
   * Almost identical to Validate, except it uses `export` and specifies `"ArmTemplate"` at the end.
   * Compiles your entire ADF into ARM template JSON files inside a brand-new **`ArmTemplate/`** folder **on the agent VM** (not in Git).
5. **Publish Pipeline Artifact (`PublishPipelineArtifact@1`):**
   * Because the agent VM is destroyed when the job ends, this task grabs **only** the `ArmTemplate` folder (not the whole repo) and uploads it into Azure DevOps (`publishLocation: 'pipeline'`) as an artifact named `ArmTemplate` so the CD stage can download it later.

## 7.6 Variable Groups & Why Stage-Scoping Matters (`Pipelines → Library`)
* **Variable Group (`dev_group`):** Created under **Pipelines → Library → + Variable group** to store environment values (`resource_group`, `data_factory`, `subscription_id`) so nothing is hardcoded in YAML. *(Secrets can also be secured here or pulled from Key Vault).*
* **CRITICAL BEST PRACTICE — Load Variables *Inside* the Stage (Not Globally):**
  * If you load a variable group at the top of `cicd_pipeline.yml`, those variables are available globally across the entire file.
  * By loading `variables: - group: dev_group` **inside the Stage**, those variables exist **only inside that stage**.
  * **Why this matters:** It lets you use the **exact same variable names** (`resource_group`, `data_factory`) inside `dev_group`, `qa_group`, and `prod_group` without them overwriting or clashing with each other!
* **Passing Variables to Child Template:** Inside `cicd_pipeline.yml`, you reference loaded variables using `$(variable_name)` (e.g., `data_factory: $(data_factory)`) and pass them into `template: ci_build.yml`.

## 7.7 Connecting, Debugging & Verifying the CI Pipeline
1. **Connect Pipeline:** Go to **Pipelines → Create Pipeline → Azure Repos Git → Existing Azure Pipelines YAML file** → pick `/cicd/cicd_pipeline.yml` (always pick the **parent** file, never the child).
2. **Common YAML Gotchas to Watch For (Debugged Live in Video):**
   * Putting an extra hyphen (`-`) before `variables:` inside a stage (a hyphen tells YAML you're starting a *new* list item, which breaks the stage).
   * Forgetting the hyphen (`-`) before `group: dev_group`.
   * Typo in the variable group name (`group_dev` instead of `dev_group`).
3. **First-Time Authorization:** On the first run, ADO pauses and asks for permission to access your Variable Group—click **View → Permit** (one-time step).
4. **What You See in the Output (`1 artifact produced`):**
   * Expand **`ArmTemplate`** to see:
     * `ARMTemplateForFactory.json`
     * `ARMTemplateParametersForFactory.json`
     * **`PrePostDeploymentScript.ps1`** *(Bonus!)* — Automatically generated by Microsoft during automated CI builds (you do **not** get this with manual Publish). This PowerShell script is used in CD to stop/start triggers and delete removed pipelines.

### 1. `package.json` *(Create in Repo Root)*
Declares Microsoft's `@microsoft/azure-data-factory-utilities` npm package so the agent VM can run `validate` and `export`.

```json
{
  "scripts": {
    "build": "node node_modules/@microsoft/azure-data-factory-utilities/lib/index"
  },
  "dependencies": {
    "@microsoft/azure-data-factory-utilities": "^1.0.0"
  }
}
```

### 2. `cicd/ci_build.yml` *(Child Template — Holds the CI Logic)*
Accepts `data_factory`, `resource_group`, and `subscription_id` from the parent pipeline so nothing is hardcoded.

```yaml
parameters:
  - name: data_factory
    type: string
  - name: resource_group
    type: string
  - name: subscription_id
    type: string

steps:
  # 1. Install Node.js on the empty Microsoft-hosted agent VM
  - task: UseNode@1
    inputs:
      version: '20.x' # Ansh mentions 18.x works with a warning; 20.x is recommended
    displayName: 'Install Node.js'

  # 2. Install @microsoft/azure-data-factory-utilities using package.json in repo root
  - task: Npm@1
    inputs:
      command: 'install'
      workingDir: '$(Build.Repository.LocalPath)'
      verbose: true
    displayName: 'Install npm package'

  # 3. Validate all ADF JSON files (same as "Validate All" in ADF Studio)
  # Note the space after $(Build.Repository.LocalPath)/ before /subscriptions/...
  - task: Npm@1
    inputs:
      command: 'custom'
      workingDir: '$(Build.Repository.LocalPath)'
      customCommand: 'run build validate $(Build.Repository.LocalPath)/ /subscriptions/${{ parameters.subscription_id }}/resourceGroups/${{ parameters.resource_group }}/providers/Microsoft.DataFactory/factories/${{ parameters.data_factory }}'
    displayName: 'Validate'

  # 4. Export ARM Templates into a new "ArmTemplate" folder on the agent VM
  - task: Npm@1
    inputs:
      command: 'custom'
      workingDir: '$(Build.Repository.LocalPath)'
      customCommand: 'run build export $(Build.Repository.LocalPath)/ /subscriptions/${{ parameters.subscription_id }}/resourceGroups/${{ parameters.resource_group }}/providers/Microsoft.DataFactory/factories/${{ parameters.data_factory }} "ArmTemplate"'
    displayName: 'Validate and Generate ARM template'

  # 5. Publish the ArmTemplate folder as a Pipeline Artifact before the agent VM is destroyed
  - task: PublishPipelineArtifact@1
    inputs:
      targetPath: '$(Build.Repository.LocalPath)/ArmTemplate'
      artifact: 'ArmTemplate'
      publishLocation: 'pipeline'
    displayName: 'Publish ARM Template Artifact'
```

### 3. `cicd/cicd_pipeline.yml` *(Parent Orchestrator — CI Stage)*
Loads the `dev_group` Variable Group inside the stage and passes those variables as parameters into `ci_build.yml`.

```yaml
trigger:
  - mainn # Intentional typo during testing so commits don't auto-trigger; change to "main" later

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: Build_ARM_Template
    displayName: 'Build ARM Template'
    variables:
      - group: dev_group # Stage-scoped Variable Group from Pipelines -> Library
    jobs:
      - job: Build_ARM
        displayName: 'Build ARM Template'
        steps:
          - template: ci_build.yml
            parameters:
              data_factory: $(data_factory)
              resource_group: $(resource_group)
              subscription_id: $(subscription_id)
```
# 8. Automate Deployment With CD Pipeline

## 8.1 Modern Automated CI/CD Flow (Key Architecture Change)
* With **Manual Publish**, clicking Publish automatically deployed changes to Dev ADF Live Mode *and* generated ARM templates.
* With **Automated CI**, the CI pipeline **only generates the ARM template artifact**—it does *not* update Dev Live Mode.
* Therefore, the **CD Pipeline** must deploy the ARM templates to **Dev (Live Mode)**, **QA**, and (after an **Approval Gate**) **Prod**.

```mermaid
flowchart TB
    MAIN["main branch<br/>(PR Merged)"] -->|Auto Trigger| CI["Stage 1: CI Build<br/>Generate ArmTemplate Artifact"]
    CI --> DEV["Stage 2: Deploy to Dev<br/>(ADF Live Mode)"]
    CI --> QA["Stage 3: Deploy to QA<br/>(ADF QA)"]
    QA --> GATE{"Approval Gate<br/>(ADO Environment: pd)"}
    GATE -->|Approved| PROD["Stage 4: Deploy to Prod<br/>(ADF Prod)"]
```

---

## 8.2 Preparing QA & Prod Environments in Azure
* **Industry Standard:** Base infrastructure (Data Factory, ADLS Gen2, Key Vault) is created **once** per environment (`dev`, `qa`, `prod`) at project start, while CI/CD pipelines deploy the **ADF objects/code** into them every week.
* In both **`adf-cicd-qa`** and **`adf-cicd-prod`** Resource Groups, create:
  1. **Data Factory** (`adf-qa`, `adf-pd`)
  2. **ADLS Gen2** (`storageqa`, `storagepd`) → assign **`Storage Blob Data Contributor`** to the environment's ADF System-Assigned Managed Identity.
  3. **Key Vault** (`key-qa`, `key-pd`) → switch Access Configuration to **`Vault access policy`** and assign **`Key Vault Administrator`** to the environment's ADF System-Assigned Managed Identity.

---

## 8.3 Pre- & Post-Deployment Script (`PrePostDeploymentScript.ps1`)
* A **single** Microsoft-provided PowerShell script automatically included in your CI `ArmTemplate` artifact.
* **Why is it required?** Standard ARM template deployment **cannot delete** removed ADF pipelines/objects, and active triggers can cause deployment conflicts.
* **How it runs:** Executed **twice** around the ARM deployment using different flags:
  1. **Pre-Deployment (`-predeployment $true`):** Stops all running ADF triggers before deploying.
  2. **Post-Deployment (`-predeployment $false -deleteDeployment $true`):** Deletes removed/orphaned ADF objects and restarts **only** the triggers that were previously running.

---

## 8.4 Variable Groups & Service Connection

### A. Variable Groups (`Pipelines → Library`)
* Clone `dev_group` to create **`qa_group`** and **`prod_group`** with their respective `resource_group`, `data_factory`, and `subscription_id` values.

### B. Service Connection & Service Principal
* **Service Connection:** Grants Azure DevOps permission to deploy resources into your Azure Resource Groups.
* **Setup:** **Project Settings → Service connections → Create service connection → Azure Resource Manager**.
* **Service Principal (App Registration):** Automatically created by Azure in **Microsoft Entra ID** behind the scenes.
  * You can scope it to **all resource groups** in the subscription (easier to manage expiries) or **fine-grain** it to specific resource groups by assigning the **`Contributor`** role in IAM.
  * Name example: `adf-azure-service-connection`.

---

## 8.5 Overriding ARM Parameters (Environment JSON Files)
* **The Problem:** The generated `ARMTemplateParametersForFactory.json` contains **Dev** resource URLs. Deploying it directly to QA would cause QA ADF to point to the **Dev** Data Lake and **Dev** Key Vault.
* **Best Practice:** Instead of passing dozens of inline CLI override arguments, create a **`cicd/arm_params/`** folder in your repo with one JSON file per environment (copied from `ARMTemplateParametersForFactory.json`):
  * `cicd/arm_params/dev.json` → Dev resource names
  * `cicd/arm_params/qa.json` → QA resource names
  * `cicd/arm_params/pd.json` → Prod resource names

---

## 8.6 Building the Reusable CD Template (`cicd/cd_deploy.yml`)
Create a modular child template `cicd/cd_deploy.yml` that accepts parameters: `data_factory`, `resource_group`, `subscription_id`, `azure_resource_manager_connection`, and **`environment`** (`dev`, `qa`, or `pd`).

### Key YAML Syntax Rules
| Concept | Syntax / Rule | When to Use |
| :--- | :--- | :--- |
| **Git Repo Path** | `$(Build.Repository.LocalPath)` | Accessing files stored in your Git repo (e.g., `cicd/arm_params/qa.json`). |
| **Artifact Path** | `$(Pipeline.Workspace)` | Accessing artifacts downloaded from a previous stage (e.g., `$(Pipeline.Workspace)/ArmTemplate`). |
| **Compile-Time Parameter** | `${{ parameters.name }}` | Evaluated **before** runtime. Required for Service Connections (`azureSubscription`) and dynamic file paths. |
| **Runtime Variable** | `$(variable_name)` | Evaluated **at** runtime. Used for values loaded from Variable Groups. |

### The 4 Tasks Inside `cd_deploy.yml`

```mermaid
flowchart LR
    D1["1. DownloadPipelineArtifact@2<br/>Get ArmTemplate"] --> D2["2. AzurePowerShell@5<br/>Pre-Deploy (Stop Triggers)"]
    D2 --> D3["3. ARM Template Deploy@3<br/>Mode: Incremental"]
    D3 --> D4["4. AzurePowerShell@5<br/>Post-Deploy (Cleanup & Start Triggers)"]
```

1. **Download Artifact (`DownloadPipelineArtifact@2`):** Downloads `ArmTemplate` into `$(Pipeline.Workspace)/ArmTemplate`.
2. **Stop Triggers (`AzurePowerShell@5`):** Runs `PrePostDeploymentScript.ps1` with `-predeployment $true`.
3. **Deploy ARM Template (`AzureResourceManagerTemplateDeployment@3`):**
   * Uses the **ARM Task** (recommended over Azure CLI for ADF due to better compatibility with Microsoft's pre/post scripts).
   * **`csmFile`:** `$(Pipeline.Workspace)/ArmTemplate/ARMTemplateForFactory.json`
   * **`csmParametersFile`:** `$(Build.Repository.LocalPath)/cicd/arm_params/${{ parameters.environment }}.json`
   * **`deploymentMode: Incremental`** *(CRITICAL: Never use `Complete`—`Complete` deletes any other resources in the Resource Group that aren't in the ARM template!)*
4. **Cleanup & Start Triggers (`AzurePowerShell@5`):** Runs `PrePostDeploymentScript.ps1` with `-predeployment $false -deleteDeployment $true`.

> **Security vs. Automation (`params.json`):** In QA/Prod, `params.json` is uploaded **manually** to the ADLS `parameters` container by a senior developer rather than via CI/CD—because a single accidental typo in a parameter file can break Production.

---

## 8.7 Production Approval Gate & Deployment Jobs
To pause Production deployment until a manager/QA reviewer approves:

1. **Create an ADO Environment:**
   * Go to **Pipelines → Environments → + New environment** → Name: **`pd`**, Resource: **None** → **Create**.
   * Open `pd` → **Approvals and checks** → **+ Add** → **Approvals** → assign approvers.
2. **Use a `deployment` Job (Not a Regular `job`):**
   * Regular `job:` blocks do **not** support ADO Environments/Approval Gates.
   * In `cicd_pipeline.yml`, configure the Prod stage with:
     * `dependsOn: Deploy_QA` (ensures Prod only runs after QA succeeds).
     * `deployment:` job targeting `environment: pd` with `strategy: runOnce: deploy: steps:` calling `cd_deploy.yml`.

---

## 8.8 End-to-End Automated CI/CD Execution
1. Update `cicd_pipeline.yml` to **`trigger: main`** (removing the temporary test typo).
2. In Dev ADF Studio, create a new **Feature Branch** → add a test pipeline & turn on the schedule trigger.
3. Create and complete a **Pull Request** merging the feature branch into **`main`**.
4. **Automated Result:**
   * Merging into `main` automatically triggers the pipeline.
   * **Build ARM Template** runs → **Deploy to Dev** & **Deploy to QA** run → pipeline **pauses at `pd` Approval Gate** (`1 check in progress`).
   * Approver clicks **Review → Approve** → **Deploy to Prod** completes, with all Linked Services pointing to Prod resources and triggers automatically started.

---

## 8.9 Exact Code Files Created in Topic 8 (CD Pipeline)

### 1. Environment Parameter Files (`cicd/arm_params/`)

#### `cicd/arm_params/dev.json`
```json
{
    "$schema": "[https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#](https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#)",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "factoryName": {
            "value": "adf-dev"
        },
        "ls_adls_properties_typeProperties_url": {
            "value": "[https://storagedev.dfs.core.windows.net/](https://storagedev.dfs.core.windows.net/)"
        },
        "ls_keyvault_properties_typeProperties_baseUrl": {
            "value": "[https://key-dev.vault.azure.net/](https://key-dev.vault.azure.net/)"
        },
        "ls_http_properties_typeProperties_url": {
            "value": "[https://raw.githubusercontent.com](https://raw.githubusercontent.com)"
        }
    }
}
```

#### `cicd/arm_params/qa.json`
```json
{
    "$schema": "[https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#](https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#)",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "factoryName": {
            "value": "adf-qa"
        },
        "ls_adls_properties_typeProperties_url": {
            "value": "[https://storageqa.dfs.core.windows.net/](https://storageqa.dfs.core.windows.net/)"
        },
        "ls_keyvault_properties_typeProperties_baseUrl": {
            "value": "[https://key-qa.vault.azure.net/](https://key-qa.vault.azure.net/)"
        },
        "ls_http_properties_typeProperties_url": {
            "value": "[https://raw.githubusercontent.com](https://raw.githubusercontent.com)"
        }
    }
}
```

#### `cicd/arm_params/pd.json`
```json
{
    "$schema": "[https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#](https://schema.management.azure.com/schemas/2015-01-01/deploymentParameters.json#)",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "factoryName": {
            "value": "adf-pd"
        },
        "ls_adls_properties_typeProperties_url": {
            "value": "[https://storagepd.dfs.core.windows.net/](https://storagepd.dfs.core.windows.net/)"
        },
        "ls_keyvault_properties_typeProperties_baseUrl": {
            "value": "[https://key-pd.vault.azure.net/](https://key-pd.vault.azure.net/)"
        },
        "ls_http_properties_typeProperties_url": {
            "value": "[https://raw.githubusercontent.com](https://raw.githubusercontent.com)"
        }
    }
}
```

---

### 2. `cicd/cd_deploy.yml` *(Reusable Child Template for Dev, QA, and Prod)*
```yaml
parameters:
  - name: data_factory
    type: string
  - name: resource_group
    type: string
  - name: subscription_id
    type: string
  - name: azure_resource_manager_connection
    type: string
  - name: environment
    type: string

steps:
  # 1. Download the ArmTemplate artifact produced by the CI Build stage
  - task: DownloadPipelineArtifact@2
    inputs:
      artifact: 'ArmTemplate'
      path: '$(Pipeline.Workspace)/ArmTemplate'
    displayName: 'Download ARM Template Artifact'

  # 2. Pre-Deployment: Stop any active ADF triggers before deploying
  - task: AzurePowerShell@5
    inputs:
      azureSubscription: '${{ parameters.azure_resource_manager_connection }}'
      ScriptType: 'FilePath'
      ScriptPath: '$(Pipeline.Workspace)/ArmTemplate/PrePostDeploymentScript.ps1'
      ScriptArguments: '-armTemplate "$(Pipeline.Workspace)/ArmTemplate/ARMTemplateForFactory.json" -ResourceGroupName "${{ parameters.resource_group }}" -DataFactoryName "${{ parameters.data_factory }}" -predeployment $true -deleteDeployment$false'
      azurePowerShellVersion: 'LatestVersion'
    displayName: 'Stop ADF Triggers (Pre-Deployment)'

  # 3. Deploy the ARM Template using the environment-specific parameter file
  - task: AzureResourceManagerTemplateDeployment@3
    inputs:
      deploymentScope: 'Resource Group'
      azureResourceManagerConnection: '${{ parameters.azure_resource_manager_connection }}'
      subscriptionId: '${{ parameters.subscription_id }}'
      action: 'Create Or Update Resource Group'
      resourceGroupName: '${{ parameters.resource_group }}'
      location: 'East US' # Replace with your Resource Group's Azure region
      templateLocation: 'Linked artifact'
      csmFile: '$(Pipeline.Workspace)/ArmTemplate/ARMTemplateForFactory.json'
      csmParametersFile: '$(Build.Repository.LocalPath)/cicd/arm_params/${{ parameters.environment }}.json'
      deploymentMode: 'Incremental' # NEVER use Complete
    displayName: 'Deploy ADF ARM Template'

  # 4. Post-Deployment: Delete removed ADF objects & restart previously active triggers
  - task: AzurePowerShell@5
    inputs:
      azureSubscription: '${{ parameters.azure_resource_manager_connection }}'
      ScriptType: 'FilePath'
      ScriptPath: '$(Pipeline.Workspace)/ArmTemplate/PrePostDeploymentScript.ps1'
      ScriptArguments: '-armTemplate "$(Pipeline.Workspace)/ArmTemplate/ARMTemplateForFactory.json" -ResourceGroupName "${{ parameters.resource_group }}" -DataFactoryName "${{ parameters.data_factory }}" -predeployment $false -deleteDeployment$true'
      azurePowerShellVersion: 'LatestVersion'
    displayName: 'Cleanup & Start ADF Triggers (Post-Deployment)'
```

---

### 3. `cicd/cicd_pipeline.yml` *(Complete Parent Orchestrator — CI + CD + Approval Gate)*
```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

stages:
  # ========================
  # STAGE 1: CI BUILD
  # ========================
  - stage: Build_ARM_Template
    displayName: 'Build ARM Template'
    variables:
      - group: dev_group
    jobs:
      - job: Build_ARM
        displayName: 'Build ARM Template'
        steps:
          - template: ci_build.yml
            parameters:
              data_factory: $(data_factory)
              resource_group: $(resource_group)
              subscription_id: $(subscription_id)

  # ========================
  # STAGE 2: DEPLOY TO DEV
  # ========================
  - stage: Deploy_Dev
    displayName: 'Deploy to Dev'
    dependsOn: Build_ARM_Template
    variables:
      - group: dev_group
    jobs:
      - job: Deploy_Dev_Job
        displayName: 'Deploy to Dev ADF'
        steps:
          - template: cd_deploy.yml
            parameters:
              data_factory: $(data_factory)
              resource_group: $(resource_group)
              subscription_id: $(subscription_id)
              azure_resource_manager_connection: 'adf-azure-service-connection'
              environment: 'dev'

  # ========================
  # STAGE 3: DEPLOY TO QA
  # ========================
  - stage: Deploy_QA
    displayName: 'Deploy to QA'
    dependsOn: Build_ARM_Template
    variables:
      - group: qa_group
    jobs:
      - job: Deploy_QA_Job
        displayName: 'Deploy to QA ADF'
        steps:
          - template: cd_deploy.yml
            parameters:
              data_factory: $(data_factory)
              resource_group: $(resource_group)
              subscription_id: $(subscription_id)
              azure_resource_manager_connection: 'adf-azure-service-connection'
              environment: 'qa'

  # ========================
  # STAGE 4: DEPLOY TO PROD (WITH APPROVAL GATE)
  # ========================
  - stage: Deploy_Prod
    displayName: 'Deploy to Prod'
    dependsOn: Deploy_QA
    variables:
      - group: prod_group
    jobs:
      - deployment: Deploy_Prod_Job # Must be a 'deployment' job to use ADO Environments
        displayName: 'Deploy to Prod ADF'
        environment: 'pd' # Links to Pipelines -> Environments -> pd (Approval Gate)
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self # Ensures cicd/arm_params/pd.json is available
                - template: cd_deploy.yml
                  parameters:
                    data_factory: $(data_factory)
                    resource_group: $(resource_group)
                    subscription_id: $(subscription_id)
                    azure_resource_manager_connection: 'adf-azure-service-connection'
                    environment: 'pd'
```

# Azure Data Factory CI/CD — Quick Summary (End-to-End)

> **What is ADF CI/CD?** An automated assembly line powered by **Azure DevOps** that packages data pipelines built in **Dev** and safely deploys them to **QA** (testing) and **Prod** (live) without manual recreation.

```mermaid
flowchart LR
    FEAT["Feature Branch<br/>(Dev Work)"] -->|Pull Request| MAIN["main Branch<br/>(Protected)"]
    MAIN -->|Auto Trigger| CI["CI: ci_build.yml<br/>Validate & Export ARM"]
    CI -->|ArmTemplate Artifact| DEV["CD: Deploy Dev<br/>(Live Mode)"]
    CI -->|ArmTemplate Artifact| QA["CD: Deploy QA<br/>(UAT Testing)"]
    QA --> GATE{"Approval Gate<br/>(ADO Env: pd)"}
    GATE -->|Approved| PROD["CD: Deploy Prod<br/>(Live)"]
```

## The 6 Core Building Blocks

| Concept | Plain-English Meaning | Role in This Project |
| :--- | :--- | :--- |
| **3 Environments** | Separate rooms for building, testing, and live data. | **Dev**, **QA**, and **Prod** Resource Groups, each with its own ADF, ADLS Gen2, and Key Vault. |
| **Git & Branches** | Isolated workspaces so developers don't overwrite each other. | Developers build in **Feature Branches** (`feat_*`) and merge into the protected **`main`** branch via **Pull Request (PR)**. |
| **CI (Continuous Integration)** | Packing the code into a ready-to-ship blueprint. | Validates ADF JSONs, exports the **ARM Template** (Infrastructure as Code), and saves it as a pipeline **Artifact**. |
| **YAML (`.yml`)** | The robot's step-by-step instruction manual stored in Git. | Declarative, indentation-based pipelines (`cicd_pipeline.yml`, `ci_build.yml`, `cd_deploy.yml`) executed on a temporary cloud VM (**Agent**). |
| **CD (Continuous Delivery)** | Delivering the blueprint to each environment safely. | Uses a **Service Connection** (keycard), **Variable Groups** (env names), **Parameter JSONs** (`dev.json`, `qa.json`, `pd.json`), and **Pre/Post scripts** (pause/resume triggers & delete removed objects). |
| **Approval Gate** | Final human safety check before Production. | Configured via **ADO Environments (`pd`)** + a **`deployment` job**; pauses release until a manager/QA reviewer clicks **Approve**. |

## Modular YAML Architecture (`cicd/` Folder)

* **`cicd/cicd_pipeline.yml` (Parent / Orchestrator):** Watches `main` (`trigger: main`), loads stage-scoped Variable Groups, and runs all stages in order.
* **`cicd/ci_build.yml` (CI Template):** Installs Node & `@microsoft/azure-data-factory-utilities`, validates ADF code, exports ARM templates, and publishes the `ArmTemplate` artifact.
* **`cicd/cd_deploy.yml` (CD Template):** Reusable template called for Dev, QA, and Prod—downloads the artifact, runs Pre-Deployment script, deploys ARM template in **`Incremental`** mode, and runs Post-Deployment script.
* **`cicd/arm_params/`:** Holds `dev.json`, `qa.json`, and `pd.json` to override Dev resource URLs so QA and Prod point to their own Data Lakes and Key Vaults.