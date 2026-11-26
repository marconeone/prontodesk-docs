# Perguntas Frequentes (FAQ) — ProntoDesk

<div align="center">

![ProntoDesk FAQ](https://img.shields.io/badge/ProntoDesk-FAQ%20%7C%20Perguntas%20Frequentes-0A2540?style=for-the-badge&logo=help&logoColor=white)

**Respostas para as dúvidas técnicas, operacionais e comerciais mais comuns sobre a plataforma ProntoDesk.**

</div>

---

## 1. Dúvidas Gerais e Posicionamento

### O que diferencia o ProntoDesk de soluções como Qualitor, Zendesk e Jira Service Management?
O ProntoDesk foi projetado para oferecer o poder e a conformidade ITIL de soluções corporativas pesadas (como Qualitor ou ServiceNow), mas com a agilidade, beleza visual e velocidade de uso de ferramentas contemporâneas. Além disso:
- Oferece isolamento de dados real via **PostgreSQL Row-Level Security**, trazendo padrão de segurança bancária para empresas que prezam por privacidade.
- Possui motor de SLA adaptado à realidade corporativa brasileira (múltiplos expedientes, calendários municipais/estaduais e feriados).
- Inclui ESM (Enterprise Service Management) unificado sem necessidade de contratação de pacotes adicionais para RH, Jurídico ou Facilities.

### O ProntoDesk é comercializado como SaaS ou On-Premises?
O ProntoDesk é primariamente disponibilizado no modelo **SaaS Multi-Tenant em nuvem corporativa gerenciada**, garantindo atualizações contínuas e alta disponibilidade sem que sua equipe precise gerenciar servidores. Para clientes corporativos com exigências contratuais de soberania de dados, estão previstas opções de **Instâncias Privadas Dedicadas**.

---

## 2. Multi-Tenancy e Segurança

### Como é garantido que meus dados nunca serão acessados por outra empresa cliente?
Diferente de sistemas comuns que aplicam apenas um filtro lógico simples na interface de programação, o ProntoDesk utiliza **PostgreSQL Row-Level Security (RLS)** nativo no banco de dados. Isso significa que a separação dos dados é imposta fisicamente pelo motor do banco. Uma empresa cliente é estruturalmente incapaz de visualizar ou alterar qualquer registro pertencente a outro tenant.

### A plataforma está em conformidade com a LGPD?
Sim. O ProntoDesk foi desenhado segundo os princípios da Lei Geral de Proteção de Dados (LGPD). Todos os acessos a dados pessoais são auditáveis, há retenção controlada de logs, controle de consentimento e ferramentas estruturadas para anonimização e exportação de dados do titular.

### O que acontece com os arquivos e anexos de chamados?
Todos os anexos (documentos, planilhas, fotos de evidência de suporte) são verificados quanto à assinatura binária real (impedindo envio de malwares disfarçados) e gravados em repositório criptografado. O acesso para download ocorre unicamente por meio de links temporários pré-assinados com validade curta (15 minutos).

---

## 3. SLA, Calendários & Operação

### Posso configurar múltiplos horários de atendimento para clientes ou contratos diferentes?
Sim. Você pode criar quantos calendários comerciais forem necessários (ex: Comercial 8h às 18h de segunda a sexta, Expediente de Sábado 8h às 12h, Suporte 24x7 Crítico). Cada política de SLA pode ser vinculada ao seu respectivo calendário.

### O que acontece com o prazo de atendimento se o chamado estiver aguardando retorno do cliente?
O motor de SLA do ProntoDesk conta com o recurso de **Pausa Automática Inteligente**. Quando o status do chamado é alterado para "Aguardando Solicitante" (ou aguardando terceiros homologados), a contagem do SLA é congelada. No momento em que o cliente responde, a data-alvo de resolução é automaticamente postergada pelo tempo exato em que o chamado permaneceu aguardando.

### É possível ter notas internas que o cliente final não consiga ler?
Sim, com garantia absoluta. O sistema possui o recurso de **Notas Internas Confidenciais**, reservadas para a comunicação privada entre técnicos e gestores. O perfil de Solicitante não recebe esses dados em sua interface e a API bloqueia qualquer envio dessas informações para usuários sem privilégio técnico.

---

## 4. Migração e Integrações

### É possível migrar o histórico de chamados e a base de conhecimento de outro sistema legado?
Sim. A arquitetura modular e API-first do ProntoDesk viabiliza processos de importação estruturada de chamados históricos, catálogo de serviços, usuários e artigos de base de conhecimento vindos de outras ferramentas.

### A plataforma possui API para integração com sistemas legados (ERPs, CRMs, etc.)?
Sim. O ProntoDesk conta com API REST estruturada e suporte a Webhooks com assinatura criptográfica HMAC para notificação em tempo real de criação e finalização de chamados para sistemas externos.

---

## 5. Como Iniciar a Avaliação

### Como faço para testar a ferramenta agora mesmo?
Você pode acessar a versão pública de demonstração através do endereço:  
👉 **[https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br)**

### Como obtenho credenciais de acesso ou agendo uma demonstração técnica?
Basta enviar um e-mail para:  
✉️ **[prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)**  
Nossa equipe entrará em contato prontamente para fornecer credenciais de teste ou agendar uma sessão remota personalizada de apresentação.

---

<div align="center">

**ProntoDesk** — Elevando o padrão de excelência no atendimento e ITSM corporativo.

</div>
