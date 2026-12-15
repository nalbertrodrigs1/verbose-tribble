# Planos do Projeto - Corona e Colheita

Este documento contém todos os planos em execução, já executados e em desenvolvimento.

---

## Planos em Execução

### Plano 001: Primeira Fase de Desenvolvimento - Corrigir Erros e Otimizar

**Status:** Em andamento  
**Prioridade:** Alta  
**Responsável:** Game Engine Agent  

**Objetivo:** Concluir a primeira fase de desenvolvimento do projeto **Corona e Colheita**, focando em:

1. Corrigir erros no console do Godot
2. Otimizar o render para deixar menos pesado
3. Finalizar assets no Asset Forge 2D (forge2D)
4. Remover a "proceduralidade" da interface dentro da Godot e finalizá-la no forge2D

**Contexto:** Estamos na **primeira fase de desenvolvimento** do projeto. O projeto está conectado ao repositório remoto:
- **GitHub**: https://github.com/nalbertrodrigs1/verbose-tribble

### Repositórios Relacionados

- **Godot Project**: `projects/Coroa_e_Colheita/` - Desenvolvimento principal do jogo
- **Asset Forge 2D (v2.5)**: `assets/forge2D/` - Criação procedural de assets 2D
- **Asset Forge 3D BB (v2)**: `assets/forge3D_BB/` - Criação procedural de assets 3D

**Dependências:**
- [x] Estrutura de agentes criada
- [x] Memória distribuída configurada
- [x] Git local configurado
- [x] Conexão com GitHub remoto estabelecida
- [ ] Erros no Godot identificados e documentados
- [ ] Assets criados no Asset Forge 2D

**Tarefas:**

#### Tarefa 001: Criar assets básicos de terreno (forge2D)
- [ ] Criar tile de terra (base)
- [ ] Criar tile de grama
- [ ] Criar tile de água
- [ ] Criar tile de rocha
- [ ] Exportar spritesheets e importar para Godot

**Arquivos:**
- `plans/in-progress/001-terreno.md` - Plano detalhado
- `assets/forge2D/tiles/terreno/` - Assets em desenvolvimento

#### Tarefa 002: Criar assets básicos de vegetação (forge2D)
- [ ] Criar tile de árvore
- [ ] Criar tile de arbusto
- [ ] Criar tile de flores
- [ ] Exportar spritesheets e importar para Godot

**Arquivos:**
- `plans/in-progress/002-vegetacao.md` - Plano detalhado
- `assets/forge2D/tiles/vegetacao/` - Assets em desenvolvimento

#### Tarefa 003: Criar assets básicos de estruturas (forge3D_BB)
- [ ] Criar modelo de casa simples
- [ ] Criar modelo de muralha
- [ ] Criar modelo de torre
- [ ] Exportar modelos .glb e importar para Godot

**Arquivos:**
- `plans/in-progress/003-estruturas.md` - Plano detalhado
- `assets/forge3D_BB/models/estruturas/` - Assets em desenvolvimento

#### Tarefa 004: Otimizar render do Godot
- [ ] Reduzir resolução de texturas
- [ ] Usar sprite sheets para reduzir draw calls
- [ ] Implementar LOD (Level of Detail)
- [ ] Otimizar scripts GDScript

**Arquivos:**
- `projects/Coroa_e_Colheita/` - Modificações no projeto Godot
- `plans/in-progress/004-otimizacao.md` - Plano detalhado

#### Tarefa 005: Finalizar interface no forge2D
- [ ] Criar sprites de botões UI
- [ ] Criar sprites de barras de vida/recursos
- [ ] Criar sprites de ícones de menu
- [ ] Exportar e importar para Godot como Textures

**Arquivos:**
- `plans/in-progress/005-ui.md` - Plano detalhado
- `assets/forge2D/ui/` - Assets de interface em desenvolvimento

---

## Planos Já Executados

### Plano 000: Configuração Inicial do Projeto

**Status:** Concluído  
**Data de Conclusão:** 2026-12-14  

**Objetivo:** Configurar estrutura inicial do projeto com sistema de agentes e memória distribuída.

**Tarefas:**
- [x] Criar estrutura de repositórios (agents, docs, projects)
- [x] Configurar AGENTS.md com hierarquia de agentes
- [x] Configurar memória distribuída para cada agente
- [x] Configurar Git local e conectar ao remoto
- [x] Limpar arquivos grandes que excedem limite do GitHub

**Entregáveis:**
- `AGENTS.md` - Documentação da hierarquia de agentes
- `docs/` - Pasta de documentação
- `.agents/` - Repositório de agentes com memória distribuída
- Git configurado e conectado ao remoto

---

## Planos em Desenvolvimento

### Plano 010: Sistema de Combate

