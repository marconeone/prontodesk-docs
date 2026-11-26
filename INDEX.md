# Índice da Documentação Pública — ProntoDesk

<div align="center">

![ProntoDesk Docs Index](https://img.shields.io/badge/ProntoDesk-Documenta%C3%A7%C3%A3o%20Oficial-0A2540?style=for-the-badge)

**Guia central de navegação para a documentação pública, visão executiva e guias conceituais da plataforma ProntoDesk.**

</div>

---

## 🧭 Mapa de Documentos

Bem-vindo à documentação oficial do **ProntoDesk**. Abaixo você encontra o mapa completo dos documentos que descrevem a plataforma, seus módulos funcionais, diretrizes de segurança e instruções para testes.

### 1. [README Principal](README.md)
Apresentação executiva da plataforma:
- Visão geral e diferenciais de mercado frente a soluções legadas.
- Resumo de recursos e módulos disponíveis.
- Matriz de portais e perfis de atendimento (Solicitante, Agente, Gestor, Administrador).
- Arquitetura conceitual de alto nível.
- Informações sobre o ambiente de avaliação e demonstração.

### 2. [Módulos & Recursos Funcionais](modules.md)
Guia aprofundado dos 12 módulos de negócio:
- **Gestão de Chamados e Incidentes:** Protocolos sequenciais anuais, categorização, notas internas privadas e pesquisa de satisfação (CSAT).
- **Motor de SLA & Prazos Úteis:** Calendários corporativos, feriados, fusos horários e pausas de contagem.
- **Catálogo de Serviços & ESM:** Formulários dinâmicos, roteamento automático e expansão para RH, Jurídico, Financeiro e Facilities.
- **Gestão de Mudanças (RFC/CAB):** Controle de riscos, planos de contingência/rollback e fluxos de aprovação.
- **Gestão de Problemas & KEDB:** Identificação de causas raiz e documentação de erros conhecidos.
- **CMDB & Gestão de Ativos:** Itens de configuração, grafo de topologia de dependências e inventário.
- **Base de Conhecimento:** Artigos públicos e técnicos com controle de versão e taxonomia.
- **Workflows & Automações:** Regras condicionais, balanceamento de filas e gatilhos de eventos.
- **Inteligência Artificial Operacional:** Triagem preditiva e sugestões contextuais de atendimento.
- **Relatórios Gerenciais:** Indicadores de desempenho (MTTR, MTBF, FCR e aderência a SLA).

### 3. [Arquitetura de Alto Nível](architecture.md)
Visão técnica e estrutural da engenharia do ProntoDesk:
- Filosofia de monólito modular de alta coesão e baixo acoplamento.
- Princípio de isolamento Multi-Tenant com **PostgreSQL Row-Level Security (RLS)**.
- Desacoplamento assíncrono para mensageria, SLAs e notificações.
- Padrões de API REST e integração via webhooks seguros.
- Estrutura de alta disponibilidade, tolerância a falhas e escalabilidade.

### 4. [Segurança, Privacidade & Conformidade](security.md)
Manual de segurança da informação e governança de dados:
- Garantias arquiteturais de isolamento de dados entre empresas clientes.
- Matriz de papéis e permissões (RBAC granular).
- Trilha de auditoria cronológica e imutável (*append-only*).
- Conformidade por concepção com a Lei Geral de Proteção de Dados (LGPD).
- Políticas de criptografia em trânsito (TLS) e em repouso (AES-256).
- Gestão de arquivos e anexos através de assinaturas binárias e links pré-assinados com expiração rígida.

### 5. [Guia de Primeiros Passos & Avaliação](getting-started.md)
Instruções para navegação no ambiente de demonstração:
- Acesso à URL pública provisória de testes ([prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br)).
- Como solicitar credenciais de acesso ou uma sessão guiada de demonstração ([prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)).
- Roteiro de testes passo a passo para cada perfil de usuário.
- Dicas para avaliação de fluxos de abertura, triagem, SLA e encerramento.

### 6. [Perguntas Frequentes (FAQ)](faq.md)
Respostas esclarecedoras para tomadores de decisão, gerentes de TI e avaliadores:
- Perguntas sobre modelo comercial, implantação em nuvem ou dedicada.
- Segurança e garantias de isolamento de dados.
- Migração a partir de sistemas legados (Qualitor, GLPI, Zendesk, Jira).
- Suporte técnico e planos de sustentação.

### 7. [Termos de Licença](LICENSE.md)
Declaração oficial de direitos autorais e licença de uso proprietário do ProntoDesk.

---

<div align="center">

> [!NOTE]
> Para suporte comercial ou agendamento de homologação técnica corporativa:  
> **Link de Testes:** [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br) | **Contato:** [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)

</div>
