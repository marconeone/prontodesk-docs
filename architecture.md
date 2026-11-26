# Arquitetura Conceitual de Alto Nível — ProntoDesk

<div align="center">

![ProntoDesk Architecture](https://img.shields.io/badge/Arquitetura-Enterprise%20Multi--Tenant-0A2540?style=for-the-badge&logo=diagram-next&logoColor=white)

**Visão técnica de engenharia de software, modelo de isolamento de dados, resiliência e padrões de design.**

</div>

---

## 1. Princípios Norteadores de Engenharia

O desenvolvimento do **ProntoDesk** foi concebido sob princípios estritos de qualidade de software para garantir longevidade, manutenibilidade e confiabilidade em ambientes corporativos críticos:

1. **Monólito Modular:** Estrutura organizada em módulos de domínio altamente coesos e desacoplados, viabilizando velocidade de evolução sem os custos operacionais desproporcionais de microserviços prematuros.
2. **Isolamento de Dados Estrutural (Multi-Tenancy):** Separação estrita de dados no nível do motor relacional através de *PostgreSQL Row-Level Security (RLS)*. O sistema não confia em filtros manuais em camada de aplicação para garantir a privacidade.
3. **API-First & Contratos Fortemente Tipados:** Toda comunicação entre frontend e backend consome contratos REST estruturados e estritamente tipados, facilitando integrações com sistemas externos e futuros aplicativos móveis.
4. **Desacoplamento de Tarefas Assíncronas:** Operações de I/O pesado (notificações por e-mail, sincronizações com Microsoft Teams, recálculos de SLA e webhooks externos) operam fora do ciclo de requisição HTTP através de filas de mensageria com garantia transacional.
5. **Auditoria e Rastreabilidade Universal:** Nenhuma alteração de estado crítica ocorre sem registro permanente em trilhas de auditoria imutáveis.

---

## 2. Diagrama Conceitual de Camadas

```mermaid
flowchart TD
    subgraph Apresentacao["1. Camada de Apresentação (Frontend)"]
        UI_SPA["Web Application Responsiva\n(Next.js 16 + React 19 + TypeScript)"]
        UI_DS["Design System Enterprise\n(Tailwind CSS v4 + Acessibilidade)"]
        UI_CACHE["Gerenciamento de Estado Reativo & Cache Otimista"]
    end

    subgraph Gateway["2. Camada de Comunicação & Segurança"]
        GW_HTTPS["Tráfego Criptografado TLS 1.3"]
        GW_AUTH["Autenticação Segura & Gestão de Sessões"]
        GW_RATE["Rate Limiting & Mitigação de Abusos"]
        GW_REST["API RESTful Versionada (/api/v1/)"]
    end

    subgraph Negocio["3. Camada de Serviços & Domínios ITSM"]
        SVC_TICKETS["Serviço de Chamados & Incidentes"]
        SVC_SLA["Motor de Cálculo de Prazos Úteis (SLA)"]
        SVC_CATALOG["Catálogo de Serviços & Formulários Dinâmicos"]
        SVC_CMDB["Gestão de Ativos & Topologia CMDB"]
        SVC_ITIL["Gestão de Mudanças (RFC/CAB) & Problemas"]
        SVC_WORKFLOW["Workflows de Aprovação & Automações"]
    end

    subgraph Assincrono["4. Processamento em Segundo Plano & Filas"]
        Q_BROKER["Valkey / Redis Broker de Mensageria"]
        Q_WORKERS["Workers Assíncronos Distribuídos (Celery)"]
        Q_OUTBOX["Padrão Transactional Outbox (Entrega Garantida)"]
        Q_NOTIF["Disparador de Notificações, E-mails & Webhooks"]
    end

    subgraph Persistencia["5. Camada de Dados & Isolamento Absoluto"]
        DB_PG["PostgreSQL 17 com FORCE ROW LEVEL SECURITY"]
        DB_CACHE["Cache de Alta Velocidade Escopado por Tenant"]
        DB_STORAGE["Repositório Seguro de Anexos (Storage Privado)"]
    end

    UI_SPA --> GW_HTTPS
    GW_HTTPS --> GW_AUTH
    GW_AUTH --> GW_RATE
    GW_RATE --> GW_REST
    GW_REST --> Negocio

    Negocio --> Assincrono
    Negocio --> Persistencia
    Assincrono --> Persistencia
```

---

## 3. Modelo de Isolamento Multi-Tenant com PostgreSQL RLS

Em plataformas SaaS tradicionais de suporte, uma das maiores causas de incidentes de segurança corporativa é o vazamento inadvertido de dados entre clientes (*cross-tenant data leak*), originado por esquecimento de cláusulas `WHERE tenant_id = ?` em queries complexas.

No **ProntoDesk**, a segurança é garantida em profundidade:

```mermaid
sequenceDiagram
    autonumber
    participant App as Camada de Aplicação
    participant DB as PostgreSQL 17 (Engine)
    participant Data as Tabelas do Banco de Dados

    App->>DB: Inicia Conexão e Contexto: SET LOCAL app.current_tenant_id = 'TENANT_UUID'
    Note over DB: Motor PostgreSQL ativa políticas de Row-Level Security (RLS)
    App->>DB: Executa Consulta: SELECT * FROM tickets WHERE ...
    DB->>DB: Engine aplica internamente: WHERE tenant_id = current_setting('app.current_tenant_id')
    DB-->>App: Retorna estritamente as linhas pertencentes ao Tenant autenticado
    Note over App,DB: Mesmo em consultas manuais ou bugs de aplicação, dados de outros tenants são inacessíveis!
```

### Garantias do RLS no ProntoDesk:
- **`FORCE ROW LEVEL SECURITY`:** Ativado explicitamente em todas as tabelas de dados de negócio.
- **Usuário de Runtime Não-Privilegiado:** A aplicação executa as consultas através de um usuário de banco que não possui permissão de `BYPASSRLS`.
- **Chaves Estrangeiras Compostas:** Todas as relações entre entidades (chamado -> equipe -> departamento -> organização) exigem validação composta com o identificador de empresa, tornando impossível referenciar entidades de outro cliente.

---

## 4. O Motor de SLA & Gestão Temporal

O cálculo de tempos em ITSM exige precisão matemática e respeito a regulamentos de atendimento. O algoritmo temporal do ProntoDesk é executado de forma determinística:

```mermaid
flowchart LR
    A["Timestamp de Evento\n(UTC)"] --> B["Conversão para Fuso IANA\n(ex: America/Sao_Paulo)"]
    B --> C["Identificação do Calendário Útil\n(Dias de Expediente e Horários)"]
    C --> D{"Dia Útil ou\nFeriado Registrado?"}
    D -- Feriado ou Fim de Semana --> E["Avança para o Próximo\nHorário de Expediente Útil"]
    D -- Dia Útil em Horário Comercial --> F["Consome Minutos Úteis\ndo Saldo da Meta"]
    E --> F
    F --> G["Cálculo Exato da Data-Alvo\n(Primeira Resposta & Resolução)"]
```

- **Resiliência a Fusos Horários:** Armazenamento centralizado em UTC e conversão contextual instantânea no fuso horário do contrato de atendimento.
- **Suspensão Inteligente:** Quando um chamado requer retorno do usuário solicitante ou de fornecedor externo homologado, o cronômetro do SLA entra em estado de pausa auditada. Ao retornar ao atendimento do analista, a data-alvo é prorrogada exatamente pelo tempo que permaneceu suspenso.

---

## 5. Processamento Assíncrono e Resiliência (Transactional Outbox)

Para garantir que nenhuma notificação crítica, e-mail de alerta de chamado ou webhook seja perdido mesmo em situações de instabilidade temporária de rede ou indisponibilidade de serviços de terceiros, o ProntoDesk adota o padrão **Transactional Outbox**:

1. **Gravação Atômica:** Quando um chamado é criado ou tem seu status alterado, o registro do evento é gravado na mesma transação atômica do banco de dados relacional.
2. **Despacho Desacoplado:** Workers em segundo plano monitoram e despacham os eventos para mensageria assíncrona com políticas de retry exponencial (*exponential backoff*).
3. **Idempotência Garantida:** Cada consumidor assíncrono processa mensagens utilizando identificadores únicos de correlação (*Correlation IDs*), evitando duplicidades de disparo.

---

## 6. Padrões de Interface e Performance (Frontend)

- **Renderização Híbrida Inteligente:** Carregamento ultraveloz das cascas de aplicação e páginas informativas, combinando componentes renderizados no servidor com componentes interativos no cliente.
- **Design System Acessível:** Interface desenvolvida sobre o padrão Tailwind CSS v4, garantindo consistência visual, modo escuro/claro nativo e total conformidade com diretrizes de acessibilidade web.
- **Tipagem Estrita de Ponta a Ponta:** Toda resposta e envio de dados é checado contra esquemas estritos, eliminando inconsistências em tempo de execução.

---

<div align="center">

> [!TIP]
> Deseja ver a arquitetura em funcionamento real?  
> Acesse o ambiente demonstrativo em [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br) ou solicite uma apresentação detalhada via [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br).

</div>
