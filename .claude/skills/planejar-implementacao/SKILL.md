---
name: planejar-implementacao
description: Reafirma os requisitos, ancora o plano nos padrões do código, divide a implementação em fases verificáveis, avalia riscos e ESPERA confirmação antes de escrever qualquer código.
argument-hint: "[descrição da funcionalidade | caminho/para/requisitos.md]"
disable-model-invocation: true
---

# Planejar implementação

**Entrada**: $ARGUMENTS

Produza um plano de implementação antes de tocar no código. Trabalhe inline,
nesta conversa. Não crie subagentes, não instale nada e não dependa de serviços
externos.

## Modo de entrada

| Entrada | O que fazer |
|---|---|
| Caminho para um arquivo `.md` | Ler o arquivo como requisitos ou contexto e gerar o plano inline |
| Texto livre | Gerar o plano inline a partir do texto |
| Vazia | Perguntar o que deve ser planejado e parar |

Só grave o plano em arquivo (sugestão: `docs/planos/<nome>.md`) se o usuário
pedir.

## Processo

1. **Reafirmar os requisitos.** Diga em termos claros o que será construído,
   os critérios de sucesso, as premissas e as restrições. Se algo essencial
   estiver ambíguo, pergunte antes de seguir.
2. **Ancorar nos padrões do projeto.** Procure no repositório as convenções que
   a implementação deve seguir e cite o melhor exemplo de cada uma com
   `arquivo:linha`:

   | Categoria | O que registrar |
   |---|---|
   | Nomes | Nomes de arquivos, funções, tipos e comandos na área afetada |
   | Erros | Como falhas são levantadas, retornadas, registradas ou tratadas |
   | Logs | Níveis, formato e o que é registrado |
   | Acesso a dados | Padrões de repositório, serviço, consulta ou sistema de arquivos |
   | Testes | Local dos testes, framework, fixtures e estilo de asserção |

   Se não houver código parecido, diga isso. Não invente um padrão.
3. **Dividir em fases.** Cada fase deve poder ser entregue e verificada sozinha.
   Prefira fatias verticais finas:
   - Fase 1: o mínimo que já entrega valor
   - Fase 2: o caminho principal completo
   - Fase 3: casos de borda, tratamento de erro e acabamento
   - Fase 4 (se fizer sentido): desempenho, monitoramento
4. **Detalhar os passos.** Para cada passo, informe o arquivo, a ação, o motivo,
   as dependências e o risco. Prefira estender o código existente a reescrever.
5. **Avaliar riscos** e bloqueios, com mitigação para cada um.
6. **Estimar a complexidade** (Baixa / Média / Alta).
7. **Apresentar o plano e ESPERAR** confirmação explícita.

## Formato do plano

```markdown
# Plano: <nome da funcionalidade>

## Resumo
<2 ou 3 frases>

## Requisitos
- <requisito>

## Padrões a seguir
| Categoria | Fonte | Padrão |
|---|---|---|
| Nomes | `caminho:linha` | <descrição curta> |

## Arquivos a alterar
| Arquivo | Ação | Motivo |
|---|---|---|
| `caminho` | CRIAR / ALTERAR / REMOVER | <motivo> |

## Passos
### Fase 1: <nome>
1. **<passo>** (arquivo: `caminho`)
   - Ação: <o que fazer>
   - Motivo: <por quê>
   - Depende de: nenhum / passo N
   - Risco: Baixo / Médio / Alto
   - Validação: <comando ou verificação que prova que está certo>

## Estratégia de testes
<Testes proporcionais ao risco, usando o framework que o projeto já tem.
Diga quais comportamentos serão cobertos. Se o projeto não tiver testes
automatizados, diga como a mudança será verificada.>

## Riscos
| Risco | Probabilidade | Mitigação |
|---|---|---|

## Complexidade estimada: <Baixa | Média | Alta>

## Critérios de aceite
- [ ] <critério verificável>

**AGUARDANDO CONFIRMAÇÃO**: seguir com este plano? (sim / não / ajustar)
```

## Sinais de alerta no próprio plano

- Passos sem caminho de arquivo
- Fases que só funcionam quando todas estiverem prontas
- Nenhuma forma de verificar o resultado
- Erros e estados vazios ignorados
- Valores fixos no código onde deveria haver configuração
- Segredos, autenticação, entrada do usuário, banco ou APIs externas sem um
  passo de revisão de segurança

## Regra principal

**Não escreva código** até o usuário responder "sim", "pode seguir" ou algo
equivalente. Se ele pedir mudanças ("ajustar: ...", "outra abordagem: ...",
"pule a fase 2"), revise o plano e espere de novo.

Depois da aprovação, ao terminar a implementação, sugira `/revisar-codigo`.

---
Adaptado de ECC v2.2.3 (`commands/plan.md` e `agents/planner.md`), licença MIT.
Veja `.claude/skills/THIRD_PARTY_NOTICES.md`.
