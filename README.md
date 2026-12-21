# Lunatia (formerly LunaWorld)

[English](#english) | [Português (Brasil)](#português-brasil)

---

## English

**Lunatia** *(formerly LunaWorld)* is an open-source standalone 3D voxel engine and sandbox game built from scratch in **Java 21 + LWJGL 3** with modern OpenGL (VAO/VBO/Shaders).

> **About the names:** *Lunatia* is the current name of the engine, repository, and codebase (`org.lunatia`), formerly developed/referred to as *LunaWorld*.

### Why Lunatia is special
Built with architectural clarity, independence, and lightweight `16×16` asset pipelines in mind, Lunatia avoids heavy or proprietary game dependencies. It combines a study-friendly codebase with real sandbox features—such as dynamic seasonal cycles, fast chunk management, responsive first-person rendering, and custom progression tiers.

### Play & Support the Project
If you want to play **Lunatia** or support its development, visit the official page on itch.io:
- **[Play / Support on itch.io](https://luispolis124.itch.io/lunatia-voxel)**

### What you can study & explore here
- **Rendering & Draw Calls:** batching/grouping by texture/shader, face culling, depth mask management, and GPU resource cleanup.
- **First-Person View-Model (`Hand.java`):** custom rendering for tools, food, and blocks with state-based animations (bob, sway, swing, and consume).
- **World & Chunks (`WorldManager.java`):** procedural generation, safe block lookups, boundary-checked mesh rebuilds (`hasCardinalNeighbors`), and collisions.
- **Dynamic Seasons (`Seasons.java`):** configurable seasonal cycles supporting both custom and real-world time modes.
- **Entities & Physics:** player movement (`Player.java`) and AI/interactions such as milking and drops (`Cow.java`).
- **Combat & Tiers (`Combat.java`):** raycast/AABB checks, line of sight, critical hits, and progression up to Ruby, Lunatita, Emerald, Amethyst, and Sapphire.
- **16×16 Assets:** individual sprites in `src/main/resources/textures/items/` and a terrain texture atlas.
- **Clean & Lightweight Stack:** Java 21, LWJGL 3, JOML, FastUtil, Zstd compression, and structured logging—with Gradle and Maven build support.

### Project Structure
- `src/main/java/org/lunatia/` — Lunatia engine, rendering, seasons, and entity source code
- `src/main/resources/textures/items/` — `16×16` icons (blocks, buckets, food, tools, and swords)
- `docs/` — quick guides on architecture and sprite creation

### Building the Project
You can build **Lunatia** using either **Gradle** or **Maven** (requires **Java 21**):
- **Gradle:** `gradlew.bat compileJava` (Windows) or `./gradlew compileJava` (Linux/macOS)
- **Maven:** `mvn compile`

### How to Contribute / Study
1. **Fork** the repository.
2. Create a branch (`git checkout -b study/my-improvement`).
3. Keep the project free from unnecessary heavy or proprietary external dependencies.
4. Open a **Pull Request** explaining what was changed or fixed.

### License
- **Source Code:** Distributed under the **MIT** License. See `LICENSE`.
- **Art & Assets:** Original `16×16` sprites, textures, and audio in `src/main/resources/` are **All Rights Reserved** and may not be redistributed or reused in other projects without permission.

---

## Português (Brasil)

**Lunatia** *(anteriormente LunaWorld)* é um motor voxel 3D open-source standalone e jogo sandbox construído do zero em **Java 21 + LWJGL 3** com OpenGL moderno (VAO/VBO/Shaders).

> **Sobre os nomes:** *Lunatia* é o nome atual do motor, do repositório e do pacote no código-fonte (`org.lunatia`), anteriormente referido como *LunaWorld*.

### Por que a Lunatia é especial
Criada com foco em clareza arquitetural, independência e pipelines leves de assets `16×16`, a engine Lunatia evita dependências pesadas ou proprietárias. Ela une um código-fonte organizado para estudo com recursos reais de sandbox — como estações do ano dinâmicas, gerenciamento rápido de chunks, renderização de mão em primeira pessoa e progressão própria de equipamentos.

### Jogue e Apoie o Projeto
Se quiser jogar **Lunatia** ou apoiar o desenvolvimento do projeto, acesse a página oficial no itch.io:
- **[Jogar / Apoiar no itch.io](https://luispolis124.itch.io/lunatia-voxel)**

### O que você pode estudar e explorar aqui
- **Renderização e Draw Calls:** agrupamento por textura/shader, face culling, depth mask e limpeza de recursos GPU.
- **View-Model em Primeira Pessoa (`Hand.java`):** renderização customizada para ferramentas, comidas e blocos com animações por estado (bob, sway, swing e consumo).
- **Mundo e Chunks (`WorldManager.java`):** geração procedural, leitura segura de blocos, reconstrução otimizada de malhas (`hasCardinalNeighbors`) e colisões.
- **Estações Dinâmicas (`Seasons.java`):** ciclos sazonais configuráveis com suporte a tempo customizado ou tempo real.
- **Entidades e Física:** movimentação (`Player.java`) e IA/interações como ordenha e drops (`Cow.java`).
- **Combate e Tiers (`Combat.java`):** raycast/AABB, linha de visão, críticos e progressão até Rubi, Lunatita, Esmeralda, Ametista e Safira.
- **Assets 16×16:** sprites individuais em `src/main/resources/textures/items/` e atlas de terreno.
- **Stack Limpa e Leve:** Java 21, LWJGL 3, JOML, FastUtil, compressão Zstd e logs estruturados — com suporte a Gradle e Maven.

### Estrutura do Projeto
- `src/main/java/org/lunatia/` — código-fonte do motor Lunatia, renderização, estações e entidades
- `src/main/resources/textures/items/` — ícones `16×16` (blocos, baldes, comida, ferramentas e espadas)
- `docs/` — guias rápidos de arquitetura e criação de sprites

### Como Compilar
Você pode compilar a **Lunatia** com **Gradle** ou **Maven** (requer **Java 21**):
- **Gradle:** `gradlew.bat compileJava` (Windows) ou `./gradlew compileJava` (Linux/macOS)
- **Maven:** `mvn compile`

### Como Contribuir / Estudar
1. Faça um **fork** do repositório.
2. Crie uma branch (`git checkout -b estudo/minha-melhoria`).
3. Mantenha o projeto sem dependências externas pesadas ou proprietárias desnecessárias.
4. Abra um **Pull Request** explicando o que foi alterado ou corrigido.

### Licença
- **Código-fonte:** Distribuído sob licença **MIT**. Veja `LICENSE`.
- **Artes e Assets:** Os sprites `16×16`, texturas e áudios originais em `src/main/resources/` possuem **todos os direitos reservados** e não podem ser redistribuídos ou reutilizados em outros projetos sem permissão.
