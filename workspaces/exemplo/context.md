# Workspace Exemplo — Template de Agente

## Identificação
- **Agente**: Exemplo
- **Criado em**: 2026-04-26
- **Template**: sim (este workspace serve como referência para criar novos)

---

## Objetivo
Este workspace é um template. Para criar um novo, copie a estrutura e ajuste o `context.md`.

---

## Status
- [ ] Em setup
- [ ] Ativo
- [ ] Pausado
- [ ] Concluído

---

## Contexto e Tarefas

### Memória do Agente
_(Use esta seção para salvar informações persistentes entre sessões)_

```
Nenhuma informação salva ainda.
```

### Tarefas Pendentes
_(Liste aqui as tarefas que o agente precisa executar)_

- [ ] Tarefa 1: _descrição_
- [ ] Tarefa 2: _descrição_

### Tarefas Concluídas
_(Liste tarefas finalizadas com data e resultado)_

- _nenhuma_

---

## Configuração

| Campo | Valor |
|-------|-------|
| Branch | `workspace/exemplo` |
| Diretório | `workspaces/exemplo/` |
| Last updated | 2026-04-26 |

---

## Como usar este template

1. Crie uma nova branch a partir de `master`:
   ```bash
   git checkout master
   git checkout -b workspace/nome-do-novo-agente
   ```

2. Copie a estrutura:
   ```bash
   cp -r workspaces/exemplo workspaces/novo-agente
   ```

3. Edite `workspaces/novo-agente/context.md` com as informações do novo agente

4. Commit e push:
   ```bash
   git add .
   git commit -m "Workspace: novo-agente"
   git push origin workspace/novo-agente
   ```
