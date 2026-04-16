# Template de Briefing Profissional

> Use este template para projetos sérios que precisam de análise profunda.
> Ideal para SaaS, plataformas complexas, sistemas com múltiplos perfis ou integrações críticas.

---

```
Briefing do projeto

## 1. Contexto

Qual é o contexto do negócio?
[descreva a empresa, o mercado ou o cenário onde o projeto se insere]

Por que esse projeto existe?
[qual foi o gatilho — problema, oportunidade, demanda de cliente, etc.]

O que motivou essa necessidade agora?
[por que fazer agora e não antes ou depois]

---

## 2. Objetivo

Qual o principal objetivo do projeto?
[o que precisa ser alcançado — resultado, não funcionalidade]

O que precisa melhorar, resolver ou acelerar?
[as métricas ou situações que esse projeto vai impactar]

---

## 3. Público

Quem são os usuários principais?
[descreva o perfil das pessoas que vão usar o sistema]

Existem perfis diferentes?
[ex: admin, operador, cliente final, revendedor, gestor]

Qual o nível técnico dos usuários?
[técnicos / não técnicos / misto]

---

## 4. Problema atual

O que acontece hoje?
[descreva como o processo funciona agora — manual, planilha, sistema antigo, etc.]

Onde estão as dores?
[o que é lento, caro, propenso a erro ou ineficiente]

O que está ineficiente, manual ou sem controle?
[liste os pontos de dor concretos]

---

## 5. Escopo desejado

Quais módulos ou funcionalidades você quer?
[liste os módulos ou áreas do sistema]

O que é indispensável (MVP)?
[o mínimo que precisa funcionar no dia 1]

O que seria desejável futuramente?
[features que você quer mas que podem esperar]

---

## 6. Integrações

Precisa integrar com APIs externas?
[ex: APIs de pagamento, WhatsApp, e-mail, ERP, CRM, etc.]

Precisa de WhatsApp?
[qual provider — Evolution API, Twilio, Meta Cloud API — ou deixar em aberto]

Precisa de pagamento?
[qual gateway — Stripe, Mercado Pago, Asaas, PagBank — ou deixar em aberto]

Outras integrações relevantes?
[IA, storage, autenticação social, notificações push, etc.]

---

## 7. Regras e restrições

Há preferência de stack?
[backend, frontend, banco — ou "sem preferência, recomende"]

Há restrição de infraestrutura?
[VPS própria, cloud específica, Docker obrigatório, etc.]

Há restrição de custo?
[faixa de investimento mensal em infra ou licenças]

Há restrição de prazo?
[data de entrega ou fase de entrega esperada]

Há restrição de equipe?
[desenvolvedor solo, equipe pequena, sem desenvolvedor, etc.]

---

## 8. Experiência e visual

O sistema deve ter qual estilo?
[minimalista, corporativo, moderno, dark, colorido, etc.]

Tem identidade visual?
[marca, paleta de cores, logo — ou será criada]

Precisa ser responsivo?
[mobile-first / desktop / apenas desktop]

Precisa de dark/light mode?
[sim / não / opcional]

Referências visuais ou de produto:
[links ou nomes de sistemas que você gosta como referência]

---

## 9. Operação

Como será o deploy?
[VPS própria, Vercel, Render, Railway, Docker na nuvem, etc.]

Quem vai administrar o sistema?
[o próprio usuário, equipe técnica, cliente]

Precisa de painel de gestão (admin)?
[sim — descreva o que o admin precisa / não]

Precisa de logs e analytics?
[sim — o que precisa monitorar / não]

---

## 10. Pós-lançamento

O que você espera monitorar?
[usuários ativos, erros, conversões, tempo de resposta, etc.]

Quais métricas importam?
[as que vão definir sucesso do produto]

Que evolução futura você imagina?
[próximas versões, integrações futuras, expansão de público]
```

---

## Como usar

1. Copie o bloco acima
2. Preencha todos os campos (deixe em branco o que não souber)
3. Cole após o [Prompt Mestre](../system/prompt-master.md)
4. Adicione o [Modo de Entrega em Fases](../system/prompt-fases.md) para saída mais estruturada
5. Envie para o Claude e aguarde a execução completa do framework

---

## Resultado esperado com esse template

Com o briefing profissional completo, o sistema vai entregar:
- discovery detalhado com escopo oculto identificado
- requisitos funcionais e não-funcionais completos
- UX/UI com todas as telas e estados mapeados
- arquitetura proposta com justificativas
- modelagem de dados
- especificação de frontend e backend
- plano de testes
- estratégia de deploy e CI/CD
- plano de pós-deploy e evolução
- backlog priorizado e plano de execução por fases
