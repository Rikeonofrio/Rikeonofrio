<div align="center">

# Henrique Onofrio

**Software Engineer**

[LinkedIn](https://linkedin.com/in/henriqueonofrioo) · [Email](mailto:rikedevonofrio@gmail.com) · [Português](#português)

</div>

I design internal tools, build the services behind them, and run the Linux servers they live on. My favorite engineering challenge is **getting more work done with limited CPU and memory**.

My background is in data analysis and dashboard design. These days, I also work on everything that happens before a number lands on a chart. I talk to the people who use the system, design the admin interface, write the data pipelines, and plan how the application will run in production.

## What I build

- **Internal applications** — I brought four systems into a single dashboard so operators could spot devices that stopped reporting, check recent events, and investigate without switching tools.
- **Data platforms** — I built concurrent ETL pipelines in Go and a Django reporting platform that reads from multiple PostgreSQL databases, with separate permissions for each module.
- **Integrations** — I automated the process of matching freight invoices to trips. In a separate fleet sync, I switched to a paginated API response that already included the chassis number, saving **one request per vehicle on every run**.
- **Infrastructure** — I set up Linux servers, plan which services share a host, configure networking, and manage container deployments on local infrastructure and AWS EC2.
- **AI tools** — I build applications that run models locally with Ollama or call the Gemini and DeepSeek APIs. In one pipeline, the model matches requirements to evidence in a document. Python validates each reference and calculates the score. I also use AI to compare implementations, review code, and design tests.

## Outside work

**Pentesting and OSINT** are the two subjects I keep coming back to. I enjoy testing how web applications enforce permissions and writing tools that connect public records with geographic data. My next projects will focus on security research, large-scale data analysis, and AI tools for working with those datasets.

I'm new to **hardware hacking**. Right now I'm learning to identify flash chips, read pinouts, and understand how firmware is stored and accessed over SPI.

## Português

Desenho ferramentas internas, desenvolvo os serviços por trás delas e administro os servidores Linux onde tudo roda. Gosto especialmente de **extrair mais desempenho de servidores com pouca CPU e memória**.

Já trabalhei com análise de dados e criação de dashboards. Hoje também cuido de tudo que acontece antes de um número aparecer no gráfico. Converso com quem usa o sistema, desenho as telas de administração, desenvolvo os fluxos de dados e planejo como a aplicação vai rodar em produção.

### O que já construí

- **Aplicações internas** — Reuni quatro sistemas em um painel para a equipe identificar dispositivos que pararam de transmitir, consultar eventos recentes e investigar o problema na mesma tela.
- **Plataformas de dados** — Desenvolvi pipelines ETL concorrentes em Go e uma plataforma de relatórios em Django que consulta vários bancos PostgreSQL, com permissões por módulo.
- **Integrações** — Automatizei a associação de notas fiscais às viagens. Em outra integração, passei a buscar o chassi na própria listagem paginada da API e eliminei **uma requisição por veículo a cada sincronização**.
- **Infraestrutura** — Configuro servidores Linux, defino quais serviços compartilham cada máquina, cuido da rede e gerencio aplicações em containers em servidores locais e na AWS EC2.
- **Ferramentas de IA** — Desenvolvo aplicações que executam modelos localmente com Ollama ou usam as APIs do Gemini e do DeepSeek. Em um dos fluxos, o modelo associa cada requisito a um trecho do documento. O código em Python valida as referências e calcula a pontuação. Também uso IA para comparar implementações, revisar código e elaborar testes.

### Fora do trabalho

**Pentest e OSINT** são os assuntos que mais estudo por prazer. Gosto de investigar como aplicações web controlam permissões e de criar ferramentas que cruzam registros públicos com dados geográficos. Meus próximos projetos vão explorar pesquisa em segurança, análise de grandes volumes de dados e ferramentas de IA para trabalhar com esses dados.

Estou começando em **hardware hacking**. Por enquanto, estudo como identificar chips de memória flash, interpretar a pinagem e entender como o firmware fica armazenado e pode ser lido via SPI.

## Toolkit · Tecnologias

![Python, Go, JavaScript, Node.js, PostgreSQL](https://skillicons.dev/icons?i=python,go,js,nodejs,postgres&theme=dark)

| Code · Código | Tools · Ferramentas |
| :--- | :--- |
| Languages · Linguagens | Python, Go, JavaScript, SQL |
| Additional experience · Experiência adicional | Java, Bash |
| Backend | Django, Flask, FastAPI, Node.js, REST, webhooks, OAuth 2.0, JWT |
| Interfaces | HTML, CSS, JavaScript, dashboards, admin panels |
| Data · Dados | PostgreSQL, PostGIS, MySQL, pandas, ETL, Looker Studio |
| Local AI · IA local | Ollama, Qwen2.5, streaming, thread limits, context windows |
| Model APIs · APIs de modelos | Gemini, DeepSeek |
| Structured outputs · Saídas estruturadas | JSON Schema, response validation |
| NLP · Linguagem natural | Few-shot prompting, text classification, search term extraction |

![Linux, Arch Linux, Docker, AWS, GitHub Actions](https://skillicons.dev/icons?i=linux,arch,docker,aws,githubactions&theme=dark)

| Systems · Sistemas | Tools · Ferramentas |
| :--- | :--- |
| Infrastructure · Infraestrutura | Linux, AWS EC2, Docker, Docker Compose, VPN |
| Automation · Automação | Git, GitHub Actions, cron, shell scripts |
| IoT | Telemetry and connectivity · Telemetria e conectividade |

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
