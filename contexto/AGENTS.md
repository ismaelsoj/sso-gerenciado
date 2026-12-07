<!-- bmad:context -->
<!-- Verified 2026-12-06 against 82c0c69. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## sso-gerenciado — contexto

Repositório de contexto e planejamento de um produto de SSO gerenciado, em fase de validação da ideia. Não há código aqui; o código do produto ficará em outro repositório. Artefatos de planejamento do BMad vão para `_bmad-output/`.

## Políticas

- Use pt-BR em respostas e artefatos, inclusive títulos de seção e de documento. Código, identificadores, caminhos e termos técnicos ficam no original.
- Nunca faça commit nem push; deixe as mudanças no working tree para o usuário. O fluxo do time é branch + PR, sem push direto na `main`.
- Nunca grave segredos (credenciais, client secrets, chaves de assinatura) em arquivos versionados; referencie variável de ambiente ou cofre.
- Nunca edite `.claude/skills/` nem `_bmad/config.toml` à mão: as skills são gerenciadas por `npx skills` (`skills-lock.json`) e a configuração pela skill `bmad`. Personalizações vão em `_bmad/custom/`, via `bmad-customize`.
- Escreva instruções para agentes (AGENTS.md, `_bmad/custom/`, skills) sucintas e otimizadas para LLM: uma linha por regra, sem exemplos ou enumerações supérfluas.

<!-- /bmad:context -->
