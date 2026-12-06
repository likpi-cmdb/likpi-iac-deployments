# Likpi CMDB-as-Code vs Steampipe Comparison

| Operational Criterion | Likpi CMDB-as-Code (GitOps / YAML) | Steampipe (Cloud API Discovery) |
| :--- | :--- | :--- |
| **Source of Truth** | **Declarative (Intent & Business).** Directly reads `likpi.yaml` manifests from Git (GitHub, GitLab, Bitbucket) via webhooks. | **Real (Active Infrastructure).** Queries cloud APIs (AWS, Azure, GCP) and Terraform in real-time. |
| **Modeling & Relationships** | **Native and Rich.** Defines application dependencies, owners, environments, and impact mapping. | **Flat (SQL Tables).** Exposes raw technical resources without any native notion of business applications. |
| **Shadow IT Detection** | **Blind.** Only knows what teams have thought to declare in their Git repositories. | **Total.** Sees 100% of resources created manually (*ClickOps*) or outside pipelines. |
| **Maintenance** | **Very Low.** No middleware to maintain thanks to native webhooks and the built-in reconciliation engine. | **Low (Zero-ETL).** Requires a small script or scheduler to push results to the Likpi API. |

***

## In summary: what should you choose if you want to start simply?

* **If your primary goal is application mapping and empowering DevOps teams:** Start solely with **Likpi CMDB-as-Code**. The native GitOps integration avoids heavy technical overhead while keeping the CMDB aligned with your IaC deployments.
* **If your operational priority is technical auditing, FinOps, or cloud compliance control:** Add **Steampipe** upstream of the Likpi API to ensure nothing escapes from your cloud environments.

***

## Why a hybrid architecture is ideal with Likpi

**Likpi** documentation highlights two mechanisms that mesh perfectly with Steampipe: **Virtual Staging Datasets** and the **Reconciliation Engine** (reconciliation engine with priority rules).

In operation, the most robust architecture consists of using **two complementary flows towards Likpi**:

1. **The "Business & Architecture" flow via Likpi CMDB-as-Code (GitOps):**
    * Your teams declare their applications, microservices, owners, and dependencies in a `likpi.yaml` file within their Terraform or application repositories.
    * With every `git push`, Likpi ingests this data via webhook. This is your **source of truth for business context** (who owns what, which service a server belongs to).

2. **The "Field Reality" flow via Steampipe (Discovery):**
    * Steampipe queries your Cloud accounts (and potentially your `tfstate`) to retrieve the exact technical inventory (IP, instance sizes, tags, real states).
    * A periodic job (via cron or Flowpipe) pushes this data to the Likpi API in a distinct *Dataset*.

3. **Arbitration by the Likpi Reconciliation Engine:**
    * Thanks to Likpi's precedence rules, you define that **Git (CMDB-as-Code) is the authority for application relationships and owners**, while **Steampipe is the authority for actual technical characteristics**.
    * Any element reported by Steampipe that has no match in the GitOps flow immediately alerts you to a drift or Shadow IT.