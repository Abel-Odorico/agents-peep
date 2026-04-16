# Exemplo: SaaS de Gestão de Clientes via WhatsApp

> Este arquivo mostra um briefing real e o resultado esperado do sistema de agentes.
> Use como referência para entender como o framework funciona na prática.

---

## Briefing de entrada

```
Quero criar uma plataforma SaaS para gestão de clientes via WhatsApp para pequenas empresas.

O sistema deve permitir:
- cadastro de clientes
- histórico de conversas
- lembretes automáticos
- campanhas de mensagens
- dashboard com métricas
- planos de assinatura
- integração com WhatsApp

Preciso de:
- painel admin (gestão da plataforma)
- painel do cliente (cada empresa usa sua conta)
- tema claro/escuro
- interface moderna e responsiva
- sistema escalável

Stack: PHP MVC + Tailwind + MySQL, mas aceito recomendação melhor.

Preciso que o sistema seja pensado do discovery até o pós-deploy.
```

---

## O que o sistema vai produzir

### 1. Resumo executivo

- **Objetivo principal:** plataforma SaaS multi-tenant para PMEs gerenciarem relacionamento com clientes via WhatsApp
- **Problema que resolve:** gestão manual de conversas, sem histórico centralizado, sem automações e sem visibilidade de métricas
- **Público-alvo:** pequenas empresas com time de vendas ou atendimento — donos, gestores, atendentes
- **Resultado esperado:** PME consegue gerenciar clientes, enviar campanhas e acompanhar resultados sem depender de planilhas ou WhatsApp pessoal
- **Hipóteses iniciais:**
  - [HIPÓTESE] Integração com WhatsApp via Evolution API ou similar
  - [HIPÓTESE] Planos de assinatura com cobrança recorrente (Stripe ou Mercado Pago)
  - [HIPÓTESE] Cada empresa tem sua própria instância de WhatsApp conectada

---

### 2. Leitura estratégica do PO Master

**Visão do produto:** SaaS B2B focado em PMEs que precisam profissionalizar o atendimento e vendas via WhatsApp.

**Proposta de valor:** centralizar conversas, automatizar follow-ups, e dar visibilidade de resultados — tudo em um painel simples.

**MVP (o que precisa funcionar no lançamento):**
- Cadastro de empresa + plano de assinatura
- Conexão de instância WhatsApp
- Cadastro e listagem de contatos
- Histórico de conversas
- Dashboard básico (mensagens enviadas, recebidas, contatos ativos)
- Painel admin para gestão de clientes SaaS

**V1 (versão estável):**
- Campanhas de mensagens
- Lembretes automáticos
- Templates de mensagens
- Relatórios de desempenho
- Notificações internas

**Futuro (V2+):**
- IA para sugestão de respostas
- Integração com CRM externos
- App mobile
- Multi-canal (Telegram, Instagram)
- Automações com fluxo visual (no-code)

**Riscos principais:**
- Limite de instâncias WhatsApp por plano não definido
- Política de uso do WhatsApp (risco de banimento)
- Complexidade de multi-tenancy no banco
- Billing e gestão de inadimplência

---

### 3. Exemplo de saída do AGENTE_DISCOVERY

**Problema central:** PMEs usam WhatsApp pessoal para atender clientes, sem histórico, sem organização e sem métricas. Quando o vendedor sai, o histórico some.

**Objetivos implícitos:**
- Reter histórico de conversas independente de quem atende
- Permitir que múltiplos atendentes usem o mesmo número
- Dar ao dono da empresa visibilidade do que está acontecendo

**Escopo oculto identificado:**
- Sistema de permissões por empresa (dono vs atendente)
- Gestão de múltiplos atendentes por empresa
- Regra de limite por plano (quantas instâncias, quantos contatos, quantas campanhas)
- Processo de onboarding da empresa no SaaS
- Fluxo de cancelamento e reativação de plano
- Notificação quando o plano está para vencer

**Hipóteses:**
- [HIPÓTESE] Uma empresa = uma instância WhatsApp no MVP
- [HIPÓTESE] Planos com valores fixos mensais
- [HIPÓTESE] Auto-serviço (sem onboarding assistido)

**Perguntas críticas:**
1. Uma empresa pode ter múltiplos números de WhatsApp?
2. Qual o provider de WhatsApp preferido (Evolution API, Twilio, Meta Cloud)?
3. Qual o gateway de pagamento?
4. O admin pode acessar as conversas dos clientes?
5. Haverá período de trial?

---

### 4. Exemplo de saída do AGENTE_ARQUITETURA

**Stack recomendada:**

| Camada | Tecnologia | Justificativa |
|--------|------------|---------------|
| Frontend | React + Vite + Tailwind | Melhor DX e ecossistema do que PHP MVC para SaaS moderno |
| Backend | Laravel (PHP) | Robustez, Eloquent ORM, queues nativas, multi-tenancy fácil |
| Banco | MySQL / PostgreSQL | Familiar, maduro, suporta multi-tenancy bem |
| Cache/Queue | Redis | Filas para mensagens, cache de sessão |
| WhatsApp | Evolution API | Open source, self-hosted, webhooks, multi-instâncias |
| Storage | S3 / MinIO | Mídia das conversas (fotos, docs, áudio) |
| Deploy | Docker + VPS | Controle total, custo baixo |

**Módulos internos:**
- `auth` — login, sessão, multi-tenant
- `tenants` — empresas, planos, limites
- `contacts` — cadastro, histórico
- `conversations` — mensagens, threads
- `campaigns` — criação, envio, relatório
- `billing` — planos, cobranças, webhooks de pagamento
- `admin` — gestão da plataforma (super admin)

---

### 5. Backlog consolidado (MVP)

**Épico: Autenticação e Multi-tenancy**
- Cadastro de empresa + plano de teste
- Login/logout
- Perfis: super-admin, admin-empresa, atendente

**Épico: Integração WhatsApp**
- Conectar instância (QR code)
- Receber mensagens (webhook)
- Enviar mensagens
- Status de conexão

**Épico: Contatos**
- Cadastrar contato manualmente
- Importar CSV
- Histórico de conversas por contato

**Épico: Dashboard**
- Mensagens enviadas/recebidas
- Contatos ativos
- Status da instância

**Épico: Admin SaaS**
- Listar empresas
- Gerenciar planos
- Ver status das instâncias

---

### 6. Plano de execução

**Fase 0 — Fundação (semanas 1-2)**
- Setup de projeto (Laravel + React + Docker)
- Multi-tenancy (empresas isoladas)
- Autenticação e perfis
- Admin básico

**Fase 1 — MVP (semanas 3-5)**
- Conexão WhatsApp (QR + webhook)
- Receber e enviar mensagens
- Cadastro de contatos
- Dashboard básico
- Deploy em staging

**Fase 2 — V1 (semanas 6-8)**
- Campanhas
- Templates
- Lembretes
- Billing (planos + pagamento)
- Deploy em produção

**Fase 3 — Estabilização**
- Testes com usuários reais
- Ajustes de performance
- Monitoramento e logs
- Backlog de V2

---

### 7. Próximo passo recomendado

Definir o provider de WhatsApp (Evolution API vs alternativa) e o gateway de pagamento antes de iniciar o desenvolvimento, pois ambas as decisões impactam arquitetura, banco de dados e fluxo de onboarding.

Depois: criar o repositório, configurar Docker Compose com Laravel + React + Redis + MySQL e implementar o módulo de autenticação com multi-tenancy.
