# Módulos & Recursos Funcionais — ProntoDesk

<div align="center">

![ProntoDesk Modules](https://img.shields.io/badge/ProntoDesk-M%C3%B3dulos%20%26%20Recursos-0A2540?style=for-the-badge&logo=puzzle-piece&logoColor=white)

**Detalhamento funcional e operacional dos recursos que compõem a plataforma ProntoDesk.**

</div>

---

## 1. Gestão de Chamados & Incidentes

O módulo de chamados é o coração operacional do ProntoDesk, cobrindo o ciclo de vida completo de requisições e incidentes técnicos conforme preconizado pelo framework ITIL®.

```
   ┌─────────┐      ┌─────────┐      ┌─────────────┐      ┌──────────┐      ┌────────┐
   │ Abertura│ ───► │ Triagem │ ───► │ Em Andamento│ ───► │ Resolvido│ ───► │ Fechado│
   └─────────┘      └─────────┘      └─────────────┘      └──────────┘      └────────┘
                                            │
                                            ▼
                                   ┌─────────────────┐
                                   │  Pausado (SLA)  │
                                   │ Aguardando Cli. │
                                   └─────────────────┘
```

### Funcionalidades em Destaque:
- **Protocolo Sequencial Atômico Anual:** Identificação clara e profissional para cada chamado (`TK-2026-000001`), com geração segura por empresa que impede lacunas ou duplicações.
- **Matriz de Prioridade ITIL:** Classificação baseada no cruzamento de **Impacto** (extensão do dano à organização) e **Urgência** (sensibilidade ao tempo), resultando na prioridade final do atendimento (`Baixa`, `Média`, `Alta`, `Crítica`).
- **Comunicação Pública vs. Notas Internas:** Os técnicos podem interagir diretamente com o solicitante através de comentários públicos, ou registrar notas técnicas internas com diagnóstico e orientações que jamais são expostas aos solicitantes.
- **Histórico Completo de Auditoria:** Linha do tempo cronológica com registro de todas as alterações de responsável, mudanças de status, prioridade e reclassificações.
- **Pesquisa de Satisfação (CSAT):** Disparo automático de formulário de avaliação por estrelas (1 a 5) com campo de depoimento para mensuração contínua do índice de satisfação do cliente.

---

## 2. Motor de SLA & Acordos de Nível de Serviço

O ProntoDesk assegura que os prazos contratuais e regulatórios de atendimento sejam acompanhados com precisão matemática.

### Características Principais:
- **Metas Diferenciadas:** Definição independente de prazos para **Primeira Resposta** (tempo de atendimento inicial pelo analista) e **Resolução** (solução definitiva do chamado).
- **Múltiplos Calendários de Expediente:** Suporte à criação de calendários comerciais com diferentes jornadas de trabalho diárias (ex: 5x8 comercial, 6x12, 24x7 ininterrupto).
- **Tabela de Feriados Corporativos:** Calendários consideram automaticamente feriados nacionais, municipais e recessos organizacionais, sem penalizar os analistas.
- **Pausa Automática Inteligente de SLA:** O cronômetro é congelado quando o chamado entra no estado "Aguardando Solicitante" ou "Aguardando Fornecedor", recalculando a data limite proporcionalmente no momento da retomada.
- **Alertas Preditivos de Violação:** Notificações automáticas aos gestores quando um chamado atinge percentuais críticos do prazo (ex: 80% do tempo consumido).

---

## 3. Catálogo de Serviços Empresarial (Service Catalog)

Centraliza a oferta de produtos e serviços da organização em uma interface visual organizada e amigável.

- **Categorização Multinível:** Estrutura em árvore com categorias principais e subcategorias hierárquicas com ícones e cores customizadas.
- **Formulários Dinâmicos Inteligentes:** Criação de formulários personalizados para cada tipo de solicitação com campos textuais, datas, seleções múltiplas e uploads obrigatórios.
- **Vinculação Direta com Políticas de SLA:** Cada item do catálogo pode herdar a política de SLA padrão ou possuir metas de atendimento customizadas.
- **Roteamento Pré-Configurado:** Encaminhamento imediato do chamado para a equipe responsável assim que preenchido pelo usuário.

---

## 4. Enterprise Service Management (ESM)

O ProntoDesk transcende os limites do departamento de TI, transformando toda a organização em uma central integrada de serviços compartilhados (CSC):

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PRONTODESK ESM SUITE                            │
├───────────────┬─────────────────┬─────────────────┬────────────────────┤
│  SUPORTE TI   │  RECURSOS HUM.  │    JURÍDICO     │     FACILITIES     │
├───────────────┼─────────────────┼─────────────────┼────────────────────┤
│ • Hardware    │ • Onboarding    │ • Análise contr.│ • Manutenção pred. │
│ • Software    │ • Folha / Férias│ • Procurações   │ • Mudança layout   │
│ • Acessos VPN │ • Benefícios    │ • Pareceres     │ • Infraestrutura   │
│ • Incidentes  │ • Declarações   │ • Compliance    │ • Ar-condicionado  │
└───────────────┴─────────────────┴─────────────────┴────────────────────┘
```

- **Isolamento Departamental:** Cada departamento possui suas próprias filas, técnicos, formulários e categorias de chamados com sigilo estrito de dados entre áreas.
- **Portal Único para o Colaborador:** O usuário final possui uma única interface intuitiva para requisitar serviços da TI, RH ou Jurídico.

---

## 5. Gestão de Mudanças (RFC) & Comitê CAB

Governança estruturada para mitigar incidentes decorrentes de atualizações e intervenções em infraestrutura e sistemas:

- **Requisição de Mudança (RFC):** Registro formal de descrição, justificativa de negócio, janela planejada de intervenção e classificação de impacto.
- **Planos Estruturados:** Campos obrigatórios para plano de execução detalhado, plano de testes pré e pós-implantação, e plano de contingência (*rollback*).
- **Comitê Consultivo de Mudanças (CAB):** Fluxo de aprovação formal com membros designados que votam e registram pareceres antes da liberação do deploy.

---

## 6. Gestão de Problemas & Causa Raiz (KEDB)

Redução proativa da reincidência de incidentes críticos através da investigação analítica:

- **Vinculação em Lote de Incidentes:** Agrupamento de dezenas ou centenas de chamados incidentais sob a égide de um único Problema investigado.
- **Registro de Causa Raiz:** Documentação estruturada do motivo gerador do problema e planos definitivos de correção.
- **Base de Erros Conhecidos (KEDB):** Publicação de contornos paliativos (*workarounds*) para que toda a equipe de suporte contorne falhas rapidamente enquanto a correção estrutural é realizada pela engenharia.

---

## 7. CMDB & Gestão de Ativos de TI

Controle patrimonial e técnico de todo o inventário de tecnologia da empresa:

- **Itens de Configuração (CIs):** Cadastro detalhado de computadores, servidores físicos, máquinas virtuais, bancos de dados, switches e licenças de software.
- **Topologia de Dependências:** Mapeamento visual das relações entre ativos (ex: Aplicação X depende do Banco de Dados Y que roda no Servidor Z).
- **Ciclo de Vida de Ativos:** Acompanhamento desde a aquisição, alocação para colaborador, manutenções preventivas/corretivas até o descarte seguro.
- **Vínculo com Chamados:** O analista visualiza instantaneamente os equipamentos pertencentes ao solicitante durante o atendimento de um ticket.

---

## 8. Base de Conhecimento Integrada (Knowledge Base)

Disseminação de boas práticas e redução do volume de chamados repetitivos:

- **Visibilidade Segmentada:** Artigos públicos destinados a autoatendimento do usuário final versus artigos técnicos restritos à equipe de analistas.
- **Taxonomia & Busca Veloz:** Busca contextual instantânea, categorização por temas e contadores de visualizações e utilidade ("Este artigo foi útil?").
- **Sugestão Automática no Momento da Abertura:** Enquanto o solicitante digita o título do chamado, a plataforma sugere artigos relevantes que podem solucionar o problema sem necessidade de intervenção humana.

---

## 9. Workflows de Aprovação & Automações

Elimine tarefas manuais repetitivas e garanta que decisões corporativas sigam a alçada correta:

- **Aprovações Multinível:** Fluxos que exigem validação prévia de gestores diretos ou centros de custo para requisições de compra de equipamentos e acessos sensíveis.
- **Distribuição de Filas:**
  - *Manual:* Atribuição direta pelo supervisor ou analista.
  - *Round-Robin:* Distribuição circular equitativa entre técnicos disponíveis na equipe.
  - *Menor Carga (Least-Load):* Encaminhamento automático para o analista com menor quantidade de chamados em aberto no momento.
- **Automações Baseadas em Gatilhos:** Encerramento automático de chamados resolvidos após X dias sem manifestação do solicitante, reabertura automática mediante resposta de e-mail e escalonamento por prioridade.

---

## 10. Inteligência Artificial & Operações Preditivas

Recursos avançados de inteligência computacional para amplificar a produtividade dos atendentes:

- **Classificação & Triagem Preditiva:** Identificação automática da categoria e prioridade sugerida com base no texto livre enviado pelo solicitante.
- **Resumo Inteligente de Histórico:** Geração em um clique de resumos executivos de chamados longos com múltiplas iterações para técnicos que acabaram de assumir o caso.
- **Sugestão Contextual de Resposta:** Redação de minutas de respostas profissionais com base nos artigos da base de conhecimento da empresa.

---

## 11. Relatórios Executivos & BI

Visão analítica completa do desempenho operacional e cumprimento de metas de serviço:

- **Indicadores Chave de ITSM:**
  - **MTTR (Mean Time to Repair):** Tempo médio gasto para restabelecimento de serviços interrompidos.
  - **MTBF (Mean Time Between Failures):** Tempo médio entre incidentes em ativos críticos.
  - **FCR (First Contact Resolution):** Percentual de chamados resolvidos logo no primeiro atendimento.
  - **SLA Compliance Rate:** Percentual de cumprimento contratual de metas de resposta e solução.
- **Filtros e Exportações:** Visões por departamento, técnico, categoria e cliente com possibilidade de exportação segura de dados.

---

<div align="center">

> [!TIP]
> Experimente os fluxos acima na prática em nosso ambiente de testes:  
> **Acesso:** [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br) | **Contato:** [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)

</div>
