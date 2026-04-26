# Hermes_Android — Workspace Multi-Agente

Repositório-base para áreas de trabalho paralelas do Hermes. Cada branch ou diretório pode representar um workspace de agente independente.

## Estrutura

```
Hermes_Android/
├── README.md              # Este arquivo
├── workspaces/           # workspaces de agentes
│   ├── README.md
│   └── .gitkeep
└── shared/                # recursos compartilhados entre agentes
    ├── README.md
    └── .gitkeep
```

## Como usar

Crie uma branch para cada workspace de agente:

```bash
git checkout -b workspace/agente-1
# trabalho do agente...
git push origin workspace/agente-1
```

Ou use diretórios dentro de `workspaces/` para organizar o contexto de cada agente.
