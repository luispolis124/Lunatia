# Contributing to Lunatia (formerly LunaWorld)

[English](#english) | [Português (Brasil)](#português-brasil)

---

## English

Thank you for your interest in contributing to **Lunatia** (`org.lunatia`). Whether you are fixing a bug, optimizing rendering, or improving documentation, your help is welcome!

### 1. Code & Asset Licensing Rules
- **Source Code:** By submitting a Pull Request, you agree that your code contributions will be licensed under the **MIT License** (`LICENSE`).
- **Art & Assets:** Original `16×16` sprites, textures, and audio in `src/main/resources/` are **All Rights Reserved**.
- **No Copyrighted Assets:** Never submit proprietary ROMs, extracted textures, sounds, or code from commercial games (such as Minecraft or others). All assets and implementations must be 100% original.

### 2. Development Setup
- **Java 21** (JDK 21)
- **Gradle** (`gradlew.bat` / `./gradlew`) or **Maven** (`mvn`)
- **OpenGL 3.3+** capable GPU

Clone the repository and compile to verify your setup:
```bash
git clone [https://github.com/luispolis124/Lunatia.git](https://github.com/luispolis124/Lunatia.git)
cd Lunatia
./gradlew compileJava   # Linux/macOS
gradlew.bat compileJava # Windows
# or:
mvn compile

3. Branch & Commit Guidelines
 * Fork the repository.
 * Create a descriptive branch from main:
   * git checkout -b fix/chunk-border-loading
   * git checkout -b feat/new-season-effect
   * git checkout -b docs/architecture-notes
 * Keep commits focused, clear, and free of generated files (build/, target/, saves/, *.log).
 * Respect line endings defined in .gitattributes (LF for .java/.glsl/.md, CRLF for .bat/.cmd).
4. Code Style & Architecture
 * Keep the project lightweight and free of unnecessary heavy external dependencies.
 * Place engine code inside src/main/java/org/lunatia/.
 * Prioritize architectural clarity: clean OpenGL resource cleanup (VAO/VBO/textures/shaders), safe chunk/block lookups, and readable math/physics.
 * Document public methods and tricky rendering/collision logic briefly with comments.
5. Submitting a Pull Request
Before opening a PR, please check:
 * [ ] The project compiles cleanly with Java 21 (gradlew compileJava or mvn compile).
 * [ ] No local saves, logs, or compiled artifacts are included.
 * [ ] No copyrighted or third-party proprietary assets are included.
 * [ ] Your PR description clearly explains what was changed, why, and how to test it.

## Português (Brasil)

Obrigado pelo interesse em contribuir com o **Lunatia** (`org.lunatia`). Seja corrigindo um bug, otimizando a renderização ou melhorando a documentação, sua ajuda é bem-vinda!

### 1. Regras de Licença de Código e Assets
- **Código-fonte:** Ao enviar um Pull Request, você concorda que suas contribuições de código serão licenciadas sob a **Licença MIT** (`LICENSE`).
- **Artes e Assets:** Os sprites `16×16`, texturas e áudios originais em `src/main/resources/` possuem **todos os direitos reservados**.
- **Proibido Assets com Copyright:** Nunca envie ROMs, texturas extraídas, sons ou trechos de código de jogos comerciais/proprietários (como Minecraft ou outros). Todas as implementações e assets devem ser 100% originais.

### 2. Ambiente de Desenvolvimento
- **Java 21** (JDK 21)
- **Gradle** (`gradlew.bat` / `./gradlew`) ou **Maven** (`mvn`)
- GPU com suporte a **OpenGL 3.3+**

Clone o repositório e compile para validar seu ambiente:
```bash
git clone [https://github.com/luispolis124/Lunatia.git](https://github.com/luispolis124/Lunatia.git)
cd Lunatia
./gradlew compileJava   # Linux/macOS
gradlew.bat compileJava # Windows
# ou:
mvn compile
```

### 3. Branches e Commits
1. Faça um **fork** do repositório.
2. Crie uma branch descritiva a partir da `main`:
   - `git checkout -b fix/carregamento-borda-chunk`
   - `git checkout -b feat/novo-efeito-estacao`
   - `git checkout -b docs/notas-arquitetura`
3. Mantenha os commits focados, claros e sem arquivos gerados (`build/`, `target/`, `saves/`, `*.log`).
4. Respeite as quebras de linha definidas no `.gitattributes` (`LF` para `.java`/`.glsl`/`.md`, `CRLF` para `.bat`/`.cmd`).

### 4. Estilo de Código e Arquitetura
- Mantenha o projeto **leve** e sem dependências externas pesadas desnecessárias.
- Coloque o código do motor em `src/main/java/org/lunatia/`.
- Priorize **clareza arquitetural**: limpeza correta de recursos OpenGL (VAO/VBO/texturas/shaders), leitura segura de chunks/blocos e física/matemática legível.
- Documente com comentários curtos os métodos públicos e lógicas mais complexas de renderização ou colisão.

### 5. Enviando um Pull Request
Antes de abrir um PR, verifique:
- [ ] O projeto compila sem erros no Java 21 (`gradlew compileJava` ou `mvn compile`).
- [ ] Nenhum save local, log ou arquivo compilado foi incluído.
- [ ] Nenhum asset proprietário ou protegido por direitos autorais de terceiros foi incluído.
- [ ] A descrição do PR explica claramente **o que** mudou, **por quê** e **como testar**.