**Status:** Em desenvolvimento  
**Prioridade:** Média  
**Responsável:** Combat Agent  

**Objetivo:** Implementar sistema de combate completo para unidades militares, inimigos e NPCs.

**Tarefas:**
- [ ] Definir tipos de dano (físico, mágico, elemental)
- [ ] Implementar cálculo de dano baseado em arma/armadura
- [ ] Criar animações de ataque para cada tipo de unidade
- [ ] Implementar sistema de flechas/projéteis
- [ ] Criar formação de batalha básica

**Arquivos:**
- `projects/Coroa_e_Colheita/scripts/combat/` - Scripts de combate
- `plans/in-development/010-combate.md` - Plano detalhado

---

### Plano 020: Sistema de IA (Behavior Trees)

**Status:** Em desenvolvimento  
**Prioridade:** Alta  
**Responsável:** AI Agent  

**Objetivo:** Implementar árvores de comportamento para controle de unidades militares, habitantes da vila e inimigos.

**Tarefas:**
- [ ] Criar estrutura básica de Behavior Tree em GDScript
- [ ] Implementar nodes: Selector, Sequence, Decorator, Action
- [ ] Criar estados: Idle, Walk, Attack, Hit, Dead
- [ ] Implementar pathfinding simples (move to position)
- [ ] Integrar com sprites criados no Art Agent

**Arquivos:**
- `projects/Coroa_e_Colheita/scripts/ai/` - Scripts de IA
- `plans/in-development/020-ia.md` - Plano detalhado
- `agents/AIAgent/plans/in-development/` - Memória do AI Agent

---

### Plano 030: Sistema de Economia e Construção

**Status:** Em desenvolvimento  
**Prioridade:** Média  
**Responsável:** Build Agent  

**Objetivo:** Implementar sistema de economia (recursos, comércio) e construção (casas, muralhas, torres).

**Tarefas:**
- [ ] Criar sistema de recursos (madeira, pedra, comida, ouro)
- [ ] Implementar coleta de recursos
- [ ] Criar sistema de construção
- [ ] Implementar mercado/comércio
- [ ] Criar NPCs com comportamentos específicos (camponês, carpinteiro, pedreiro, ferreiro)

**Arquivos:**
- `projects/Coroa_e_Colheita/scripts/economy/` - Scripts de economia
- `projects/Coroa_e_Colheita/scripts/building/` - Scripts de construção
- `plans/in-development/030-economia.md` - Plano detalhado

---

## Estrutura de Memória dos Agentes

Cada agente possui sua própria pasta dedicada com:

```
agents/
├── GameEngineAgent/
│   ├── handoff/                    # Handoffs recebidos de outros agentes
│   ├── memory/                     # Memória do agente (contexto, histórico)
│   │   ├── context.md              # Contexto atual
│   │   ├── progress.md             # Progresso realizado
│   │   └── decisions.md            # Decisões tomadas
│   ├── activity-history/           # Histórico de atividades executadas
│   └── plans/
│       ├── in-progress/            # Planos em execução
│       └── in-development/          # Planos em desenvolvimento
├── ArtAgent/
│   ├── handoff/
│   ├── memory/
│   ├── activity-history/
│   └── plans/
├── AI Agent/
│   ├── handoff/
│   ├── memory/
│   ├── activity-history/
│   └── plans/
├── BuildAgent/
│   ├── handoff/
│   ├── memory/
│   ├── activity-history/
│   └── plans/
└── CombatAgent/
    ├── handoff/
    ├── memory/
    ├── activity-history/
    └── plans/
```

---

## Instruções para Agentes Usarem Git

### Princípios Básicos

1. **Commits pequenos e frequentes** - Cada commit deve fazer uma coisa única
2. **Mensagens descritivas** - Descreva o que foi feito, não como
3. **Organize por funcionalidade** - Use convenções de mensagens (feat, fix, chore, etc.)

### Convenção de Commits

```
<tipo>: <descrição curta>

<body detalhado se necessário>

<tipo>: feat, fix, chore, refactor, test, docs, style, perf, ci
```

### Exemplos de Commits

```bash
# Novo recurso
git commit -m "feat: adicionar sistema de combate corpo a corpo"

# Correção de bug
git commit -m "fix: corrigir cálculo de dano em ataques à distância"

# Documentação
git commit -m "docs: atualizar README com nova estrutura de assets"

# Refatoração
git commit -m "refactor: simplificar lógica de pathfinding"
```

### Fluxo de Trabalho Sugerido

1. **Criar branch para funcionalidade:**
   ```bash
   git checkout -b feature/nome-da-funcionalidade
   ```

2. **Fazer commits organizados:**
   ```bash
   git add . && git commit -m "feat: passo 1 da funcionalidade"
   git add . && git 
