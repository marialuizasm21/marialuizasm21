# Olá, sou Maria Luiza Moraes

**Growth Intelligence & AI Automation Specialist | Estratégia, Gestão e M&A @ Sympla**

Especialista em otimização de funis de Growth e Lead Generation através do desenvolvimento de **AI Pipelines, orquestração de LLMs e engenharia de dados**. Projetos focados em automatizar o enriquecimento de dados, projetar fluxos investigativos via agentes de inteligência artificial e construir modelos automatizados de segmentação que escalam a produtividade comercial.

---

## My Stack

<div align="left">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=js,py,mysql,regex,github,gcp" alt="My Skills" />
  </a>
</div>
<br>
<div align="left">
  <img src="https://img.shields.io/badge/Claude_AI-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude AI" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/HubSpot_CRM-FF7A59?style=for-the-badge&logo=hubspot&logoColor=white" alt="HubSpot" />
  <img src="https://img.shields.io/badge/Metabase_API-509EE3?style=for-the-badge&logo=metabase&logoColor=white" alt="Metabase" />
  <img src="https://img.shields.io/badge/Prompt_Engineering-FF69B4?style=for-the-badge" alt="Prompt Engineering" />
  <img src="https://img.shields.io/badge/Data_Sanitization-34A853?style=for-the-badge" alt="Data Sanitization" />
</div>

---

## Como transformo dados e IA em receita (Growth & IA Focus)

* **Pipelines de IA e LLMs:** Projeto fluxos ponta a ponta que processam logs caóticos e dados não estruturados de CRMs e canais externos, extraindo inteligência de mercado pura.
* **Enriquecimento Transacional:** Conexão automatizada via APIs e MCP Servers para cruzar comportamento de leads com bancos de dados relacionais em tempo real.
* **Modelos de Segmentação Ativa:** Substituição de critérios subjetivos por motores algorítmicos e temporais (Flags e Triggers) para priorização determinística de abordagens.

---

## Projetos de Destaque (Growth & AI Portfolio)

### 1. [Agente de Inteligência de Mercado Toqan (IA & API Pipeline)](https://github.com/marialuizasm21/ai-qualification-agent)
**Orquestração de LLMs e extração automatizada de dados em tempo real via API**
* **O Desafio:** O processo investigativo de leads consumia de 25 a 40 minutos por produtor. A análise de dados no Metabase era fragmentada, exigindo consultas ID por ID e gerando um gargalo humano de digitação campo a campo.
* **A Solução Tech:** Desenvolvi um agente conversacional alimentado por Prompt Engineering avançado. O agente consome dumps caóticos de logs, aciona via API/MCP Server consultas SQL customizadas no banco de dados e consolida transações de múltiplos IDs simultâneos em uma narrativa de negócios fluida para o time LDR.
* **Impacto de Growth:** **Redução de 50% no tempo de qualificação** (de 40 para 20 minutos por lead). Democratização total de dados transacionais para a operação e eliminação completa da digitação manual.

[![Ver Repositório](https://img.shields.io/badge/Ver_Repositório-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/marialuizasm21/ai-qualification-agent)

---

### 2. [Gatekeeper de Dados (Data Quality & HubSpot Validation)](https://github.com/marialuizasm21/Sistema-import)
**Sistema automatizado de sanitização e análise preditiva de integridade para CRMs**
* **O Desafio:** Inputs humanos geravam dados inconsistentes, CNPJs desformatados, e ausência de campos obrigatórios críticos. Erros só eram detectados pós-importação, quebrando pipelines no HubSpot e gerando horas de retrabalho com data cleansing.
* **A Solução Tech:** Construí uma engine inteligente de validação e processamento em lote em Google Apps Script. O script intercepta a base, aplica máscaras e limpezas via Regex, testa consistência de regras de negócio complexas e retém leads incorretos em loops de correção automática por menções aos responsáveis.
* **Impacto de Growth:** **Zero erros de sincronização e importação no CRM**. Blindagem completa da base de dados e garantia de governança absoluta (Data Quality) na entrada do funil de vendas.

[![Ver Repositório](https://img.shields.io/badge/Ver_Repositório-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/marialuizasm21/Sistema-import)

---

### 3. [Sistema de Classificação de Leads e Requalificação (Modelagem Temporal)](https://github.com/marialuizasm21/lead-classification-system)
**Motor de triagem e cálculo algorítmico de elegibilidade comercial**
* **O Desafio:** Leads desqualificados por faturamento ou timing ficavam abandonados em múltiplas fontes. A equipe perdia o momento ideal de reabordagem comercial por falta de visibilidade e rastreabilidade temporal.
* **A Solução Tech:** Desenvolvi um crawler automatizado que varre e consolida dados de mais de 10 planilhas periféricas em um único repositório. O código utiliza estruturas eficientes de dicionários de dados para eliminar duplicidades cruzadas e aplica algoritmos de cálculo temporal (Date Objects) para classificar de forma preditiva os leads elegíveis para reabordagem pós-maturação.
* **Impacto de Growth:** **Recuperação ativa de leads antes esquecidos**. Integração em background que economiza de 2 a 3 horas semanais por analista e evita que o comercial gaste tempo com leads permanentemente bloqueados.

[![Ver Repositório](https://img.shields.io/badge/Ver_Repositório-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/marialuizasm21/lead-classification-system)

---

### 4. [Sistema Mestre de Qualificação de Leads (Infraestrutura de Funil)](https://github.com/marialuizasm21/sistema-qualificacao-unificado)
**Arquitetura unificada de orquestração de processos baseada em regras de negócio**
* **O Desafio:** Operação comercial fragmentada operando em silos isolados, com permissões restritas, estruturas de dados divergentes e alto risco de prospecção duplicada.
* **A Solução Tech:** Desenvolvi a arquitetura central de governança estrutural de leads. Centralizei as fontes de dados através de automações cross-sheet silenciosas conectadas a um Trigger Unificado. O sistema roda validações de ambiente multicamadas e dispara geradores automáticos de dossiês baseados em lógica condicional fluida.
* **Impacto de Growth:** Estabeleceu a **Fonte Única de Verdade (Single Source of Truth)** da equipe de qualificação. Padronização absoluta de qualidade dos inputs comerciais e sustentação para escala contínua de volume do funil.

[![Ver Repositório](https://img.shields.io/badge/Ver_Repositório-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/marialuizasm21/sistema-qualificacao-unificado)

---

## Impacto Consolidado (Métricas de Negócio)

* **+100 Horas Operacionais Economizadas** através da substituição de fluxos burocráticos por automações inteligentes.
* **50% de Redução de SLA** no tempo de qualificação e enriquecimento de dados de novas oportunidades.
* **100% de Governança sobre Data Quality**, reduzindo falhas de integração no CRM a patamares próximos de zero.
* **Visão Comercial 360°** estabelecida para mais de 1.000+ leads desqualificados e requalificados historicamente.

---

## Entre em contato comigo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maria-luiza-moraes-98a6b22a8/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Marialuizamoraes23@outlook.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/5531993030867)

<br>
<div align="center">
Desenvolvido com foco em eficiência, dados e inteligência artificial
</div>
