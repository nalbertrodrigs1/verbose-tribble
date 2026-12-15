# Corona e Colheita - Medieval Strategy Game

Projeto de jogo estratégico medieval com estilo isométrico 2:1, pintado à mão.

## Estrutura do Projeto

```
feramentas e engine/
├── docs/                          # Documentação do projeto
│   ├── README.md                  # Este arquivo
│   ├── AGENTS.md                  # Hierarquia de agentes
│   └── PLANS.md                   # Planos em execução
├── projects/Coroa_e_Colheita/     # Projeto Godot principal
│   ├── assets/                    # Assets para o jogo
│   │   ├── forge2D/               # Assets 2D procedurais
│   │   └── forge3D_BB/            # Assets 3D (Blockbench)
│   ├── scenes/                    # Cenas Godot
│   ├── scripts/                   # Scripts Godot
│   └── project.godot              # Configuração do projeto
├── assets/                        # Repositórios de assets procedurais
│   ├── forge2D/                   # Asset Forge 2D v2.5
│   │   ├── README.md              # Documentação
│   │   └── [scripts/]             # Scripts de geração procedural
│   └── forge3D_BB/                # Asset Forge 3D BB v2
│       ├── README.md              # Documentação
│       └── [scripts/]             # Scripts de geração procedural
├── Tools/                         # Ferramentas auxiliares
├── .agents/                       # Agentes do sistema
├── .gitignore                     # Regras de ignore do Git
└── AGENTS.md                      # Instruções dos agentes
```

## Repositórios de Assets Procedurais

### Asset Forge 2D (v2.5)
- **Localização:** `assets/forge2D/`
- **Propósito:** Criação procedural de assets 2D para o jogo
- **Output final:** Spritesheets PNG com alpha channel
- **Uso no projeto:** Assets serão gerados aqui e importados para Godot

### Asset Forge 3D BB (v2)
- **Localização:** `assets/forge3D_BB/`
- **Propósito:** Criação procedural de assets 3D via Blockbench
- **Output final:** Modelos .glb/.gltf otimizados
- **Uso no projeto:** Assets serão gerados aqui e importados para Godot

## Workflow de Desenvolvimento

### Fase 1: Primeiros Passos (Atual)
- [x] Estrutura de repositórios criada
- [ ] Criar assets básicos 2D (terra, água, grama, rocha) no forge2D
- [ ] Criar assets básicos 3D (árvores, pedras) no forge3D_BB
- [ ] Importar assets para projeto Godot
- [ ] Configurar tilemap layer com assets procedurais

### Fase 2: Otimização e Testes
- [ ] Corrigir erros no console do Godot
- [ ] Otimizar render performance
- [ ] Testar gameplay básico

### Fase 3: Conteúdo Completo
- [ ] Criar todas as tiles necessárias (vegetação, água, estruturas)
- [ ] Criar sprites de unidades e NPCs
- [ ] Implementar sistemas completos no Godot
- [ ] Finalizar assets no forge2D/forge3D_BB

## Integração com Agentes

O projeto utiliza um sistema de **múltiplos harnesses** com memória distribuída:

1. **Game Engine Agent:** Gerencia o desenvolvimento no Godot
2. **Art Agent:** Cria assets 2D (sprites, interfaces)
3. **Build Agent:** Gerencia a estrutura do projeto
4. **AI Agent:** Implementa comportamentos das unidades
5. **Combat Agent:** Implementa sistema de combate

### Workflow dos Agentes

```mermaid
graph TD
    A[Plano em Desenvolvimento] --> B[Agentes Executam]
    B --> C{Tipo de Asset}
    C -->|2D| D[Art Agent - forge2D]
    C -->|3D| E[Build Agent - forge3D_BB]
    D --> F[Godot - Import Assets]
    E --> F
    F --> G[Testes e Feedback]
    G --> H{Precisa de Ajuste?}
    H -->|Sim| D
    H -->|Não| I[Entregável Finalizado]
```

## Comandos Úteis

### Git
```bash
# Verificar status
git status

# Ver commits
git log --oneline

# Fazer commit
git add . && git commit -m "descrição"

# Fazer push
git push origin main
```

### Asset Forge 2D
```bash
cd assets/forge2D
python script_nova_tile.py --type terra --style medieval
```

### Asset Forge 3D BB
```bash
cd assets/forge3D_BB
python script_novo_modelo.py --shape box --output tree.glb
```

## Links Úteis

- **Projeto Godot:** `projects/Coroa_e_Colheita/`
- **Asset Forge 2D (v2.5):** `C:\Users\Nalbert\Documents\feramentas e engine\assets\forge2D\`
- **Asset Forge 3D BB (v2):** `C:\Users\Nalbert\Documents\feramentas e engine\assets\forge3D_BB\`
- **Repositório GitHub:** https://github.com/nalbertrodrigs1/verbose-tribble

## Notas Importantes

1. **Assets procedurais são gerados nos repositórios de assets** e depois importados para Godot
2. **Não há proceduralidade na interface do Godot** - tudo é manual ou importado
3. **Git é usado para versionar o projeto principal e os repositórios de assets**
4. **Agentes devem usar git adequadamente** para commits organizados

---

**Última atualização:** 2026-12-14
