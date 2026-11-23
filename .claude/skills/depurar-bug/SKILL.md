---
name: depurar-bug
description: Depura um defeito de forma metódica - reproduz o erro, levanta hipóteses, elimina até a causa raiz, escreve um teste que falha, corrige até passar e pede confirmação antes de commitar.
argument-hint: "[erro, sintoma ou passos para reproduzir]"
disable-model-invocation: true
---

# Depurar bug

**Entrada**: $ARGUMENTS

Use quando algo está **quebrado**: saída errada, exceção, travamento ou
regressão. Se o comportamento está correto mas você quer outro, é uma mudança de
funcionalidade (use `/planejar-implementacao`). Se a capacidade ainda não
existe, também.

Trabalhe inline, nesta conversa, com as ferramentas locais. Não crie subagentes
e não dependa de serviços externos.

## 0. Entender o problema

Reafirme em uma ou duas frases:

- **Erro**: a mensagem, o stack trace ou o sintoma observado.
- **Tarefa**: o que o usuário ou o programa estava fazendo quando aconteceu.
- **Esperado x obtido**.

Se faltar o erro ou o caminho para reproduzi-lo, peça antes de seguir.

Classifique o tamanho em uma linha (o usuário pode corrigir):

| Tamanho | Sinais | Fluxo |
|---|---|---|
| Trivial / pequeno | 1 arquivo, causa clara após ler o código | passos 1, 4, 5, 6, 7 |
| Padrão | 2 a 5 arquivos ou causa não óbvia | todos os passos |
| Grande | transversal, contrato público ou várias dúvidas | todos os passos, com plano aprovado antes de corrigir |

Qualquer defeito que toque autenticação, entrada do usuário, banco, sistema de
arquivos, APIs externas, criptografia ou segredos é **no mínimo padrão**.

## 1. Reproduzir

Reproduza o erro localmente com o menor caso possível: um comando, um teste ou
uma sequência de passos. Registre o comando exato e a saída. Se não conseguir
reproduzir, diga isso e liste o que falta (dados, ambiente, versão) antes de
seguir com hipóteses.

## 2. Levantar hipóteses

Gere até cinco hipóteses concretas para a causa. Considere erros de lógica,
dados de entrada inesperados, estado ou ordem de execução, dependências e
versões, configuração e ambiente, e limites de recurso. Dê atenção especial a
mudanças recentes (`git log -p` na área afetada).

## 3. Rastrear e eliminar

Siga o caminho de execução a partir do ponto de entrada (ação do usuário, rota,
comando ou job) até onde o erro aparece. Registre ramificações, fronteiras
assíncronas, transformações de dados e caminhos de erro.

Para cada hipótese, registre a evidência que a confirma ou descarta (leitura do
código, log, valor inspecionado, experimento). Não altere código de produção
nesta fase. Prints ou logs temporários só entram se forem removidos antes do
final.

Conclua com:

- **Causa raiz**: a hipótese que sobrou e por que ela explica o sintoma.
- **Código problemático**: `arquivo:linha` com o trecho.

Para defeitos grandes, apresente aqui um plano curto e espere aprovação.

## 4. Teste que falha (vermelho)

Escreva um teste de regressão que reproduz o bug e **falha** pelo motivo certo,
usando o framework de testes que o projeto já tem. Rode e mostre a falha.

Se o projeto não tiver testes automatizados, ou se o defeito for em texto ou
configuração, registre o comando ou o passo manual que demonstra o erro.

## 5. Corrigir (verde)

Faça a menor correção que resolve a causa raiz, não só o sintoma. Se a falha vem
de uma função compartilhada, corrija a função, em vez de repetir uma proteção em
cada chamador. Rode o teste novo e os testes existentes da área. Todos devem
passar.

## 6. Revisar

Revise o próprio diff: correção, efeitos colaterais, casos de borda próximos e
código temporário esquecido. Se o defeito tocou um ponto sensível (lista do
passo 0), faça também uma verificação de segurança: entrada validada, consultas
parametrizadas, nenhum segredo em código ou log, e mensagens de erro sem dados
internos. Para uma revisão completa, sugira `/revisar-codigo`.

## 7. Relatório e confirmação

Apresente:

```markdown
## Bug: <título curto>

**Reprodução**: <comando ou passos>
**Hipóteses**: <lista, cada uma com confirmada / descartada e a evidência>
**Causa raiz**: <explicação> (`arquivo:linha`)
**Correção**: <o que mudou e por quê>
**Verificação**: <teste novo + suíte executada, com resultado>
**Riscos restantes**: <ou "nenhum identificado">
**Commit proposto**: `fix: <descrição>`
```

**Não faça commit** até o usuário confirmar.

---
Adaptado de ECC v2.2.3 (`skills/orch-fix-defect/SKILL.md`, `skills/orch-pipeline/SKILL.md`
e `agents/code-explorer.md`), licença MIT, combinado com o método de previsões e
eliminação do `prompt.txt` deste repositório. Veja `.claude/skills/THIRD_PARTY_NOTICES.md`.
