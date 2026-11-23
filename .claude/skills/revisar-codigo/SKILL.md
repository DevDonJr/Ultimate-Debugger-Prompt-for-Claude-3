---
name: revisar-codigo
description: Revisa as mudanças locais não commitadas ou um pull request (número, URL ou branch) quanto a correção, segurança e manutenção, com filtro de confiança, severidade e veredito. Só publica no GitHub se o usuário pedir.
argument-hint: "[vazio = mudanças locais | número/URL do PR | branch]"
disable-model-invocation: true
---

# Revisar código

**Entrada**: $ARGUMENTS

Trabalhe inline, nesta conversa. Não crie subagentes. A revisão é **somente
leitura**: não altere arquivos, não faça commit e não publique comentários, a
menos que o usuário peça.

## 1. Escolher o modo

- Entrada vazia → **modo local**: `git diff --staged`, `git diff` e
  `git status --short` (inclua arquivos novos não rastreados). Sem mudanças,
  olhe `git log --oneline -5` e pergunte se é para revisar o último commit. Se
  não houver nada, responda "Nada para revisar." e pare.
- Número, URL ou branch → **modo PR**: obtenha metadados, diff e arquivos com as
  ferramentas de GitHub disponíveis na sessão. Se não houver nenhuma, use
  `git fetch origin <branch>` e `git diff <base>...FETCH_HEAD`. Se nada disso
  funcionar, avise e faça a revisão local.

## 2. Montar o contexto

1. Regras do projeto: `CLAUDE.md`, `.claude/rules/` e guias de contribuição.
2. Intenção da mudança: descrição do PR, issue ligada, mensagem de commit.
3. Arquivos alterados, agrupados por tipo: código, testes, configuração e
   documentação.
4. Leia cada arquivo alterado **por inteiro**, não só os trechos do diff, e siga
   chamadores, imports e testes quando um achado depender deles.

Mudanças só de documentação ou texto pedem uma revisão mais leve, focada em
exatidão, links e coerência.

## 3. Checklist

| Categoria | O que verificar |
|---|---|
| **Correção** | Lógica, off-by-one, nulos, casos de borda, concorrência |
| **Segurança** | Segredos no código ou em logs, injeção (SQL, comando), XSS, path traversal, falta de autenticação ou autorização, CSRF, SSRF, mensagens de erro que vazam dados internos |
| **Tipos e contratos** | Incompatibilidades, casts inseguros, mudanças de API pública sem aviso |
| **Padrões do projeto** | Nomes, estrutura, tratamento de erros, imports |
| **Desempenho** | N+1, consultas sem limite, laços sem fim, vazamento de memória |
| **Completude** | Comportamento novo ou corrigido sem teste, tratamento de erro ausente, migração incompleta, documentação desatualizada |
| **Manutenção** | Código morto, números mágicos, aninhamento profundo, nomes pouco claros, depuração esquecida (prints, logs) |

## 4. Filtrar antes de reportar

Reporte só o que você tem mais de 80% de certeza de ser um problema real.
Antes de cada achado, responda às quatro perguntas. Se alguma resposta for
"não" ou "não sei", rebaixe a severidade ou descarte:

1. Consigo citar o arquivo e a linha exatos?
2. Consigo descrever a falha concreta: entrada, estado e resultado ruim?
3. Li o contexto ao redor (chamadores, guardas, tipos, testes)?
4. A severidade é defensável?

Achados **CRÍTICO** ou **ALTO** precisam do trecho com a linha, do cenário de
falha e do motivo de as proteções existentes não pegarem o problema. Sem os
três, rebaixe para MÉDIO ou descarte.

Ignore, salvo evidência específica deste código:

- "Falta tratamento de erro" quando o chamador ou o framework já trata.
- "Falta validação" em função interna cujos chamadores já validam.
- "Número mágico" para constantes conhecidas (códigos HTTP, 60, 1024, 0, -1).
- "Função longa" para `switch` exaustivo, configuração, tabelas de teste ou
  código gerado.
- "Possível nulo" quando há guarda ou estreitamento de tipo logo antes.
- "Valor fixo" em fixtures de teste, exemplos ou documentação.
- Sugestões de trocar de linguagem ou de stack.
- Preferências de estilo que não violam convenções do projeto.

Agrupe achados parecidos ("5 funções sem tratamento de erro", não 5 achados).
Uma revisão sem achados é válida. Não invente problemas para justificar a
revisão.

## 5. Validar

Detecte o tipo de projeto pelos arquivos de configuração e rode só os comandos
que existem: verificação de tipos, lint, testes e build (por exemplo `npm test`,
`pytest`, `go test ./...`, `cargo test`). Registre aprovado, reprovado ou
pulado para cada um. Se o repositório não tiver comandos de validação, diga
isso.

## 6. Severidade e veredito

| Severidade | Significado |
|---|---|
| **CRÍTICO** | Vulnerabilidade ou risco de perda de dados. Corrigir antes do merge |
| **ALTO** | Bug ou erro de lógica com chance real de causar problema. Deve ser corrigido antes do merge |
| **MÉDIO** | Problema de qualidade ou boa prática ausente. Recomendado corrigir |
| **BAIXO** | Detalhe de estilo ou sugestão menor. Opcional |

| Condição | Veredito |
|---|---|
| Nenhum CRÍTICO ou ALTO e validação passando | **APROVAR** |
| Só MÉDIO/BAIXO e validação passando | **APROVAR com comentários** |
| Algum ALTO ou validação falhando | **PEDIR MUDANÇAS** |
| Algum CRÍTICO | **BLOQUEAR** |

PR em rascunho: apenas comente, sem aprovar ou bloquear.

## 7. Relatório

Para cada achado:

```
[ALTO] <título curto>
Arquivo: caminho/arquivo.ext:42
Problema: <falha concreta: entrada, estado, resultado>
Correção: <sugestão objetiva>
```

Termine com:

```markdown
## Resumo da revisão

| Severidade | Quantidade |
|---|---|
| CRÍTICO | 0 |
| ALTO | 0 |
| MÉDIO | 0 |
| BAIXO | 0 |

| Validação | Resultado |
|---|---|
| Tipos | Aprovado / Reprovado / Pulado |
| Lint | Aprovado / Reprovado / Pulado |
| Testes | Aprovado / Reprovado / Pulado |
| Build | Aprovado / Reprovado / Pulado |

**Veredito**: <APROVAR | APROVAR com comentários | PEDIR MUDANÇAS | BLOQUEAR>
<uma ou duas frases de avaliação geral>
```

Só grave o relatório em arquivo ou publique a revisão no PR (comentário ou
review no GitHub) se o usuário pedir explicitamente.

---
Adaptado de ECC v2.2.3 (`commands/code-review.md` e `agents/code-reviewer.md`), licença MIT.
Veja `.claude/skills/THIRD_PARTY_NOTICES.md`.
