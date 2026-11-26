# ProntoDesk — Enterprise Helpdesk & ITSM Platform

<div align="center">

![ProntoDesk Banner](https://img.shields.io/badge/ProntoDesk-Enterprise%20ITSM%20%26%20Helpdesk-0A2540?style=for-the-badge&logo=shield&logoColor=white)

**Plataforma corporativa de gerenciamento de serviços de TI (ITSM), atendimento omnichannel, gestão de ativos e suporte empresarial multi-tenant.**

[![Versão do Produto](https://img.shields.io/badge/Versão-1.0.0--Enterprise-blue.svg?style=flat-square)](https://prontodesk.cactonext.com.br)
[![Status do Sistema](https://img.shields.io/badge/Status-Demonstração%20Ativa-success.svg?style=flat-square)](https://prontodesk.cactonext.com.br)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js%2016%20%7C%20React%2019-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9%20Strict-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Django REST](https://img.shields.io/badge/Backend-Django%205.2%20LTS%20%7C%20DRF-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com)
[![PostgreSQL](https://img.shields.io/badge/Banco-PostgreSQL%2017%20%2B%20RLS-336791?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Infraestrutura-Docker%20Containers-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com)
[![Licença](https://img.shields.io/badge/Licença-Proprietária%20%7C%20Todos%20os%20Direitos%20Reservados-red.svg?style=flat-square)](LICENSE.md)

[Ambiente de Demonstração](https://prontodesk.cactonext.com.br) • [Solicitar Demonstração](mailto:prontodesk@cactonext.com.br) • [Módulos](modules.md) • [Arquitetura](architecture.md) • [Segurança](security.md)

</div>

---

> [!TIP]
> ### 🚀 Ambiente Provisório de Avaliação e Testes
> - **URL de Acesso ao Sistema:** [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br)
> - **E-mail de Contato & Credenciais:** [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)
> 
> Para agendamento de apresentações técnicas, homologações de segurança ou liberação de instâncias de teste guiadas para sua organização, entre em contato através do e-mail corporativo acima.

---

## 📌 Visão Geral do Produto

O **ProntoDesk** é uma solução completa e moderna de **Helpdesk e ITSM (IT Service Management)** projetada para atender desde médias empresas até grandes organizações com operações distribuídas e múltiplos departamentos.

Construído sob os preceitos de conformidade das melhores práticas de mercado (ITIL®), o ProntoDesk centraliza o suporte técnico, incidentes operacionais, requisições corporativas, gestão de problemas, aprovações de mudanças, controle de ativos de TI e inventário (CMDB) em uma interface web ultrarrápida e intuitiva.

Diferente de sistemas legados de chamados — frequentemente lentos, visualmente datados e com alta complexidade de manutenção —, o ProntoDesk combina robustez arquitetural com uma experiência do usuário fluida, responsiva e agradável para todos os perfis envolvidos no ciclo de atendimento.

---

## 🌟 Principais Diferenciais

| Pilar | Vantagem ProntoDesk |
| :--- | :--- |
| **Isolamento de Dados RLS** | Segurança multi-tenant rigorosa no nível de banco de dados (`PostgreSQL Row-Level Security`). Cada empresa cliente possui garantia estrutural de privacidade absoluta. |
| **Motor de SLA Inteligente** | Cálculo automatizado de prazos úteis considerando calendários corporativos, fusos horários, expedientes semanais, feriados municipais/nacionais e pausas automáticas. |
| **Enterprise Service Management (ESM)** | Uma única plataforma que unifica o suporte da TI, Recursos Humanos (RH), Departamento Jurídico, Financeiro e Facilities, com portais e permissões independentes. |
| **Ciclo ITIL Integrado** | Gestão de Incidentes, Requisições de Serviços, Gestão de Problemas com Causa Raiz (KEDB) e Gestão de Mudanças (RFC) com comitê de aprovação (CAB). |
| **CMDB & Gestão de Ativos** | Mapeamento completo de itens de configuração (CIs), topologia de dependências, controle de patrimônio e histórico de intervenções vinculadas a chamados. |
| **IA & Inteligência Operacional** | Triagem preditiva de categorias, sugestões automáticas de respostas aos técnicos, geração de resumos de chamados e busca semântica em base de conhecimento. |
| **Governança & LGPD** | Trilha imutável de auditoria (*append-only*), controle de permissões por papéis (RBAC granular), e proteção nativa de dados sensíveis e notas internas privadas. |

---

## 🧭 Módulos da Plataforma

```mermaid
flowchart TD
    subgraph Experiencia["✨ Portais & Interfaces"]
        SP["Portal do Solicitante"]
        AP["Workspace do Técnico"]
        MP["Painel do Gestor"]
        AD["Administração do Tenant"]
    end

    subgraph Core["⚙️ Núcleo ITSM"]
        TK["Gestão de Chamados & Incidentes"]
        SLA["Motor de SLA & Calendários Úteis"]
        CAT["Catálogo de Serviços Corporativo"]
        KB["Base de Conhecimento & FAQs"]
    end

    subgraph Governanca["🛡️ Governança & TI Avançada"]
        CHG["Gestão de Mudanças (RFC/CAB)"]
        PRB["Gestão de Problemas & Causa Raiz"]
        CMDB["CMDB & Gestão de Ativos"]
        ESM["ESM (RH, Jurídico, Financeiro)"]
    end

    subgraph Inteligencia["📊 Inteligência & Conectividade"]
        IA["IA & Sugestão de Resoluções"]
        WF["Workflows de Aprovação"]
        REP["Relatórios & Métricas MTTR/FCR"]
        API["Integrações & Webhooks Seguros"]
    end

    Experiencia --> Core
    Core --> Governanca
    Governanca --> Inteligencia
```

### 1. Central de Chamados & Incidentes
- **Protocolos Inteligentes:** Numeração atômica sequencial anual por organização (`TK-YYYY-XXXXXX`).
- **Matriz de Priorização ITIL:** Avaliação combinada de Urgência × Impacto para cálculo imediato de Prioridade (`Baixa`, `Média`, `Alta`, `Crítica`).
- **Comunicação Blindada:** Separação clara entre mensagens públicas (visíveis ao solicitante) e **Notas Internas Confidenciais** (restritas exclusivamente a analistas e gestores).
- **Pesquisa de Satisfação (CSAT):** Coleta pontual de feedback e notas de satisfação vinculadas diretamente ao protocolo finalizado.

### 2. Motor de SLA em Tempo Real
- **Calendários Comerciais Flexíveis:** Múltiplos expedientes semanais, respeito a feriados e fusos horários locais.
- **Metas Duplas:** Acompanhamento independente de tempo para **Primeira Resposta** e tempo para **Resolução Efetiva**.
- **Pausa Automática Inteligente:** Congelamento imediato do cronômetro quando o chamado entra no estado "Aguardando Solicitante" ou "Aguardando Terceiro".

### 3. Catálogo de Serviços Empresarial (Service Catalog)
- **Estruturação Hierárquica:** Organização clara por categorias, departamentos e tipos de serviço.
- **Formulários Dinâmicos:** Coleta precisa de campos específicos conforme o tipo de solicitação (solicitação de equipamentos, liberação de acessos, chamados corretivos).
- **Encaminhamento Inteligente:** Roteamento automático de chamados para filas de atendimento especializadas (`Manual`, `Round-Robin` ou `Menor Carga`).

### 4. Gestão de Mudanças (RFC) & Comitê CAB
- **Controle de Risco:** Registro detalhado de justificativa, plano de implementação, plano de testes e estratégia de contingência/rollback.
- **Aprovações Multinível:** Notificação automática e coleta de assinaturas dos membros do comitê consultivo de mudanças (CAB).

### 5. Gestão de Problemas & Base de Erros Conhecidos (KEDB)
- **Análise de Causa Raiz:** Associação de múltiplos chamados incidentais a um problema central.
- **Soluções de Contorno e Resolução Definitiva:** Disseminação ágil de workarounds para a equipe técnica enquanto a causa raiz é mitigada.

### 6. CMDB & Gestão de Ativos de TI
- **Inventário de Hardware e Software:** Controle de ciclo de vida, localização, número de patrimônio e status de garantia.
- **Topologia de Dependências:** Mapeamento visual das conexões entre servidores, aplicações e departamentos impactados.

---

## 👥 Personas & Portais de Acesso

O ProntoDesk oferece ambientes otimizados para cada perfil de usuário, garantindo produtividade e redução de ruídos operacionais:

```
┌────────────────────────────────────────────────────────────────────────┐
│                          PORTAIS PRONTODESK                            │
├───────────────┬─────────────────┬─────────────────┬────────────────────┤
│  SOLICITANTE  │  TÉCNICO/AGENTE │  GESTOR EQUIPE  │  ADMINISTRADOR     │
├───────────────┼─────────────────┼─────────────────┼────────────────────┤
│ • Autoatend.  │ • Fila dinâmica │ • Alocação ágil │ • Config. Tenancy  │
│ • Catálogo    │ • Gestão de SLA │ • Painel SLA    │ • Catálogos & SLA  │
│ • Histórico   │ • Notas internas│ • Métricas FCR  │ • Políticas RBAC   │
│ • Aval. CSAT  │ • Base Conhec.  │ • Comitê CAB    │ • Auditoria & Logs │
└───────────────┴─────────────────┴─────────────────┴────────────────────┘
```

---

## 🏛️ Arquitetura de Alto Nível

A plataforma foi desenvolvida com padrões de excelência de engenharia de software para garantir escalabilidade, segurança e confiabilidade:

```mermaid
graph TB
    subgraph ClientLayer["Camada de Apresentação (Frontend)"]
        SPA["Interface Web Responsiva (Next.js 16 + React 19 + TypeScript)"]
        UI["Design System Otimizado (Tailwind CSS v4)"]
    end

    subgraph APILayer["Gateway & Comunicação"]
        API["API REST Segura (JSON / HTTPs)"]
        AUTH["Camada de Autenticação & Sessões Seguras"]
    end

    subgraph ServiceLayer["Núcleo de Regras de Negócio"]
        TicketsSvc["Serviço de Chamados & Incidentes"]
        SLASvc["Motor de Cálculo de Prazos Úteis"]
        CMDBService["Serviço de Gestão de Ativos & CMDB"]
        WorkflowSvc["Motor de Workflows & Aprovações"]
    end

    subgraph DataIsolationLayer["Camada de Dados & Isolamento"]
        PG[("PostgreSQL 17 com Row-Level Security (RLS)")]
        Cache[("Valkey / Redis de Alta Velocidade")]
        Queue["Processamento Assíncrono com Workers Celery"]
    end

    SPA --> API
    API --> AUTH
    AUTH --> ServiceLayer
    ServiceLayer --> DataIsolationLayer
```

- **Isolamento de Dados Garantido:** O sistema emprega PostgreSQL Row-Level Security (RLS) nativo, impedindo fisicamente que qualquer operação de um tenant acesse dados de outro.
- **Processamento Assíncrono Desacoplado:** Envios de notificações, cálculos pesados de SLA e webhooks são processados em segundo plano através de mensageria assíncrona com resiliência a falhas.
- **Design System de Alta Performance:** Interface fluida, sem recargas desnecessárias de página, com tipagem estrita de ponta a ponta.

Para uma descrição técnica aprofundada dos componentes, consulte [architecture.md](architecture.md).

---

## 🔒 Segurança, Privacidade & Compliance

- **Conformidade com a LGPD:** Tratamento ético e restrito de dados pessoais, consentimentos registrados e controles de retenção de informações.
- **RBAC (Role-Based Access Control):** Cada ação requer autorização explícita baseada na organização, departamento e cargo do usuário.
- **Trilha de Auditoria Imutável:** Todas as alterações em chamados, configurações, regras de SLA e acessos de usuários geram registros históricos cronológicos permanentes.
- **Armazenamento de Arquivos Protegido:** Anexos de chamados são validados quanto a tipo MIME seguro e armazenados em repositório seguro com links pré-assinados de expiração curta.

Consulte o documento completo em [security.md](security.md).

---

## 🚀 Como Avaliar a Solução

Acesse agora mesmo a instância pública de testes e conheça a interface de atendimento:

- 🔗 **Link de Demonstração:** [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br)
- ✉️ **E-mail de Suporte / Solicitação de Acesso:** [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)

Para um passo a passo detalhado de navegação pelos portais, consulte o [Guia de Primeiros Passos](getting-started.md).

---

## 📚 Documentação Complementar

Explore a documentação do ecossistema ProntoDesk:

- [Índice Geral de Documentação](INDEX.md) — Relação completa de todos os tópicos disponíveis.
- [Catálogo de Módulos & Recursos](modules.md) — Detalhamento técnico-funcional de cada submódulo.
- [Arquitetura de Alto Nível](architecture.md) — Filosofia técnica, isolamento multi-tenant e componentes.
- [Segurança & Privacidade](security.md) — Mecanismos de proteção de dados, RLS e auditoria.
- [Guia de Primeiros Passos](getting-started.md) — Como explorar e tirar o melhor proveito do ambiente de avaliação.
- [Perguntas Frequentes (FAQ)](faq.md) — Respostas para as principais dúvidas técnicas e comerciais.
- [Termos de Licença](LICENSE.md) — Declaração legal de propriedade intelectual.

---

<div align="center">

**ProntoDesk** é desenvolvido e mantido por **CactoNext Tecnologia**.  
Todos os direitos reservados.

</div>
