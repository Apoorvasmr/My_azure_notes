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
    ADF["Azure Data Factory<br/>(adf-ansh-dev)<br/>+ System-Assigned Managed Identity"]
    ADLS["Azure Data Lake Gen2<br/>(storageanshdev)<br/>Container: raw"]
    KV["Azure Key Vault<br/>(key-ansh-dev)"]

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