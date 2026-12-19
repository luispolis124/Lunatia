# Lunatia

[English](#english) | [Português (Brasil)](#português-brasil)

---

## English

Standalone 3D voxel engine in **Java + LWJGL 3** with modern OpenGL (VAO/VBO/Shaders), focused on architectural clarity, rendering study, and lightweight `16×16` asset pipelines.

### Play & Support the Project
If you want to play **Lunatia** or support its development, visit the official page on itch.io:
- **[Play / Support on itch.io](https://luispolis124.itch.io/lunatia-voxel)**

### What you can study here
- **Rendering & Draw Calls:** batching/grouping by texture/shader, face culling, depth mask management, and GPU resource cleanup.
- **World & Chunks:** procedural generation, safe block lookups, and collisions (`WorldManager.java`).
- **Entities & Physics:** player movement (`Player.java`) and AI/interactions such as milking and drops (`Cow.java`).
- **Combat & Tiers:** raycast/AABB checks, line of sight, critical hits, and progression up to Ruby, Lunatita, Emerald, Amethyst, and Sapphire (`Combat.java`).
- **16×16 Assets:** individual sprites in `resources/textures/items/` and a terrain texture atlas.

### Project Structure
- `src/main/java/org/lunatia/` — engine and entity source code
- `src/main/resources/textures/items/` — `16×16` icons (blocks, buckets, food, tools, and swords)
- `docs/` — quick guides on architecture and sprite creation

### How to Contribute / Study
1. **Fork** the repository.
2. Create a branch (`git checkout -b study/my-improvement`).
3. Keep the project free from unnecessary heavy external dependencies.
4. Open a **Pull Request** explaining what was changed or fixed.

### License
Distributed under the **MIT** License. See `LICENSE`.

---

## Português (Brasil)

Motor voxel 3D standalone em **Java + LWJGL 3** com OpenGL moderno (VAO/VBO/Shaders), foco em clareza arquitetural, estudo de renderização e pipelines leves de assets `16×16`.

### Jogue e Apoie o Projeto
Se quiser jogar **Lunatia** ou apoiar o desenvolvimento do projeto, acesse a página oficial no itch.io:
- **[Jogar / Apoiar no itch.io](https://luispolis124.itch.io/lunatia-voxel)**

### O que você pode estudar aqui
- **Renderização e Draw Calls:** agrupamento por textura/shader, face culling, depth mask e limpeza de recursos GPU.
- **Mundo e Chunks:** geração procedural, leitura segura de blocos e colisões (`WorldManager.java`).
- **Entidades e Física:** movimentação (`Player.java`) e IA/interações como ordenha e drops (`Cow.java`).
- **Combate e Tiers:** raycast/AABB, linha de visão, críticos e progressão até Rubi, Lunatita, Esmeralda, Ametista e Safira (`Combat.java`).
- **Assets 16×16:** sprites individuais em `resources/textures/items/` e atlas de terreno.

### Estrutura do Projeto
- `src/main/java/org/lunatia/` — código-fonte do motor e entidades
- `src/main/resources/textures/items/` — ícones `16×16` (blocos, baldes, comida, ferramentas e espadas)
- `docs/` — guias rápidos de arquitetura e criação de sprites

### Como Contribuir / Estudar
1. Faça um **fork** do repositório.
2. Crie uma branch (`git checkout -b estudo/minha-melhoria`).
3. Mantenha o projeto sem dependências externas pesadas desnecessárias.
4. Abra um **Pull Request** explicando o que foi alterado ou corrigido.

### Licença
Distribuído sob licença **MIT**. Veja `LICENSE`.
