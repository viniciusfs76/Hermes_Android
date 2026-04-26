# Hermes_Android — Repositório Multi-Agente

Este repositório serve como base para múltiplos workspaces de agentes Hermes trabalhando em paralelo, cada um com seu próprio contexto isolado.

---

## Conceito

Agentes Hermes são instâncias que trabalham de forma independente. Para permitir que múltiplos agentes operem simultaneamente sem interferir uns nos outros, cada um recebe:

- **Branch própria** — isolada por Git
- **Diretório de trabalho** — dentro de `workspaces/<agente>/`
- **Contexto persistente** — arquivos que sobrevivem entre sessões

---

## Estrutura

```
Hermes_Android/
├── README.md                      # Este arquivo
├── workspaces/                    # Diretório principal de workspaces
│   ├── agente_1/                   # Workspace do Agente 1
│   │   ├── context.md              # Contexto e objetivos
│   │   ├── tasks/                 # Tarefas pendentes/concluídas
│   │   └── results/               # Resultados de execução
│   ├── agente_2/                  # Workspace do Agente 2
│   └── ...
└── shared/                        # Recursos compartilhados entre agentes
    ├── memory.md                  # Memória global (contexto persistente)
    └── resources/                 # Arquivos utilitários compartilhados
```

---

## Como usar

### 1. Criar um novo workspace de agente

```bash
# Clone o repositório
git clone https://github.com/viniciusfs76/Hermes_Android.git
cd Hermes_Android

# Crie uma branch para o novo agente
git checkout -b workspace/nome-do-agente

# Crie a estrutura do workspace
mkdir -p workspaces/nome-do-agente/{tasks,results}
touch workspaces/nome-do-agente/context.md
touch workspaces/nome-do-agente/tasks/.gitkeep
touch workspaces/nome-do-agente/results/.gitkeep

# Commit e push
git add .
git commit -m "Workspace: nome-do-agente"
git push origin workspace/nome-do-agente
```

### 2. Dentro de cada workspace, cada agente mantém:

**`context.md`** — Define o propósito e estado do agente:
```
# Agente: Pesquisa Brasil
- Objetivo: Pesquisar e monitorar tópicos sobre o Brasil
- Status: Ativo
- Última execução: 2026-04-26
- Memória: ...
```

**`tasks/`** — Lista de tarefas a executar:
```
tasks/
├── pending/        # Tarefas pendentes
└── done/           # Tarefas concluídas
```

**`results/`** — Resultados e artefatos gerados:
```
results/
├── 2026-04-26_relatorio.md
└── dados_extraidos.json
```

### 3. Sincronização entre agentes

Quando um agente termina, ele pode salvar contexto relevante em `shared/memory.md` para que outros agentes tenham acesso:

```bash
# Atualizar memória compartilhada
cd shared
echo "## Atualização Agente 1 - $(date)" >> memory.md
git add memory.md
git commit -m "Update shared memory"
git push
```

---

## Comandos úteis do Git

```bash
# Listar todos os workspaces (branches)
git branch -a | grep workspace

# Trocar de workspace
git checkout workspace/nome-do-agente

# Ver diferença entre workspaces
git diff workspace/agente_1 workspace/agente_2 -- workspaces/

# Merge de resultados de um workspace para main
git checkout main
git merge workspace/nome-do-agente

# Rebase de workspace sobre main atualizado
git checkout workspace/nome-do-agente
git rebase main
```

---

## Boas práticas

1. **Um workspace por tarefa ou projeto** — Não misturar contextos diferentes no mesmo workspace
2. **Commits frequentes** — Agentes devem commitar resultados parciais para não perder progresso
3. **Context.md atualizado** — Manter o arquivo de contexto sempre com o estado atual
4. **Usar `shared/` para comunicação** — Quando um agente precisa informar outro, escrever em `shared/memory.md`
5. **Branches efêmeras** — workspaces podem ser descartados após conclusão com `git branch -d workspace/nome`

---

## Exemplo de ciclo de vida

```
1. Criar workspace:  git checkout -b workspace/pesquisa-brasil
2. Agente faz trabalho e commita resultados
3. Agente atualiza shared/memory.md com achados importantes
4. Outro agente pode consultar shared/memory.md para contexto
5. Workspace pode ser mergeado em main quando concluído
```

---

## Notas

- Cada branch `workspace/*` é independente —Commits em uma não afetam as outras até um merge explícito
- `shared/memory.md` é o canal de comunicação entre agentes
- Este repositório funciona como um "quadro branco distribuído" para agentes
