# Regras do projeto

Este repositório guarda um prompt de depuração (`prompt.txt`), um exemplo
preenchido (`filled_prompt_example_and_response.py`, que é texto de prompt, não
Python executável) e a documentação (`README.md`). Não há código de aplicação,
build nem suíte de testes.

## Segredos e dados privados

- Nunca inclua chaves de API, tokens, senhas, strings de conexão ou arquivos
  `.env` e de credenciais em commits.
- Exemplos de prompt e de resposta não devem conter dados pessoais reais,
  URLs internas ou trechos de código privado. Use valores fictícios.
- Se um segredo aparecer no histórico, avise o usuário e recomende a rotação. Não
  tente reescrever o histórico sem autorização.

## Mudanças sensíveis pedem revisão explícita

Antes de commitar, mostre o diff ao usuário e destaque o risco quando a mudança:

- altera `.claude/` (settings, skills, regras), principalmente se ativa plugins
  ou marketplaces ou adiciona hooks, servidores MCP, agentes ou scripts
  executáveis;
- adiciona downloads automáticos, chamadas a serviços externos ou qualquer coisa
  que grave ou envie transcrições;
- muda permissões padrão do Claude Code.

As skills deste projeto ficam em `.claude/skills/<nome>/SKILL.md`, com
`disable-model-invocation: true`, e devem funcionar só com instruções Markdown.

## Mudanças de texto

- Não exigem testes automatizados nem meta de cobertura.
- Verifique a coerência: variáveis e seções citadas no `README.md` devem existir
  no `prompt.txt`, e os links devem apontar para destinos válidos.
- Preserve o conteúdo existente; faça mudanças pequenas e focadas.

## Se o repositório ganhar código

Teste o comportamento novo ou corrigido com o framework que for adotado, de
forma proporcional ao risco. Revise com cuidado redobrado o que tocar
autenticação, entrada do usuário, banco, APIs externas ou segredos.

## Commits

Use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`,
`test:`).
