<h1 align="center">Olá, eu sou o Rafael Andrade 👋</h1>

<p align="center">
  <b>Engenheiro de IA em formação</b> · Desenvolvedor Full Stack Pleno
</p>

<p align="center">
  Agentes com LangGraph · AIOps · RAG · Guardrails · MCP · Microsserviços
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafaelandradesiqueira"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://rafaeldeandradesiqueira.com.br"><img src="https://img.shields.io/badge/Portfólio-rafaeldeandradesiqueira.com.br-22C55E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfólio"/></a>
</p>

---

### 🧑‍💻 Sobre mim

Desenvolvo software profissionalmente desde **2022**. Comecei construindo APIs e microsserviços e hoje estou me tornando **engenheiro de IA**, levando para os sistemas com LLM a mesma disciplina que aprendi no back-end: arquitetura, testes, segurança e observabilidade.

- 🎓 Bacharel em **Ciência da Computação**, com TCC em visão computacional (CNNs para detectar rachaduras)
- 🤖 Pós-graduação em **Engenharia de IA Aplicada** — UniPDS *(em andamento)*
- 🚨 Meu foco atual é **AIOps**: agentes que investigam incidentes de produção com evidência e humano no circuito
- 🧠 Construo **agentes com LangGraph**, **RAG**, **guardrails contra prompt injection** e integrações via **MCP**
- 🤝 Aberto a oportunidades em **Engenharia de IA** e desenvolvimento **full stack**

---

### 🧠 Como eu construo com IA

- **O LLM interpreta, o código decide.** O modelo entende o pedido e escreve a resposta. A regra de negócio fica em código determinístico, então uma alucinação não vira consulta marcada nem reembolso errado.
- **Humano no circuito para o que é irreversível.** O agente investiga e propõe; quem executa é código, depois de uma aprovação que deixa de valer se o plano mudar.
- **Saída estruturada e validada.** Toda resposta do modelo passa por um schema Zod antes de entrar no estado do grafo.
- **Segurança fora do prompt.** Guardrail com modelo classificador antes do agente, *fail-closed*, dados externos tratados como não confiáveis e banco em modo somente leitura.
- **Engenharia de verdade em volta do modelo.** Prompts versionados como código, testes E2E com LLM real, avaliação com cenários reproduzíveis e tracing com LangSmith.

---

### 🛠️ Stack

**IA & LLMs**

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP"/>
  <img src="https://img.shields.io/badge/OpenRouter-6566F1?style=for-the-badge&logo=openrouter&logoColor=white" alt="OpenRouter"/>
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j"/>
  <img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector"/>
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod"/>
</p>

<img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow" alt="Machine Learning"/>

**Back-end**

<img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,php,laravel,ts,js" alt="Back-end"/>

**Front-end**

<img src="https://skillicons.dev/icons?i=react,vue,html,css,tailwind" alt="Front-end"/>

**Bancos de dados & Mensageria**

<img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,rabbitmq" alt="Bancos de dados"/>

**Infra, Observabilidade & Ferramentas**

<img src="https://skillicons.dev/icons?i=docker,aws,prometheus,grafana,git,github,gitlab" alt="Infra"/>

---

### 🚀 Projetos em destaque

#### 🚨 AIOps Commander

<p align="center">
  <b>Um plantonista de IA que investiga o incidente, prova a causa e só corrige com o seu "ok".</b>
</p>

<p align="center">
  <a href="https://github.com/RafaelAndradeSiqueira/Aiops">
    <img src="https://raw.githubusercontent.com/RafaelAndradeSiqueira/Aiops/main/docs/images/investigation-diagnosis.png" width="850" alt="AIOps Commander: diagnóstico conclusivo, hipóteses ranqueadas e o feed ao vivo dos agentes"/>
  </a>
  <br>
  <sub>Deadlock diagnosticado com 3 evidências de 3 fontes independentes. À direita, cada ferramenta que os agentes chamaram, ao vivo.</sub>
</p>

<p align="center">
  <a href="https://rafaeldeandradesiqueira.com.br/aiops/"><img src="https://img.shields.io/badge/Demo_ao_vivo-Abrir-22C55E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Demo ao vivo"/></a>
  <a href="https://github.com/RafaelAndradeSiqueira/Aiops"><img src="https://img.shields.io/badge/Código-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Código no GitHub"/></a>
  <br>
  <sub>Login de demonstração: <code>demo@aiops.local</code> / <code>demo1234</code></sub>
</p>

São 3h da manhã e o checkout começou a devolver erro 500. Em vez de o plantonista abrir seis abas (Grafana, Loki, GitHub, Sentry, banco, canal do time), o **AIOps Commander** coloca **quatro agentes especialistas** para investigar logs, métricas, deploys e banco **em paralelo**, entrega um diagnóstico em que **cada hipótese cita a evidência que a sustenta** e deixa o plano de correção pronto, **esperando aprovação humana**.

- 🔎 **Diagnóstico com prova, não com palpite.** Cada hipótese cita IDs de evidência, checados de forma determinística. Referência inventada pelo modelo é descartada.
- 🛑 **A IA não executa nada.** Os agentes só recebem ferramentas MCP de leitura. A correção roda em código, depois de uma aprovação presa ao hash SHA-256 do plano.
- ✅ **Verifica antes de comemorar.** Depois de executar, mede a taxa de erro e o health check de novo antes de marcar o incidente como `RESOLVED`.
- 🧠 **Memória de incidentes** com pgvector, **multi-tenant** com RBAC e **trilha de auditoria** completa.
- 🧪 **Laboratório com 8 falhas reais** (deadlock, pool esgotado, deploy com regressão, CPU alta…) disparadas com um clique.
- 📏 **Números honestos.** 64 testes (unitários, API, integração e E2E) e avaliação nos 8 cenários: 5/8 diagnósticos corretos com **0 falsos positivos**. Quando não tem certeza, ele não age.

