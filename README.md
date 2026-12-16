# AIOps Incident Monitor — Observabilidade Inteligente com n8n, RAG e MCP

Protótipo funcional de **AIOps (Artificial Intelligence for IT Operations)** voltado à triagem automatizada de incidentes, diagnóstico fundamentado em documentação técnica (RAG), exposição padronizada de ferramentas operacionais via **Model Context Protocol (MCP)**, supervisão humana (**Human-in-the-Loop**) e registro de telemetria em tempo real.

---

## Problema e Solução

Em ambientes com múltiplas integrações e fluxos automatizados, falhas de API (como `504 Gateway Timeout`, `429 Too Many Requests` ou expiração de tokens OAuth2) exigem diagnóstico rápido sem comprometer a segurança operacional.

Esta arquitetura resolve o problema em quatro frentes:
1. **Diagnóstico sem alucinação (RAG):** O agente consulta exclusivamente runbooks técnicos vetorizados no **Supabase (`pgvector`)**. Caso não exista procedimento documentado, o sistema recusa gerar instruções inventadas (`INSUFICIENTE`).
2. **Padronização de ferramentas (MCP):** Um servidor MCP dedicado expõe ferramentas de consulta ao histórico de incidentes e verificação de endpoints para o agente de IA.
3. **Governança e Human-in-the-Loop (HITL):** Incidentes classificados com severidade `ALTA` exigem aprovação explícita do operador via botões interativos no **Telegram** antes da confirmação da ação.
4. **Observabilidade e resiliência:** Todas as execuções registram latência em milissegundos (`latency_ms`) e status no **Google Sheets**, além de contarem com um workflow global de captura de erros (`Error Trigger`).

---

## Arquitetura Modular

Os quatro workflows exportados do n8n estão reunidos na pasta `workflows` e dividem as responsabilidades do sistema da seguinte forma:

| Workflow | Função na Arquitetura | Principais Nós |
| :--- | :--- | :--- |
| **`RAG Ingestion Pipeline`** | Vetorização de runbooks operacionais e gravação na base de conhecimento. | `Manual Trigger`, `Edit Fields`, `Default Data Loader`, `Recursive Character Text Splitter`, `Embeddings OpenAI`, `Supabase Vector Store` |
| **`MCP Server - Operational Tools`** | Exposição padronizada de ferramentas de diagnóstico e histórico via protocolo MCP. | `MCP Server Trigger`, `Google Sheets Tool`, `HTTP Request Tool` |
| **`AIOps Incident Monitor`** | Orquestração principal: recebe incidentes no Telegram, aciona o agente SRE, roteia aprovações críticas e grava métricas. | `Telegram Trigger`, `Start Timer (Code)`, `AI Agent`, `Window Buffer Memory`, `Supabase Vector Store`, `MCP Client Tool`, `If`, `Telegram (Send and Wait)`, `Google Sheets` |
| **`Error Handling and Alerting`** | Monitoramento de falhas de execução em tempo real com alerta imediato e log de auditoria. | `Error Trigger`, `Telegram (Send Message)`, `Prepare Log Row`, `Google Sheets` |

---

## Stack Tecnológica

* **Orquestração e Agentes:** n8n Cloud
* **Modelos de Linguagem e Embeddings:** OpenAI (`gpt-4o-mini` com `temperature: 0.1` e `text-embedding-3-small`)
* **Banco Vetorial (RAG):** Supabase PostgreSQL com extensão `pgvector`
* **Protocolo de Ferramentas:** Model Context Protocol (`MCP Server Trigger` + `MCP Client Tool` via `HTTP Streamable`)
* **Interface e Supervisão Humana:** Telegram Bot API (`@observabilidade_ia_luis_bot`)
* **Telemetria e KPIs:** Google Sheets (`Observabilidade_AIOps`)

---

## Evidências de Execução e Testes

### 1. Fluxo Principal (`AIOps Incident Monitor`)
<img width="1400" height="438" alt="AIOps_Incident_Monitor" src="https://github.com/user-attachments/assets/5f82707a-713d-4e9e-ad3c-6cfb850c4350" />

### 2. Servidor MCP (`MCP Server - Operational Tools`)
<img width="504" height="630" alt="MCP_Server_Operational_Tools" src="https://github.com/user-attachments/assets/ab4f37ea-424a-4a62-ac22-e8544b1e3935" />

### 3. Ingestão Vetorial (`RAG Ingestion Pipeline`)
<img width="1509" height="966" alt="RAG_Ingestion_Pipeline" src="https://github.com/user-attachments/assets/72d11b8f-fbf4-4a36-89b7-8a55d1b8077f" />

### 4. Tratamento de Erros (`Error Handling and Alerting`)
<img width="1556" height="283" alt="Error_Handling_and_Alerting" src="https://github.com/user-attachments/assets/e85a9451-f38a-4882-886d-40368e3b6a23" />

### 5. Validação no Telegram (HITL + Prevenção de Alucinação)
* **Cenário 1 (Severidade Alta):** Ao relatar erro `504 Gateway Timeout no webhook de pagamentos`, o agente recuperou o procedimento no Supabase, retornou o diagnóstico estruturado em JSON e solicitou aprovação humana (`Approve` / `Disapprove`).
* **Cenário 2 (Confiabilidade):** Ao relatar um incidente inexistente na base (`Erro 999 falha na impressora térmica`), o agente respondeu com `INSUFICIENTE`, evitando alucinações.

<img width="690" height="958" alt="OBSERVABILIDADE_IA" src="https://github.com/user-attachments/assets/56711c1b-5f50-4a88-ba40-b66e9ac21f8d" />

### 6. Telemetria e Latência no Google Sheets
Registro automático de `timestamp`, `user`, `input_message`, `ai_output`, `latency_ms` e `status` (`SUCCESS` / `APPROVED`):

<img width="822" height="357" alt="Sheets_Observabilidade_AIOps" src="https://github.com/user-attachments/assets/6349e4d5-57d7-4e0c-b233-4e88c74a1253" />

---

## Como Reproduzir

1. **Banco Vetorial (Supabase):** Crie uma tabela `documents` com suporte à extensão `pgvector` (`id`, `content`, `metadata`, `embedding`) e a função de busca por similaridade `match_documents`.
2. **Importação no n8n:** Baixe os arquivos `.json` da pasta `workflows` e importe-os no n8n via **Menu (`...`) > Import JSON**.
3. **Credenciais:** Associe suas credenciais de **Telegram Bot API**, **Supabase API**, **OpenAI** e **Google Sheets OAuth2**.
4. **Conexão MCP e Erros:** Publique o workflow `MCP Server - Operational Tools`, copie sua *Production URL* para o nó `MCP Client Tool` do fluxo principal e vincule o `Error Handling and Alerting` nas configurações (`Settings > Error Workflow`) do fluxo principal.
5. **Carga Inicial:** Execute uma vez o workflow `RAG Ingestion Pipeline` para popular a base vetorial e publique o `AIOps Incident Monitor`.
