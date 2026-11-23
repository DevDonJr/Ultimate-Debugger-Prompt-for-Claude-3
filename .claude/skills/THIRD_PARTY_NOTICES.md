# Avisos de terceiros

As skills em `.claude/skills/` foram adaptadas (traduzidas, resumidas e
reescritas como instruções Markdown independentes) a partir do ECC.

- Projeto: ECC — https://github.com/affaan-m/ECC
- Versão de referência: tag `v2.2.3`
- Commit exato: `c05b2d6614f62f6db0047669aa4eefb223d478f9`
  ("chore: retire the Everything Claude Code name, ECC only (#3330)", 2026-10-01)
- Licença: MIT (texto abaixo)

| Skill local | Arquivos de origem no ECC v2.2.3 |
|---|---|
| `planejar-implementacao` | `commands/plan.md`, `agents/planner.md` |
| `design-interface` | `skills/frontend-design-direction/SKILL.md` |
| `depurar-bug` | `skills/orch-fix-defect/SKILL.md`, `skills/orch-pipeline/SKILL.md`, `agents/code-explorer.md` (e o `prompt.txt` deste repositório) |
| `revisar-codigo` | `commands/code-review.md`, `agents/code-reviewer.md` |

O que ficou de fora de propósito: plugin, marketplace, hooks, servidores MCP,
agentes, scripts executáveis, scripts de instalação, downloads automáticos,
observação de ferramentas, gravação ou resumo de transcrições e chamadas
externas obrigatórias. As referências a subagentes e a outros comandos do ECC
foram substituídas por passos inline. A publicação no GitHub e a gravação de
arquivos passaram a ser opcionais, só com pedido explícito.

Observação: a cópia do ECC instalada pelo ambiente estava em
`main@4adeee6732a12d1540f49a4d50a38ce8c97f9a53` (o arquivo `VERSION` também diz
2.2.3). Os arquivos de origem acima são idênticos nos dois commits, exceto
`skills/frontend-design-direction/SKILL.md`, que no `main` ganhou um script
`check-evidence.js` e um MCP opcional. A adaptação segue a versão da tag.

## Licença do ECC

```
MIT License

Copyright (c) 2026 Affaan Mustafa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
