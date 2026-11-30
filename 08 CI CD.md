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
      "source_url": "<relative_path>/bookings.csv",
      "sink_file": "bookings.csv"
    },
    {
      "source_url": "<relative_path>/passengers.csv",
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