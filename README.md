# Miniguide

Cloud/DevOps field notes and operational cheatsheets for senior engineers and architects.

Azure, Kubernetes, CI/CD, infrastructure, identity and troubleshooting, extending into platform engineering, AI workloads and agent harness engineering.

[Changelog](changelog.txt).

## Contents

### 🚀 Kubernetes & AKS
- 🐳 [Helm for AKS](aks-helm-cheatsheet.md) - Essential commands for managing Helm on AKS.
- ☸️ [Azure AKS](aks-cheatsheet.md) - Guide to managing Kubernetes clusters on Azure.
- 💻 [AKS PowerShell Commands](aks.md) - PowerShell commands for administering AKS.
- 📜 [Kubectl Cheatsheet](kubectl-cheatsheet.md) - Common `kubectl` commands for managing Kubernetes.

### 🏗️ Azure Infrastructure
- 🎯 [Azure ACR](azure-acr-cheatsheet.md) - Managing Azure Container Registry.
- 📦 [Azure Storage](azure-storage-cheatsheet.md) - Commands to manage storage accounts.
- 🏠 [Azure Virtual Machines](azure-vm-cheatsheet.md) - Creating and managing VMs in Azure.
- 🔑 [Azure Key Vault](azure-keyvault-cheatsheet.md) - Managing secrets and certificates.
- 📊 [Azure Monitor](azure-monitoring-cheatsheet.md) - Tools for tracking and monitoring Azure resources.
- 🔄 [Azure Backup](azure-backup-cheatsheet.md) - Backup and restore procedures.
- 🏢 [Azure Subscriptions & Tenant](azure-subscriptions-tenant-cheatsheet.md) - Essential commands for managing subscriptions and tenants.
- 🏗️ [ARM Templates](arm-templates-cheatsheet.md) - Examples for working with ARM and Bicep.

### 🔐 Authentication & Security
- 🔑 [Azure AD & Service Principal](az-ad-serviceprincipal-cheatsheet.md) - Creating and managing service principals.
- 🔐 [Azure Login & Certificates](az-login-certificates-cheatsheet.md) - Authentication methods including certificate-based login.
- 🔄 [Azure Auth & AuthZ](azure-auth-authz-cheatsheet.md) - Managing authentication and authorization in Azure.

### 💾 Database & Querying
- 📜 [SQL Cheatsheet](sql-cheatsheet.md) - Standard SQL commands.
- 🏦 [Azure SQL](azure-sql-cheatsheet.md) - Managing Azure SQL Database.
- 🔍 [Kusto Query Cheatsheet](kusto-cheatsheet.md) - Querying data with Kusto.

### 🛠️ DevOps & CI/CD
- 🚀 [CI/CD Delivery Field Notes](cicd-delivery-field-notes.md) - Identity, promotion, approvals and diagnostics.
- 🚚 [Software Supply Chain Field Notes](software-supply-chain-field-notes.md) - SBOM, provenance, signatures and release gates.
- 📋 [Policy as Code Field Notes](policy-as-code-field-notes.md) - CI validation, admission enforcement and drift checks.
- 🔄 [Azure DevOps & Microsoft 365 Login](azure-devops-m365-login-cheatsheet.md) - Authentication for Azure DevOps.
- 📂 [ADO Repos](ado-repos-cheatsheet.md) - Managing Azure DevOps repositories.
- 🔨 [Docker](docker-cheatsheet.md) - Essential commands for managing Docker containers.
- 🔧 [PowerShell REST API Modules](powershell-restapi-modules-cheatsheet.md) - Interacting with REST APIs via PowerShell.
- 🛠️ [System Troubleshooting](system-troubleshooting-cheatsheet.md) - Commands for diagnosing and troubleshooting systems.
- 💾 [Cache & Temporary Files](cache-temp-files-cheatsheet.md) - Managing cache and temporary files.
- 👷🏼‍♂️ [Pipelines Bash and PowerShell Cheatsheet](pipelines-bash-powershell-cheatsheet.md) - Working with pipelines using Bash and PowerShell.

### ⚙️ Platform Engineering
- 🏗️ [Platform Engineering Field Notes](platform-engineering-field-notes.md) - Golden paths, platform APIs, guardrails and SLOs.
- 📡 [OpenTelemetry Field Notes](opentelemetry-field-notes.md) - Traces, metrics, logs, propagation and Collector diagnostics.
- 📈 [Cloud-Native Observability Stack](cloud-native-observability-field-notes.md) - Prometheus, Grafana, Loki, Alloy, Tempo, correlation and production guardrails.
- ️💰 [FinOps Field Notes](finops-field-notes.md) - Cost allocation, guardrails, unit economics and workload efficiency.

