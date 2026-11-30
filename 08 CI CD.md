# 1. Azure CI/CD Architecture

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

### Azure CI/CD Architecture Flow

```mermaid
flowchart LR
    subgraph CI ["Continuous Integration (CI) - Dev Environment"]
        direction TB
        F1["Feature Branch<br/>(Dev 1)"] -->|Commit & Merge| MAIN["Main Branch<br/>(Source of Truth)"]
        F2["Feature Branch<br/>(Dev 2)"] -->|Commit & Merge| MAIN
        MAIN -->|Click Publish| LIVE["Dev ADF<br/>(Live Mode)"]
        MAIN -->|Click Publish| ARM["ARM Templates<br/>(IaC / JSON)"]
    end

    subgraph CD ["Continuous Delivery (CD) - Higher Environments"]
        direction TB
        QA["QA ADF"] --> UAT["UAT & Business<br/>Verification"]
        UAT --> GATE{"Approval Gate<br/>(Approved?)"}
        GATE -->|Yes| PROD["Prod ADF"]
    end

    ARM -->|Deploy| QA
```