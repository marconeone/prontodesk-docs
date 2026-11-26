# Segurança, Privacidade & Governança — ProntoDesk

<div align="center">

![ProntoDesk Security](https://img.shields.io/badge/Seguran%C3%A7a-Enterprise%20Grade%20%7C%20LGPD-0A2540?style=for-the-badge&logo=shield&logoColor=white)

**Diretrizes de proteção de dados, arquitetura de isolamento multi-tenant, conformidade regulatória e trilha de auditoria.**

</div>

---

## 1. Filosofia de Segurança em Profundidade

No **ProntoDesk**, a segurança da informação não é tratada como um módulo secundário ou uma configuração posterior: ela é parte estrutural da arquitetura desde a concepção do produto (*Security by Design*).

A plataforma protege o ambiente corporativo aplicando o princípio de **Defesa em Profundidade (Defense-in-Depth)**, onde múltiplas camadas defensivas operam de forma redundante:

```
┌────────────────────────────────────────────────────────┐
│               CAMADAS DE DEFESA PRONTODESK             │
├────────────────────────────────────────────────────────┤
│ 1. Camada de Borda: Criptografia TLS 1.3 & Rate Limit  │
│ 2. Camada de Autenticação: Sessões Seguras & MFA/SSO   │
│ 3. Camada de Aplicação: RBAC Granular & Políticas      │
│ 4. Camada de Dados: PostgreSQL Row-Level Security      │
│ 5. Camada de Armazenamento: Anexos Seguros Pré-Assinad.│
│ 6. Camada de Governança: Trilha de Auditoria Imutável  │
└────────────────────────────────────────────────────────┘
```

---

## 2. Isolamento Multi-Tenant Estrutural (PostgreSQL RLS)

Em ambientes SaaS multi-tenant convencionais, o isolamento depende da disciplina do desenvolvedor em incluir cláusulas de filtro (`WHERE tenant_id = X`) em cada consulta SQL. Uma simples falha humana pode expor chamados, senhas e informações confidenciais de uma empresa a outra.

O ProntoDesk elimina essa vulnerabilidade na raiz através do uso de **PostgreSQL Row-Level Security (RLS)**:

- **Imposição no Motor do Banco:** As regras de visibilidade são aplicadas diretamente pelo núcleo do PostgreSQL. Nenhuma query consegue ultrapassar as barreiras do tenant autenticado na sessão de conexão.
- **Forçamento Estrito (`FORCE RLS`):** As políticas de segurança são ativadas em todas as tabelas de negócio e aplicadas de forma intransigente mesmo em subqueries e junções de tabelas.
- **Chaves Compostas de Integridade:** Todas as relações de banco (usuários, equipes, departamentos, chamados, ativos e comentários) exigem integridade referencial composta com o identificador do tenant, impossibilitando a vinculação de dados de clientes distintos.

---

## 3. Controle de Acesso Baseado em Funções (RBAC Granular)

O acesso aos dados e funcionalidades é restrito ao menor privilégio necessário (*Principle of Least Privilege*).

### Matriz de Papéis e Permissões:

| Recurso / Funcionalidade | Solicitante (`REQUESTER`) | Técnico (`AGENT`) | Gestor de Equipe (`MANAGER`) | Administrador (`ADMIN`) |
| :--- | :---: | :---: | :---: | :---: |
| Abertura de Chamados pelo Catálogo | ✅ | ✅ | ✅ | ✅ |
| Visualizar Próprios Chamados | ✅ | ✅ | ✅ | ✅ |
| Visualizar Chamados de Todo o Departamento | ❌ | ❌ | ✅ | ✅ |
| Atendimento e Resolução de Chamados | ❌ | ✅ | ✅ | ✅ |
| Leitura/Criação de Notas Internas Privadas | ❌ (Bloqueio Total) | ✅ | ✅ | ✅ |
| Edição de Políticas de SLA e Calendários | ❌ | ❌ | ❌ | ✅ |
| Gestão do CMDB e Inventário de Ativos | ❌ | Leitura | Leitura/Escrita | ✅ |
| Aprovação de Mudanças (Comitê CAB) | ❌ | ❌ | ✅ | ✅ |
| Acesso à Trilha de Auditoria Geral | ❌ | ❌ | ❌ | ✅ |

> [!IMPORTANT]
> **Proteção Absoluta de Notas Internas:** O sistema bloqueia em tempo de execução qualquer projeção de notas internas (`is_internal = true`) para usuários com o perfil de Solicitante, tanto em interfaces web quanto em respostas de API.

---

## 4. Trilha de Auditoria Imutável (*Append-Only*)

Para fins de governança, conformidade regulatória e perícia forense, todos os eventos críticos da plataforma geram registros de auditoria inalteráveis:

- **Eventos Monitorados:**
  - Criação, transferência e encerramento de chamados.
  - Alterações manuais em prazos e políticas de SLA.
  - Votação e pareceres em Requisições de Mudança (CAB).
  - Tentativas de autenticação e alterações cadastrais de usuários.
  - Exclusão ou modificação de permissões administrativas.
- **Propriedades da Trilha:**
  - Os registros são estritamente *append-only* (somente inserção): nenhuma rotina da aplicação possui permissão para editar ou deletar registros de histórico e auditoria.
  - Cada evento registra data/hora atômica, endereço IP de origem, agente causador e detalhes das alterações de estado (dados anteriores versus dados novos).

---

## 5. Conformidade com a LGPD (Lei Geral de Proteção de Dados)

O ProntoDesk atende às exigências da Lei nº 13.709/2018 (LGPD):

- **Minimização de Dados:** Coleta estritamente das informações necessárias para a condução do suporte e prestação do serviço.
- **Direito à Portabilidade:** Exportação de dados e históricos de chamados sob demanda do titular ou administrador da organização.
- **Direito ao Esquecimento / Anonimização:** Mecanismos estruturados para anonimizar dados pessoais de colaboradores desligados, preservando as métricas estatísticas e indicadores de SLA sem retenção de dados sensíveis.
- **Tratamento de Anexos Seguros:** Anexos contendo dados pessoais sensíveis contam com armazenamento seguro e controle estrito de download.

---

## 6. Proteção de Anexos & Arquivos

O envio e recuperação de documentos, imagens e arquivos anexados a chamados segue diretrizes rígidas:

- **Assinatura Binária Real (Magic Bytes):** O sistema não confia apenas na extensão do arquivo (`.pdf`, `.png`, etc.), validando a assinatura de cabeçalho do arquivo para evitar injeção de scripts maliciosos.
- **Armazenamento Seguro em Repositório Isolado:** Os arquivos são gravados em buckets privados com prefixos e partições estritamente isoladas por organização cliente.
- **URLs Pré-Assinadas Temporárias:** O download de anexos é realizado exclusivamente através de URLs seguras temporárias (com validade restrita de 15 minutos), impedindo compartilhamento de links públicos e acesso não autorizado.
- **Gestão de Cotas de Armazenamento:** Cada organização possui limites configuráveis de armazenamento em megabytes/gigabytes para evitar abuso de espaço em disco.

---

## 7. Criptografia e Proteção de Comunicação

- **Trânsito de Dados:** Toda comunicação entre clientes e a plataforma é protegida obrigatoriamente por **TLS 1.3** com cifras criptográficas modernas.
- **Senhas de Usuários:** Armazenamento utilizando algoritmos modernos de hashing unidirecional com derivação de chave e salt individualizado por credencial.
- **Proteção contra Ataques Web:** Proteção nativa contra CSRF (Cross-Site Request Forgery), sanitização rigorosa contra XSS (Cross-Site Scripting) e prevenção absoluta contra SQL Injection garantida por ORM e RLS.

---

<div align="center">

> [!NOTE]
> Tem dúvidas sobre a segurança da nossa infraestrutura ou necessita de um relatório detalhado de conformidade?  
> Entre em contato com a equipe de segurança: [prontodesk@cactonext.com.br](mailto:prontodesk@cactonext.com.br)  
> Ambiente de testes: [https://prontodesk.cactonext.com.br](https://prontodesk.cactonext.com.br)

</div>