### 🤖 AI Workloads
- 🧠 [AI Workload Operations Field Notes](ai-workload-operations-field-notes.md) - Endpoint boundaries, latency, retries, token costs and evaluation.

### 🧭 Agentic Systems
- 🧩 [Agentic Architecture Patterns](agentic-architecture-patterns-field-notes.md) - Workflow selection, agent loops, planning, evaluation and bounded execution.
- 📚 [Context Engineering Field Notes](context-engineering-field-notes.md) - Context assembly, retrieval, provenance, compaction and token budgets.
- 🧠 [Agent Memory Engineering Field Notes](agent-memory-engineering-field-notes.md) - Memory lifecycle, provenance, retention and scoped retrieval.
- 🛠️ [Agent Tool Engineering Field Notes](agent-tool-engineering-field-notes.md) - Typed contracts, structured outcomes, side effects and safe retries.
- 🔌 [Model Context Protocol (MCP)](mcp-field-notes.md) - Stateless 2026 protocol, discovery, transports, authorisation and operational boundaries.
- 🧩 [Agent Skills Engineering](agent-skills-engineering-field-notes.md) - Skill packaging, discovery, progressive disclosure, lifecycle and trust.
- 🤖 [Agentic Workload Model](agentic-workload-model-field-notes.md) - Runtime primitives, lifecycle, approvals and recovery boundaries.
- 🧭 [Agent Orchestration Field Notes](agent-orchestration-field-notes.md) - Routing, queues, concurrency, retries and approval gates.
- 🔐 [Agent Identity and Isolation Field Notes](agent-identity-isolation-field-notes.md) - Scoped credentials, tool authorization, sandbox and tenant boundaries.

- 📡 [Agent Observability and Reliability Field Notes](agent-observability-reliability-field-notes.md) - Run tracing, SLOs, recovery and execution budgets.
- 🧰 [Agent Harness Engineering Field Notes](agent-harness-engineering-field-notes.md) - Platform disciplines applied to agent runtime boundaries, policy, recovery and budgets.

### 💻 Linux & Windows
- 🐧 [Linux Cron](cron-linux-cheatsheet.md) - Scheduling tasks in Linux.
- 🔐 [Linux Permissions & Sudoers](linux-permissions-cheatsheet.md) - Managing file permissions and sudo access.
- 📜 [Bash, sed & awk](bash-sed-awk-cheatsheet.md) - Text processing commands in Bash.
- 🖥️ [Windows Network Troubleshooting](windows-network-cheatsheet.md) - Resolving network issues in Windows.
- 🔄 [Windows Remote Restart](windows-remote-restart-cheatsheet.md) - Commands for remote restart in Windows.

### 🔗 CLI & Automation
- 🖥️ [Azure CLI](az-cli-cheatsheet.md) - Key Azure CLI commands.
- ⚡ [AZ CLI & PowerShell Update](azcli-powershell-update-cheatsheet.md) - Updating Azure CLI and PowerShell modules.
- 🔍 [Azure Graph](az-graph-cheatsheet.md) - Querying with Azure Resource Graph.
- 🔀 [Git](git-cheatsheet.md) - Essential commands for repository management.
- ⚙️[Git Repo Cheatsheet](git_repo_cheatsheet.md): A quick reference for common Git repository best practices.
- 📊 [Data Lifecycle](data-lifecycle-cheatsheet.md) - Automating data management and retention policies.
- 🔑 [AD SSH & Certificate-Based Login](ad-ssh-cert-login-cheatsheet.md) - SSH authentication using Active Directory.

### 🛠️ Troubleshooting & Debugging
- 🐞 [Debugging & Troubleshooting](debugging-troubleshooting-cheatsheet.md) - Common debugging techniques and tools.

## 📚 Resources
- [Azure DevOps Documentation](https://learn.microsoft.com/azure/devops/)
- [Azure CLI Documentation](https://learn.microsoft.com/cli/azure/)
- [Azure PowerShell Documentation](https://learn.microsoft.com/powershell/azure/)
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)
- [Docker Documentation](https://docs.docker.com/)
- [Git Documentation](https://git-scm.com/doc)
- [Bash Documentation](https://www.gnu.org/software/bash/manual/bash.html)
- [PowerShell Documentation](https://learn.microsoft.com/powershell/)
- [SQL Documentation](https://dev.mysql.com/doc/)
- [Azure Documentation](https://learn.microsoft.com/azure/)
- [Linux Documentation](https://www.kernel.org/doc/html/latest/index.html)
  
## 📝 License
This repository is licensed under the [MIT License](LICENSE).
