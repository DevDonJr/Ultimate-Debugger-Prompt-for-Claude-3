---
name: design-interface
description: Define uma direção de design específica para o produto (propósito, público, tom, detalhe marcante, restrições) antes de construir ou melhorar uma interface web, e revisa o resultado renderizado com um checklist.
argument-hint: "[tela, componente ou fluxo a desenhar]"
disable-model-invocation: true
---

# Design de interface

**Entrada**: $ARGUMENTS

Use quando o trabalho não é só fazer a interface funcionar, mas fazê-la parecer
intencional, bem acabada e adequada ao domínio do produto. Trabalhe com os
arquivos e componentes do próprio repositório. Não instale pacotes, não conecte
serviços e não envie capturas, código ou URLs privadas para fora sem a
autorização explícita do usuário.

## 1. Definir a direção (antes de codar)

Responda por escrito, em poucas linhas:

1. **Propósito**: qual trabalho a interface faz?
2. **Público**: quem repete esse fluxo e o que precisa enxergar primeiro?
3. **Tom**: utilitário, editorial, lúdico, industrial, refinado, técnico,
   denso, calmo ou outra direção explícita.
4. **Detalhe marcante**: uma ideia de design que torne o resultado intencional.
5. **Restrições**: framework, acessibilidade, desempenho, responsividade e o
   design system existente.

Combine a direção com o domínio. Uma ferramenta de operação ou gestão (como um
painel administrativo) costuma pedir algo denso, discreto e fácil de escanear.
Portfólio, página de lançamento ou jogo podem ser mais expressivos. Não force
composição de landing page em uma ferramenta de uso diário.

Se a entrada estiver vaga demais para responder os itens 1 e 2, pergunte antes
de seguir.

## 2. Construir

- Faça da experiência utilizável a primeira tela, a menos que o usuário peça
  texto de marketing.
- Use primeiro os componentes, tokens, bibliotecas de ícones e padrões de rota
  que o projeto já tem, antes de introduzir um sistema visual novo.
- Use imagens reais ou geradas quando a interface depende de produtos, lugares,
  pessoas, gráficos ou mídia inspecionável.
- Prefira tipografia e espaçamento contextuais a textos de destaque genéricos e
  enormes.
- Mantenha a paleta com mais de uma dimensão: evite uma interface dominada por
  uma única família de cor.
- Use variáveis CSS ou os tokens existentes para manter a direção coerente
  entre estados.
- Defina restrições responsivas de forma explícita: grids, proporções, tamanhos
  mínimos e máximos. Barras de ferramentas e controles de formato fixo não devem
  se deslocar quando rótulos ou estados de hover aparecem.
- Use animação com parcimônia e de propósito: transições que esclarecem o
  estado, não decoração.
- Confira o encaixe do texto no celular e no desktop. Rótulos longos devem
  quebrar ou se ajustar sem transbordar.
- Cubra os estados de carregamento, vazio e erro das telas com dados.

## 3. Evitar

- Padrões genéricos de interface gerada: gradientes roxos, bolhas decorativas,
  cards gigantes, texto de destaque vago, imagens de banco de imagens sem função.
- Cards dentro de cards.
- Um único estilo decorativo em tudo quando o domínio pede contenção.
- Esconder o produto, a ferramenta ou o fluxo principal atrás de seções de
  marketing.
- Uma dependência nova só por um enfeite visual.
- Descrever na própria interface o que os controles já comunicam sozinhos.

## 4. Revisar o resultado

Sempre que for possível renderizar (servidor de desenvolvimento, navegador
disponível no ambiente), olhe a tela em uma largura de celular e uma de desktop.
Se não for possível, diga que a revisão foi feita só pelo código.

- [ ] A primeira área visível comunica de imediato o produto, o fluxo ou o objeto.
- [ ] A hierarquia visual favorece escanear e o uso repetido.
- [ ] A tipografia cabe no contêiner e não sobrepõe o conteúdo vizinho.
- [ ] As cores têm contraste suficiente e não viram uma paleta de nota só.
- [ ] Ações conhecidas usam ícones quando existem.
- [ ] Grids, barras de ferramentas, controles, blocos e contadores têm dimensões
      estáveis em layouts responsivos.
- [ ] As imagens aparecem e mostram o assunto, em vez de servir de enchimento.
- [ ] A animação ajuda na orientação e não mascara lentidão.
- [ ] Navegação por teclado, foco visível e rótulos acessíveis funcionam.
- [ ] O resultado segue as convenções de frontend do repositório, salvo motivo
      claro para divergir.

Termine com um resumo curto: direção escolhida, arquivos alterados, o que foi
verificado renderizado e o que ficou sem verificar.

---
Adaptado de ECC v2.2.3 (`skills/frontend-design-direction/SKILL.md`), licença MIT.
Veja `.claude/skills/THIRD_PARTY_NOTICES.md`.
