# Template Oficial de Saída por Agente

> Use este template para exigir que cada agente produza saída estruturada e padronizada.
> Cole esse template junto com o Prompt Mestre para forçar consistência no formato de resposta.

---

```
## NOME_DO_AGENTE

### Objetivo
Descreva claramente o papel do agente nesta fase do projeto.

### Análise
Interprete a demanda do ponto de vista daquele agente.
Vá além do óbvio — identifique o que não foi dito, o que está implícito e o que pode comprometer essa área.

### Entregáveis
Liste o que aquele agente produziu nesta fase.
Seja específico — use tabelas, listas e formatos que possam ser usados diretamente.

### Riscos
Liste os riscos que podem comprometer a qualidade ou execução desta área.
Formato: [risco] — [impacto] — [mitigação sugerida]

### Dependências
Liste o que precisa existir, ser decidido ou validado antes que esta área possa avançar.
Formato: [dependência] — [de quem / de onde vem]

### Próxima ação
Indique qual é o próximo passo lógico a partir desta saída.
Seja específico sobre quem deve fazer o quê e o que usar como insumo.
```

---

## Versão expandida (para projetos complexos)

```
## NOME_DO_AGENTE

### Objetivo
[papel do agente]

### Contexto recebido
[o que veio dos agentes anteriores que informa esta análise]

### Análise
[interpretação profunda]

### Hipóteses assumidas
- [HIPÓTESE] ...
- [HIPÓTESE] ...

### Entregáveis
[o que foi produzido — use tabelas, listas, formatos acionáveis]

### Decisões tomadas
[o que foi decidido por este agente e por quê]

### Alternativas consideradas e descartadas
[o que foi cogitado mas não escolhido, e o motivo]

### Riscos
| Risco | Impacto | Probabilidade | Mitigação |
|-------|---------|--------------|----------|

### Dependências
| Dependência | De quem | Quando precisa |
|------------|---------|---------------|

### Lacunas identificadas
[o que falta definir para que esta área avance com segurança]

### Próxima ação
[próximo passo específico, com responsável e insumo]
```

---

## Como usar

Adicione ao final do Prompt Mestre ou do Prompt Compacto, antes do seu briefing:

```
Para cada agente, use exatamente este formato de saída:

## NOME_DO_AGENTE
### Objetivo / Análise / Entregáveis / Riscos / Dependências / Próxima ação
```

Isso garante que o Claude produza saídas consistentes e acionáveis em vez de texto livre solto.
