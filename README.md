<h1 align="center">Olá, eu sou o Rafael Andrade 👋</h1>

<p align="center">
  <b>Engenheiro de IA em formação</b> · Desenvolvedor Full Stack Pleno
</p>

<p align="center">
  Agentes com LangGraph · RAG · Guardrails · MCP · Microsserviços
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafaelandradesiqueira"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>  <img src="https://komarev.com/ghpvc/?username=RafaelAndradeSiqueira&style=for-the-badge&color=blueviolet&label=Visitas" alt="Visitas"/>
</p>

---

### 🧑‍💻 Sobre mim

Desenvolvo software profissionalmente desde **2022**. Comecei construindo APIs e microsserviços e hoje estou me tornando **engenheiro de IA**, levando para os sistemas com LLM a mesma disciplina que aprendi no back-end: arquitetura, testes, segurança e observabilidade.

- 🎓 Bacharel em **Ciência da Computação**, com TCC em visão computacional (CNNs para detectar rachaduras)
- 🤖 Pós-graduação em **Engenharia de IA Aplicada** — UniPDS *(em andamento)*
- 🧠 Construo **agentes com LangGraph**, **RAG**, **guardrails contra prompt injection** e integrações via **MCP**
- ⚡ Uso **Claude Code** e MCP no meu fluxo de desenvolvimento
- 🤝 Aberto a oportunidades em **Engenharia de IA** e desenvolvimento **full stack**

---

### 🧠 Como eu construo com IA

- **O LLM interpreta, o código decide.** O modelo entende o pedido e escreve a resposta. A regra de negócio fica em código determinístico, então uma alucinação não vira consulta marcada nem reembolso errado.
- **Saída estruturada e validada.** Toda resposta do modelo passa por um schema Zod antes de entrar no estado do grafo.
- **Segurança fora do prompt.** Guardrail com modelo classificador antes do agente, *fail-closed*, e banco em modo somente leitura.
- **Engenharia de verdade em volta do modelo.** Prompts versionados como código, testes E2E com LLM real e tracing com LangSmith.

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
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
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

#### 🤖 Agentes & LLMs

| Projeto | Descrição | Stack |
|---|---|---|
| [**Sales Analytics Reporter**](https://github.com/RafaelAndradeSiqueira/sales-analytics-reporter) | Agente que responde perguntas sobre vendas em português gerando consultas Cypher no Neo4j, com um guard que barra perguntas fora de escopo | TypeScript · LangGraph · Neo4j |
| [**Prompt Injection x GuardRail**](https://github.com/RafaelAndradeSiqueira/Prompt-injection-x-GuardRail) | Agente com ferramentas MCP que cai em prompt injection e passa a ser protegido por um modelo classificador de segurança | TypeScript · LangGraph · MCP |
| [**Agente de Agendamento Médico**](https://github.com/RafaelAndradeSiqueira/Medical-Appointment---Ia-engineering) | Agente que entende o paciente em linguagem natural e agenda ou cancela consultas | TypeScript · LangGraph · Fastify |
| [**Chat Bot c/ LangChain**](https://github.com/RafaelAndradeSiqueira/Chat-Bot-c-LangChain) | Grafo em LangGraph que converte texto em binário e vice-versa, sem usar LLM | TypeScript · LangGraph |
| [**Reembolso de Viagens**](https://github.com/RafaelAndradeSiqueira/Reembolso-de-Viagens) | Sistema em produção que calcula o reembolso de viagens do mês com IA e confere a conta no backend · [abrir](https://reembolso-viagens.vercel.app) | Laravel · Vue · OpenRouter |
| [**First-Rag — A Arte da Guerra**](https://github.com/RafaelAndradeSiqueira/First-Rag---A-Arte-da-Guerra) | RAG (Retrieval-Augmented Generation) que responde perguntas sobre o livro *A Arte da Guerra* | TypeScript · LangChain · Neo4j |

#### 👁️ Machine Learning & Visão Computacional

| Projeto | Descrição | Stack |
|---|---|---|
| [**DuckHunt JS Hack**](https://github.com/RafaelAndradeSiqueira/DuckHunt-JS-Hack) | Modelo de visão (YOLOv5n) rodando no navegador que detecta os patos e joga DuckHunt sozinho | JavaScript · TensorFlow.js |
| [**E-commerce Recommendation**](https://github.com/RafaelAndradeSiqueira/E-commerce-Recommendation-Rede-Neural) | Rede neural treinada no navegador para recomendar produtos | JavaScript · TensorFlow.js |
| [**TCC — Análise de Rachaduras**](https://github.com/RafaelAndradeSiqueira/TCC---Analise-de-Rachaduras---Modelos-CNN) | Detecção de rachaduras com CNNs (AlexNet e InceptionV4) | Python · PyTorch |

#### 🧱 Back-end & Full Stack

| Projeto | Descrição | Stack |
|---|---|---|
| [**MicroServices NestJS**](https://github.com/RafaelAndradeSiqueira/MicroServices-NestJs) | Arquitetura de microsserviços com NestJS | TypeScript · NestJS |
| [**Recados NestJS + React**](https://github.com/RafaelAndradeSiqueira/Recados-Nestjs-React) | Aplicação full stack de gerenciamento de recados | NestJS · React |

---

<p align="center">
  <i>“LLM para interpretar, código para decidir, testes para confiar.”</i>
</p>
