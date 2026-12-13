<div align="center">

<img src="./assets/banner.svg" alt="Shweta Sharma, Azure DevOps Engineer" width="100%" />

### Azure DevOps Engineer | Azure Cloud Infrastructure | Azure Landing Zone | CI/CD | Terraform | Exploring Agentic AI & LLMs

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-3b82f6?style=for-the-badge)](https://www.linkedin.com/in/shweta-sharma-2606a7418)
[![Email](https://img.shields.io/badge/Email-Say%20hello-a855f7?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shweta706@gmail.com)

</div>

---

## 👩‍💻 About Me

I'm a DevOps engineer from Lucknow with **one year of practical experience** on Microsoft Azure. I've worked with Azure Landing Zone, Azure DevOps and Terraform, along with core infrastructure and identity services.

I enjoy automating infrastructure and making delivery repeatable. I'm now exploring how LLMs and agents can support DevOps workflows. I also bring six months of SEO and digital marketing experience.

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

## ☁️ Azure Technology Stack

<p align="center"><img src="https://skillicons.dev/icons?i=azure,terraform,git&theme=dark" alt="Azure, Terraform, Git" /></p>

![Landing Zone](https://img.shields.io/badge/Azure-Landing%20Zone-3b82f6?style=flat-square)
![Virtual Machines](https://img.shields.io/badge/Azure-Virtual%20Machines-3b82f6?style=flat-square)
![Virtual Network](https://img.shields.io/badge/Azure-Virtual%20Network-3b82f6?style=flat-square)
![Key Vault](https://img.shields.io/badge/Azure-Key%20Vault-3b82f6?style=flat-square)
![Entra ID](https://img.shields.io/badge/Microsoft-Entra%20ID-3b82f6?style=flat-square)

## ⚙️ DevOps Tools

![Azure DevOps](https://img.shields.io/badge/Azure-DevOps-22d3ee?style=flat-square)
![Azure Repos](https://img.shields.io/badge/Azure-Repos-22d3ee?style=flat-square)
![Azure Pipelines](https://img.shields.io/badge/Azure-Pipelines-22d3ee?style=flat-square)
![Azure Boards](https://img.shields.io/badge/Azure-Boards-22d3ee?style=flat-square)
![Git](https://img.shields.io/badge/Git-Version%20Control-22d3ee?style=flat-square&logo=git&logoColor=white)

## 🏗️ Infrastructure as Code

![Terraform](https://img.shields.io/badge/Terraform-IaC-a855f7?style=flat-square&logo=terraform&logoColor=white)

## 📈 Monitoring & Observability

![Azure Monitor](https://img.shields.io/badge/Azure-Monitor-3b82f6?style=flat-square)

---

## 🤖 Currently Exploring AI

*Learning areas, not yet professional experience.*

![Agentic AI](https://img.shields.io/badge/Exploring-Agentic%20AI-6d28d9?style=flat-square)
![LLMs](https://img.shields.io/badge/Exploring-LLMs-6d28d9?style=flat-square)
![RAG](https://img.shields.io/badge/Exploring-RAG-6d28d9?style=flat-square)
![MCP](https://img.shields.io/badge/Exploring-MCP-6d28d9?style=flat-square)
![AI Automation](https://img.shields.io/badge/Exploring-AI%20Automation-6d28d9?style=flat-square)

---

## 🚀 Featured Projects

| Project | What it will demonstrate | Status |
|---|---|---|
| `azure-devops-cicd-automation` | Build, test and deploy to an Azure VM with YAML pipelines | 🟡 Planned |
| `azure-landing-zone-terraform` | Landing Zone-inspired networking, identity and monitoring | 🟡 Planned |
| `llm-rag-knowledge-assistant` | Document Q&A with retrieval and source citations | 🟡 Planned |
| `mcp-ai-devops-agent` | Read-only DevOps insights through MCP tools | 🟡 Planned |

---

## Project Architecture (Planned)
### 1. Azure DevOps CI/CD Automation
```mermaid
flowchart LR
    Dev[Developer] -->|git push| Repo[Azure Repos]
    subgraph Pipeline["Azure Pipelines"]
        Build[Build] --> Test[Test] --> Art[(Artifact)] --> Deploy[Deploy]
    end
    Repo --> Build
    KV[Azure Key Vault] -.->|secrets| Deploy
    subgraph VM["Azure Linux VM"]
        Nginx[Nginx] --> App[FastAPI app]
    end
    Deploy --> App
    User[Users] --> Nginx
    VM -.->|metrics and logs| Mon[Azure Monitor]
```
### 2. Azure Landing Zone with Terraform
```mermaid
flowchart TB
    TF[Terraform] -->|state| State[(Azure Storage)]
    TF -->|provisions| RG
    Entra[Microsoft Entra ID] -->|RBAC| RG
    subgraph RG["Resource Groups"]
        subgraph VNet["Virtual Network"]
            subgraph AppNet["App subnet with NSG"]
                AppVM[Application VM]
            end
            subgraph MgmtNet["Management subnet with NSG"]
                MgmtVM[Management VM]
            end
        end
        KV[Key Vault]
        LAW[Azure Monitor and Log Analytics]
    end
    MgmtVM -->|SSH| AppVM
    AppVM -->|managed identity| KV
    AppVM -.->|logs| LAW
```
### 3. LLM RAG Knowledge Assistant
```mermaid
flowchart LR
    subgraph Ingest["Document ingestion"]
        Doc[PDF DOCX TXT MD] --> Load[Text extraction] --> Chunk[Chunking] --> Emb1[Embedding model]
    end
    Emb1 --> DB[(ChromaDB)]
    subgraph Query["Question answering"]
        User[User] --> UI[Streamlit] --> API[FastAPI] --> Emb2[Embedding model]
        Ctx[Context builder] --> LLM[LLM] --> Ans[Answer with citations]
    end
    Emb2 -->|similarity search| DB
    DB -->|top chunks| Ctx
    Ans --> UI
```
### 4. MCP AI DevOps Agent
```mermaid
flowchart LR
    User[User] <--> Agent[AI Agent on FastAPI]
    Agent <--> LLM[LLM]
    Agent <--> Client[MCP Client]
    Client <-->|MCP protocol| Server[MCP Server]
    subgraph Tools["Read-only tools"]
        T1[Pipeline and build status]
        T2[Repository info]
        T3[Logs and metrics]
    end
    Server --> T1 & T2 & T3
    T1 & T2 --> ADO[Azure DevOps API]
    T3 --> Mon[Azure Monitor API]
```## 📊 GitHub Activity

<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=Shwetaa82&show_icons=true&theme=tokyonight&hide_border=true&hide_rank=true" alt="GitHub statistics" />

<img src="https://streak-stats.demolab.com?user=Shwetaa82&theme=tokyonight&hide_border=true" alt="GitHub streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Shwetaa82&theme=tokyo-night&hide_border=true" alt="Contribution graph" width="100%" />

</div>

---

## 📫 Contact

**Email:** [shweta706@gmail.com](mailto:shweta706@gmail.com) · **LinkedIn:** [shweta-sharma](https://www.linkedin.com/in/shweta-sharma-2606a7418) · **GitHub:** [Shwetaa82](https://github.com/Shwetaa82)
