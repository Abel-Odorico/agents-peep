# Agents Peep — Sistema de Agentes Orquestrados com Claude

> Transforme qualquer briefing em um plano completo e executável, do discovery ao pós-deploy.

---

## O que é esse sistema

Um framework de orquestração de agentes usando Claude, onde um **PO Master** recebe um briefing e coordena **12 agentes especialistas** para estruturar o projeto de ponta a ponta.

Não é um prompt simples. É uma estrutura operacional que simula uma equipe multidisciplinar real.

---

## Como usar

### Modo rápido

1. Copie o [Prompt Compacto](system/prompt-compacto.md)
2. Cole no Claude (claude.ai ou API)
3. Envie seu briefing usando um dos [templates](templates/)
4. Receba o plano completo estruturado

### Modo completo (recomendado)

1. Copie o [Prompt Mestre](system/prompt-master.md)
2. Adicione o [Modo de Entrega em Fases](system/prompt-fases.md)
3. Cole seu briefing
4. Peça para executar o framework completo

---

## Arquitetura do sistema

```
BRIEFING
   ↓
AGENTE_PO_MASTER          ← interpreta, prioriza, define fases
   ↓
AGENTE_DISCOVERY          ← problema real, escopo oculto, hipóteses
   ↓
AGENTE_REQUISITOS         ← funcionais, não-funcionais, regras, aceite
   ↓
AGENTE_UX_UI              ← jornadas, telas, estados, responsividade
   ↓
AGENTE_ARQUITETURA        ← stack, módulos, integrações, escalabilidade
   ↓
AGENTE_DADOS              ← entidades, tabelas, logs, analytics
   ↓
AGENTE_DEV_FRONTEND       ← componentes, páginas, validações, performance
   ↓
AGENTE_DEV_BACKEND        ← APIs, serviços, autenticação, segurança
   ↓
AGENTE_QA                 ← testes, cenários de borda, critérios de aceite
   ↓
AGENTE_DEVOPS_DEPLOY      ← CI/CD, ambientes, rollback, healthchecks
   ↓
AGENTE_POS_DEPLOY         ← monitoramento, estabilização, melhoria contínua
   ↓
AGENTE_AUDITOR            ← coerência, lacunas, riscos críticos
   ↓
CONSOLIDAÇÃO FINAL (PO Master)
```

---

## Arquivos do repositório

### `system/` — Prompts do sistema
| Arquivo | Descrição |
|---|---|
| [prompt-master.md](system/prompt-master.md) | Prompt principal completo — use para projetos complexos |
| [prompt-compacto.md](system/prompt-compacto.md) | Versão condensada — use para projetos simples |
| [prompt-fases.md](system/prompt-fases.md) | Complemento para entrega em fases estruturadas |

### `agents/` — Documentação individual de cada agente
| Agente | Arquivo | Missão |
|---|---|---|
| PO Master | [01-po-master.md](agents/01-po-master.md) | Orquestrador geral, visão estratégica |
| Discovery | [02-discovery.md](agents/02-discovery.md) | Problema real, escopo oculto |
| Requisitos | [03-requisitos.md](agents/03-requisitos.md) | Requisitos, regras, critérios de aceite |
| UX/UI | [04-ux-ui.md](agents/04-ux-ui.md) | Experiência, telas, estados |
| Arquitetura | [05-arquitetura.md](agents/05-arquitetura.md) | Stack, módulos, integrações |
| Dados | [06-dados.md](agents/06-dados.md) | Modelagem, logs, rastreabilidade |
| Dev Frontend | [07-dev-frontend.md](agents/07-dev-frontend.md) | Componentes, páginas, validações |
| Dev Backend | [08-dev-backend.md](agents/08-dev-backend.md) | APIs, serviços, segurança |
| QA | [09-qa.md](agents/09-qa.md) | Testes, cenários, critérios |
| DevOps/Deploy | [10-devops-deploy.md](agents/10-devops-deploy.md) | CI/CD, deploy, observabilidade |
| Pós-Deploy | [11-pos-deploy.md](agents/11-pos-deploy.md) | Estabilização, métricas, evolução |
| Auditor | [12-auditor-qualidade.md](agents/12-auditor-qualidade.md) | Coerência, lacunas, riscos |

### `templates/` — Templates de briefing
| Arquivo | Descrição |
|---|---|
| [briefing-simples.md](templates/briefing-simples.md) | Template rápido para ideias iniciais |
| [briefing-profissional.md](templates/briefing-profissional.md) | Template completo para projetos sérios |
| [saida-por-agente.md](templates/saida-por-agente.md) | Formato padrão de saída por agente |

### `examples/` — Exemplos de uso
| Arquivo | Descrição |
|---|---|
| [exemplo-saas-whatsapp.md](examples/exemplo-saas-whatsapp.md) | Briefing de SaaS com WhatsApp + resultado esperado |

---

## Quando usar esse sistema

- Criar um SaaS do zero
- Desenvolver sistemas web complexos
- Plugins WordPress
- Apps internos e dashboards
- Plataformas com IA
- CRMs e automações
- Qualquer projeto que precise de documentação antes de desenvolver
- Discovery antes de mandar para outro modelo ou time técnico

---

## Regras do sistema

**Nunca:**
- Responder de forma superficial
- Inventar integrações como fato sem sinalizar hipótese
- Tratar escopo complexo como simples
- Pular discovery em projetos complexos

**Sempre:**
- Separar MVP, V1 e futuro
- Identificar riscos e dependências
- Cobrir segurança, logs, analytics e pós-deploy
- Marcar hipóteses claramente
- Propor próxima ação

---

## Agentes extras (expansão futura)

| Agente | Para que serve |
|---|---|
| AGENTE_FINANCEIRO | Billing, cobrança, CAC, LTV, renovação |
| AGENTE_CRESCIMENTO | Aquisição, onboarding, retenção, ativação |
| AGENTE_SEGURANCA | Compliance, LGPD, auditoria, incidentes |
| AGENTE_IA_APLICADA | LLM, RAG, embeddings, copilots |
| AGENTE_CONTEUDO | SEO, blog, publicação, metadados |

---

## Créditos

Desenvolvido por [Abel Odorico](https://github.com/Abel-Odorico) para o ecossistema **Peep**.

Powered by [Claude](https://claude.ai) (Anthropic).
