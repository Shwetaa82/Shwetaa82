<div align="center">

<img src="./assets/banner.svg" alt="Shweta Sharma, Azure DevOps Engineer" width="100%" />

### Azure DevOps Engineer | Azure Cloud Infrastructure | Azure Landing Zone | CI/CD | Terraform | Exploring Agentic AI & LLMs

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-3b82f6?style=for-the-badge)](https://www.linkedin.com/in/shweta-sharma-2606a7418)
[![Email](https://img.shields.io/badge/Email-Say%20hello-a855f7?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shweta706@gmail.com)

</div>

---

## ⚡ At a Glance

| | |
|---|---|
| **Role** | Azure DevOps Engineer |
| **Experience** | 1 year DevOps, 6 months SEO & digital marketing |
| **Core skills** | Azure Landing Zone · Azure DevOps · Azure Pipelines · Terraform |
| **Location** | Lucknow, India |

---

## 👩‍💻 About Me

I'm a DevOps engineer from Lucknow with **one year of practical experience** on Microsoft Azure. I've worked with Azure Landing Zone, Azure DevOps and Terraform, along with core infrastructure and identity services.

I enjoy automating infrastructure and making delivery repeatable. I'm now exploring how LLMs and agents can support DevOps workflows. I also bring six months of SEO and digital marketing experience.

---

## 🛠️ Tech Stack

<table>
<tr><td><b>Cloud &amp; IaC</b></td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/azure/azure-original.svg" width="44" height="44" alt="Azure"/><br/>Azure</td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/terraform/terraform-original.svg" width="44" height="44" alt="Terraform"/><br/>Terraform</td></tr>
<tr><td><b>CI/CD</b></td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/azuredevops/azuredevops-original.svg" width="44" height="44" alt="Azure DevOps"/><br/>Azure DevOps</td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/githubactions/githubactions-original.svg" width="44" height="44" alt="GitHub Actions"/><br/>GitHub Actions</td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" width="44" height="44" alt="Git"/><br/>Git</td></tr>
</table>

**Azure:** `Landing Zone` `Virtual Machines` `VNet` `Key Vault` `Monitor` `Entra ID` `Repos` `Pipelines` `Boards`

### 🔐 DevSecOps (Learning)

<table>
<tr><td><b>SAST &amp; DAST</b></td><td align="center" width="110"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/sonarqube/sonarqube-original.svg" width="44" height="44" alt="SonarQube"/><br/>SonarQube</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/checkmarx" width="44" height="44" alt="Checkmarx"/><br/>Checkmarx</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/snyk" width="44" height="44" alt="Snyk"/><br/>Snyk</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/zap" width="44" height="44" alt="OWASP ZAP"/><br/>OWASP ZAP</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/burpsuite" width="44" height="44" alt="Burp Suite"/><br/>Burp Suite</td></tr>
<tr><td><b>Dependency &amp; Container</b></td><td align="center" width="110"><img src="https://cdn.simpleicons.org/trivy" width="44" height="44" alt="Trivy"/><br/>Trivy</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/snyk" width="44" height="44" alt="Snyk"/><br/>Snyk</td><td align="center" width="110"><img src="https://cdn.simpleicons.org/owasp/3b82f6" width="44" height="44" alt="Dependency-Check"/><br/>Dependency-Check</td></tr>
</table>

**Practices:** `Git Flow` `Dev → QA → UAT → Prod` `Manual Approvals` `Quality Gates` `Vulnerability Management`

---

## 🚀 Featured Projects

*Architecture designs. Code is coming project by project. Click to expand.*

<details>
<summary><b>Azure DevOps CI/CD Automation</b> · 🟡 Planned<br/>YAML pipeline to build, test and deploy to an Azure VM</summary>

```mermaid
flowchart LR
  Dev[Developer] --> Repo[Azure Repos] --> Build[Build] --> Test[Test] --> Deploy[Deploy]
  KV[Key Vault] -.->|secrets| Deploy
  Deploy --> VM[Linux VM with Nginx]
  User[Users] --> VM
  VM -.-> Mon[Azure Monitor]
```

</details>

<details>
<summary><b>Azure Landing Zone with Terraform</b> · 🟡 Planned<br/>Landing Zone-inspired networking, identity and monitoring</summary>

```mermaid
flowchart TB
  TF[Terraform] --> RG
  Entra[Entra ID] -->|RBAC| RG
  subgraph RG[Resource Group]
    subgraph VNet[Virtual Network]
      App[App subnet VM]
      Mgmt[Management subnet VM]
    end
    KV[Key Vault]
    Mon[Azure Monitor]
  end
  Mgmt -->|SSH| App
  App -->|managed identity| KV
  App -.->|logs| Mon
```

</details>

<details>
<summary><b>LLM RAG Knowledge Assistant</b> · 🟡 Planned<br/>Document Q&amp;A with source citations</summary>

```mermaid
flowchart LR
  Doc[Documents] --> Chunk[Chunking] --> Emb[Embeddings] --> DB[(Vector DB)]
  User[User] --> UI[Streamlit] --> API[FastAPI]
  API -->|search| DB
  DB -->|top chunks| API
  API --> LLM[LLM] --> Ans[Cited answer]
```

</details>

<details>
<summary><b>MCP AI DevOps Agent</b> · 🟡 Planned<br/>Read-only DevOps insights through MCP tools</summary>

```mermaid
flowchart LR
  User[User] <--> Agent[AI Agent] <--> LLM[LLM]
  Agent <--> Client[MCP Client] <--> Server[MCP Server]
  Server --> ADO[Azure DevOps API]
  Server --> Mon[Azure Monitor API]
```

</details>

---

## 💼 Professional Experience

**DevOps Apprentice · HAL, Lucknow** (Jan 2025 – Jan 2026)

- Practical exposure to Azure Landing Zone
- Worked with Azure DevOps: Repos, Pipelines and Boards
- Worked with Azure VMs, Virtual Network, Key Vault, Monitor and Microsoft Entra ID
- Used Terraform for Infrastructure as Code

**SEO & Digital Marketing** (6 months)

- SEO for doctors' websites; work for international delivery and property dealer clients
- Website and social media optimisation to improve online presence

**Education:** MCA (expected July 2027) · BSc (July 2023)

---

## 🤖 Currently Exploring AI

*Learning areas, not yet professional experience.*

![Agentic AI](https://img.shields.io/badge/Exploring-Agentic%20AI-6d28d9?style=flat-square)
![LLMs](https://img.shields.io/badge/Exploring-LLMs-6d28d9?style=flat-square)
![RAG](https://img.shields.io/badge/Exploring-RAG-6d28d9?style=flat-square)
![MCP](https://img.shields.io/badge/Exploring-MCP-6d28d9?style=flat-square)
![AI Automation](https://img.shields.io/badge/Exploring-AI%20Automation-6d28d9?style=flat-square)

---

## 📫 Contact

**Email:** [shweta706@gmail.com](mailto:shweta706@gmail.com) · **LinkedIn:** [shweta-sharma](https://www.linkedin.com/in/shweta-sharma-2606a7418) · **GitHub:** [Shwetaa82](https://github.com/Shwetaa82)