<details>
<summary><b>Como funciona por dentro</b></summary>
<br>

```mermaid
flowchart LR
    A[Incidente] --> B[Supervisor]
    B --> C1[Logs] & C2[Métricas] & C3[Deploys] & C4[Banco]
    C1 & C2 & C3 & C4 --> D[Root Cause Analyst]
    D --> E{Validação<br/>determinística}
    E -- evidência insuficiente --> B
    E -- diagnóstico --> F[Recovery Planner<br/>catálogo fechado]
    F --> G[/Aprovação humana<br/>presa ao hash/]
    G --> H[Executa e verifica]
```

</details>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph.js-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/MCP-7_servidores-6E56CF?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"/>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white" alt="BullMQ"/>
  <img src="https://img.shields.io/badge/Postgres-pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="Postgres + pgvector"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Loki"/>
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/>
</p>

#### 🤖 Agentes & LLMs

| Projeto | Descrição | Stack |
|---|---|---|
| [**Sales Analytics Reporter**](https://github.com/RafaelAndradeSiqueira/sales-analytics-reporter) | Agente que responde perguntas sobre vendas em português gerando consultas Cypher no Neo4j, com um guard que barra perguntas fora de escopo | TypeScript · LangGraph · Neo4j |
| [**Prompt Injection x GuardRail**](https://github.com/RafaelAndradeSiqueira/Prompt-injection-x-GuardRail) | Agente com ferramentas MCP que cai em prompt injection e passa a ser protegido por um modelo classificador de segurança | TypeScript · LangGraph · MCP |
| [**Agente de Agendamento Médico**](https://github.com/RafaelAndradeSiqueira/Medical-Appointment---Ia-engineering) | Agente que entende o paciente em linguagem natural e agenda ou cancela consultas | TypeScript · LangGraph · Fastify |
| [**Cheiro Agradável**](https://github.com/RafaelAndradeSiqueira/Cheiro-Agradavel-Recomendador-de-Perfumes) | Recomendador de perfumes por similaridade com ranking híbrido; a LLM só explica o resultado, com barreira anti-alucinação | TypeScript · pgvector · OpenRouter |
| [**Reembolso de Viagens**](https://github.com/RafaelAndradeSiqueira/Reembolso-de-Viagens) | Sistema em produção que calcula o reembolso de viagens do mês com IA e confere a conta no backend · [abrir](https://reembolso-viagens.vercel.app) | Laravel · Vue · OpenRouter |
| [**First-Rag — A Arte da Guerra**](https://github.com/RafaelAndradeSiqueira/First-Rag---A-Arte-da-Guerra) | RAG (Retrieval-Augmented Generation) que responde perguntas sobre o livro *A Arte da Guerra* | TypeScript · LangChain · Neo4j |
| [**Chat Bot c/ LangChain**](https://github.com/RafaelAndradeSiqueira/Chat-Bot-c-LangChain) | Estudo de LangGraph sem LLM: um grafo que converte texto em binário e vice-versa | TypeScript · LangGraph |

#### 🔌 MCP (Model Context Protocol)

| Projeto | Descrição | Stack |
|---|---|---|
| [**MCP em APIs legadas**](https://github.com/RafaelAndradeSiqueira/mcp-legacy-api-reference) | Projeto referência: uma API REST legada vira ferramenta de agente de IA via MCP, sem alterar uma linha do legado. Testes E2E e CI | TypeScript · MCP SDK · Fastify · MongoDB |
| [**Multiple MCP Tools**](https://github.com/RafaelAndradeSiqueira/Multiple-MCP-Tools) | Mande um CSV e uma pergunta: o agente importa no MongoDB, consulta e escreve o relatório com números que vêm do banco | TypeScript · MCP · MongoDB |
| [**MCP Encrypter**](https://github.com/RafaelAndradeSiqueira/Server-MCP-Encrypter) | Servidor MCP pequeno e testado de ponta a ponta para aprender tools, resources e prompts | TypeScript · MCP SDK |

#### 👁️ Machine Learning & Visão Computacional

| Projeto | Descrição | Stack |
|---|---|---|
| [**DuckHunt JS Hack**](https://github.com/RafaelAndradeSiqueira/DuckHunt-JS-Hack) | Modelo de visão (YOLOv5n) rodando no navegador que detecta os patos e joga DuckHunt sozinho | JavaScript · TensorFlow.js |
| [**E-commerce Recommendation**](https://github.com/RafaelAndradeSiqueira/E-commerce-Recommendation-Rede-Neural) | Rede neural treinada no navegador para recomendar produtos | JavaScript · TensorFlow.js |
| [**TCC — Análise de Rachaduras**](https://github.com/RafaelAndradeSiqueira/TCC---Analise-de-Rachaduras---Modelos-CNN) | Detecção de rachaduras com CNNs (AlexNet e InceptionV4) | Python · PyTorch |

#### 🧱 Back-end & Full Stack

| Projeto | Descrição | Stack |
|---|---|---|
| [**MicroServices NestJS**](https://github.com/RafaelAndradeSiqueira/MicroServices-NestJs) | Dois microsserviços NestJS conversando por RabbitMQ, com logs estruturados, métricas e tracing distribuído | TypeScript · NestJS · RabbitMQ |
| [**Recados NestJS + React**](https://github.com/RafaelAndradeSiqueira/Recados-Nestjs-React) | Aplicação full stack de gerenciamento de recados | NestJS · React |

---

<p align="center">
  <i>“LLM para interpretar, código para decidir, humano para aprovar, testes para confiar.”</i>
</p>
