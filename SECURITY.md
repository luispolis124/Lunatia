# Security Policy — Lunatia (formerly LunaWorld)

[English](#english) | [Português (Brasil)](#português-brasil)

---

## English

### Supported Versions
Currently, only the active development branch (`main`) and early alpha builds (`0.1.0-SNAPSHOT`) receive security fixes and patches.

### Reporting a Vulnerability
Please **do not** open a public GitHub Issue for security vulnerabilities, exploits, or unsafe data-loading bugs.

Instead, report them privately via email:
- **Email:** luisfelipovi@gmail.com
- **Subject:** `[SECURITY] Lunatia — <short description>`

Include as much context as possible so it can be reproduced safely:
1. Affected version, commit hash, or build (`0.1.0-SNAPSHOT`).
2. Environment details (OS, Java 21 distribution, Gradle/Maven, GPU/OpenGL driver).
3. Steps to reproduce or a minimal proof-of-concept (such as a crafted JSON entity/world file).
4. Potential impact (crash, arbitrary file read/write, memory exhaustion, or desync).

### What to Expect
- **Acknowledgment:** Best-effort response within a few days.
- **Triage & Fix:** Fixes are prepared privately before being pushed to `main` or mentioned in release notes.
- **Credit:** Responsible reporters can be credited in the changelog if desired.

### Project-Specific Safety Notes
- **Data-Driven JSON & Models:** Treat custom entity JSONs, `.geo.json` models, and world/save files from untrusted sources with caution (validate paths, bounds, and sizes before loading).
- **No Secrets in Repo:** Never commit API keys, tokens, credentials, or local `.env` / `*.local` files.
- **Clean Assets:** Do not bundle copyrighted ROMs, extracted binaries, or third-party executables in releases.

---

## Português (Brasil)

### Versões Suportadas
No momento, apenas a branch ativa de desenvolvimento (`main`) e as builds iniciais em alpha (`0.1.0-SNAPSHOT`) recebem correções de segurança.

### Como Reportar uma Vulnerabilidade
Por favor, **não** abra uma Issue pública no GitHub para falhas de segurança, exploits ou bugs perigosos de carregamento de dados.

Envie o relato de forma privada por e-mail:
- **E-mail:** luisfelipovi@gmail.com
- **Assunto:** `[SECURITY] Lunatia — <resumo curto>`

Inclua o máximo de detalhes possível para reprodução segura:
1. Versão afetada, hash do commit ou build (`0.1.0-SNAPSHOT`).
2. Ambiente (sistema operacional, distribuição do Java 21, Gradle/Maven, driver GPU/OpenGL).
3. Passos para reproduzir ou um exemplo mínimo (como um JSON de entidade ou arquivo de mundo alterado).
4. Impacto estimado (travamento, leitura/escrita indevida de arquivos, estouro de memória ou dessincronia).

### O que Esperar
- **Confirmação:** Resposta assim que possível, dentro de alguns dias.
- **Correção:** O ajuste é preparado antes de ir para a `main` ou aparecer nas notas da versão.
- **Créditos:** Quem reportar com responsabilidade pode receber crédito no changelog, se quiser.

### Cuidados Específicos do Projeto
- **JSONs, Modelos e Saves:** Trate definições JSON de entidades, modelos `.geo.json` e mundos/saves de terceiros com cautela (valide caminhos, limites e tamanhos ao carregar).
- **Sem Segredos no Repositório:** Nunca faça commit de chaves de API, tokens, credenciais ou arquivos `.env` / `*.local`.
- **Assets Limpos:** Não inclua ROMs protegidas, binários extraídos ou executáveis de terceiros nos releases.
