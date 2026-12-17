<div align="center">

# Henrique Onofrio

**Software Engineer**

![Go](https://img.shields.io/badge/Go-12647A?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-30669A?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-315478?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-345477?style=flat-square&logo=postgresql&logoColor=white) ![Django](https://img.shields.io/badge/Django-126044?style=flat-square&logo=django&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-1767B0?style=flat-square&logo=docker&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-924900?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-292E36?style=flat-square&logo=linux&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-313B49?style=flat-square&logo=ollama&logoColor=white) ![Git](https://img.shields.io/badge/Git-B33B27?style=flat-square&logo=git&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://linkedin.com/in/henriqueonofrioo) [![Email](https://img.shields.io/badge/Email-AB3434?style=flat-square&logo=gmail&logoColor=white)](mailto:rikedevonofrio@gmail.com)

**AI & Agent Engineering · IA e engenharia de agentes**  
`Ollama` · `Gemini API` · `DeepSeek API`  
Exploring · Em estudo — `LangGraph` · `PydanticAI`

[Português](#português)

</div>

I build internal tools and custom software products for clients. I work across the full development process, from gathering business and technical requirements to designing interfaces and writing the code behind them.

I build KPI dashboards, create reports, and add features to existing platforms. I also clean, standardize, and analyze the data behind these tools.

I focus on building lightweight applications that run well on small servers, making efficient use of the available CPU and memory.

---

## What I've built

### Backend engineering and distributed systems

- Built concurrent services in **Go** and APIs in **Python** with **Django** and **FastAPI**. Implemented session management and per-module permissions across multiple databases.
- Reworked a fleet sync to read VINs directly from paginated responses. For 15,000 vehicles, that removes **15,000 individual API calls per full sync**.

### Data engineering and analytics

- Built concurrent **Go** pipelines to ingest telemetry into **PostgreSQL** and used **PostGIS** to analyze location data.
- Cleaned and matched records from different sources, including audit logs and public datasets. Wrote **SQL** queries for operational dashboards and KPI reports.

### AI applications and automation

- Ran local inference with **Ollama** and integrated the **Gemini** and **DeepSeek** APIs. Built a **Python** pipeline that matches document passages to requirements, validates references, and calculates a score.
- Used **JSON Schema** to constrain model responses and reject incomplete results. I also use AI to review code and design tests.

### Internal tools and observability

- Combined **4 systems in one dashboard** using **Flask** and **JavaScript**. Operators can spot devices that stopped transmitting and check their latest events in the same view.
- Built admin interfaces with **React** and **TypeScript** and automated freight invoice matching with **FastAPI**.

### Infrastructure, DevOps and security

- Managed **Linux** servers on premises and on **AWS EC2**, deployed services with **Docker Compose**, and configured network tunnels and scheduled jobs.
- Tested API access controls and built **OSINT** tools to cross-reference public records with geographic data.

---

## Outside work

**Pentesting and OSINT** are the two subjects I keep coming back to. I enjoy testing how web applications enforce permissions and writing tools that connect public records with geographic data. My next projects will focus on security research, large-scale data analysis, and AI tools for working with those datasets.

I'm new to **hardware hacking**. Right now I'm learning to identify flash chips, read pinouts, and understand how firmware is stored and accessed over SPI.

---

## Português

Desenvolvo ferramentas internas e produtos de software sob medida para clientes. Cuido de todo o processo, desde o levantamento dos requisitos de negócio e das especificações técnicas até o desenho das interfaces e a implementação de cada funcionalidade.

Crio painéis para acompanhar KPIs, desenvolvo relatórios e adiciono funcionalidades a plataformas existentes. Também faço a limpeza, a padronização e a análise dos dados que alimentam essas ferramentas.

Priorizo aplicações leves que rodem bem em servidores pequenos e aproveitem ao máximo a memória e a capacidade de processamento disponíveis.

---

### O que já construí

#### Engenharia de Backend & Sistemas Distribuídos

- **APIs & Microsserviços de Alta Concorrência:** Desenvolvi APIs e serviços em **Go** e **Python (Django/FastAPI)** focados em baixa latência, arquitetura modular e eficiência no consumo de memória/CPU em servidores enxutos.
- **Sistemas de Permissão & Multi-tenancy:** Implementei controles de acesso granulares (RBAC/ABAC) e controle de sessões em aplicações corporativas integradas a múltiplos bancos de dados.
- **Otimização de Performance & Redução de Overhead:** Otimizei integrações com APIs de terceiros, reestruturando rotinas de paginação e paginação paralela para eliminar redundâncias (como reduzir requisições pontuais a cada ciclo de sincronização).

#### Engenharia de Dados & Pipelines (ETL)

- **Pipelines Concorrentes de Ingestão:** Criei pipelines de ETL de alta vazão em **Go** para processamento e ingestão de dados em tempo real em bancos **PostgreSQL**.
- **Sanitização e Cruzamento de Dados Heterogêneos:** Desenvolvi rotinas de limpeza, padronização e cruzamento de grandes volumes de dados (logs de auditoria, geolocalização, registros públicos e sistemas legados).
- **Relatórios Analíticos & Business Intelligence:** Estruturei queries complexas e visualizações de dados para alimentar dashboards executivos e operacionais.

#### Aplicações de IA & Automação Inteligente

- **Integração de LLMs Locais & Privados:** Desenvolvi aplicações com **Ollama** para execução de modelos de linguagem (LLMs) em infraestrutura própria, garantindo privacidade de dados e custo zero de API.
- **Engenharia de Prompts & Validação Documental:** Criei pipelines em Python usando APIs da **Gemini** e **DeepSeek** para parsing automatizado, extração de requisitos em contratos/documentos e cálculo de pontuações de conformidade.
- **Automações de Código & Testes:** Implementei ferramentas de análise sintática e revisão automatizada de código utilizando IA.

#### Painéis Internos, Observabilidade & Ferramentas de Suporte

- **Plataformas de Tela Única (Single Pane of Glass):** Consolidei múltiplos sistemas legados e fragmentados em painéis unificados para equipes de suporte (N1/N2) investigarem incidentes e consultarem telemetria na mesma interface.
- **Monitoramento & Diagnóstico Operacional:** Criei ferramentas de acompanhamento de status de dispositivos em tempo real, gerando alertas e diagnósticos automatizados de falhas de transmissão.

#### Infraestrutura, DevOps & Segurança

- **Ambientes Conteinerizados & Cloud:** Configurei e gerenciei servidores **Linux** (on-premise e **AWS EC2**) utilizando **Docker** e **Docker Compose** para orquestração simples e resiliente.
- **Segurança Web & Auditoria de Permissões:** Desenvolvi ferramentas autorais para Pentest, análise de autorização em APIs e projetos de **OSINT** para cruzamento de dados públicos com mapeamento geoespacial.
- **Hardware & Firmware Analysis (Projetos de Pesquisa):** Leitura e análise de memória flash e firmwares via protocolo **SPI**, explorando segurança em nível de hardware.

---

### Fora do trabalho

**Pentest e OSINT** são os assuntos que mais estudo por prazer. Gosto de investigar como aplicações web controlam permissões e de criar ferramentas que cruzam registros públicos com dados geográficos. Meus próximos projetos vão explorar pesquisa em segurança, análise de grandes volumes de dados e ferramentas de IA para trabalhar com esses dados.

Estou começando em **hardware hacking**. Por enquanto, estudo como identificar chips de memória flash, interpretar a pinagem e entender como o firmware fica armazenado e pode ser lido via SPI.

---

## Toolkit · Tecnologias

| Code · Código | Tools · Ferramentas |
| :--- | :--- |
| Languages · Linguagens | Go, Python, SQL, TypeScript, JavaScript |
| Additional experience · Experiência adicional | Java, Bash |
| Backend | Django, Flask, FastAPI, Node.js, REST, webhooks, OAuth 2.0, JWT |
| Interfaces | React, TypeScript, Vite |
| Data · Dados | PostgreSQL, PostGIS, MySQL, SQLite, psycopg2, pandas, ETL, Looker Studio |
| Local AI · IA local | Ollama, Qwen2.5, streaming, thread limits, context windows |
| Model APIs · APIs de modelos | Gemini, DeepSeek |
| Structured outputs · Saídas estruturadas | JSON Schema, response validation |
| NLP · Linguagem natural | Few-shot prompting, text classification, search term extraction |

| Systems · Sistemas | Tools · Ferramentas |
| :--- | :--- |
| Infrastructure · Infraestrutura | Linux, AWS EC2, Docker, Docker Compose, VPN, network tunneling |
| Automation · Automação | Git, GitHub Actions, cron, shell scripts, Chrome, Chef |
| IoT | ESP32, Arduino, telemetria e conectividade |

---

### My daily driver · Minha máquina

```text
$ fastfetch

  Laptop    Acer Nitro V 15 · ANV15-52
  CPU       Intel Core i9-13900H
  GPU       NVIDIA GeForce RTX 4060 Laptop
  RAM       16 GB
  SSD       512 GB NVMe
  OS        Arch Linux
  WM        Hyprland
```

*I use Arch, btw.*
