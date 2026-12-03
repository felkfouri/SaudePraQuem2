# Registro de mudanças

## Consolidação dos branches (3 dez. 2026)

Os dois branches que não tinham entrado no `main` foram mesclados sobre a versão atual:

- `claude/serene-cori-nkk3h7`: melhorias do Plenário (16 nov.; entrada abaixo). Na tela final, a frase sobre a nota do Contador sem incorporar nada foi encurtada para a partida padrão continuar dentro de 1.500 palavras (1.496).
- `claude/zealous-feynman-re23u7`: revisão do texto, versão 1.1 (26 nov.; entrada abaixo). Feita sobre a versão de 16 nov.; as 18 edições do site foram reaplicadas sobre o texto atual, com o título atual na citação, sem a referência de Cookson (retirada no ajuste ao parecer) e com a numeração atual das limitações no texto, no `FONTES.md` e nesta lista. `docs/REVISAO.md` ganhou uma nota sobre a numeração antiga.
- Testes: 314 verificações de cálculo, 9 pautas, 32.400 partidas sem falhas; portão na página real verde (63 verificações).

## Leitura e rolagem (30 nov. 2026)

Segunda rodada de design. Conteúdo do guia e regras do jogo sem mudança. O portão ganhou quatro verificações (abertura, glossário ao toque, notas de margem, régua de leitura); 63 de 63 verdes. Capturas em `review/design-2/`.

- **Régua de leitura:** nas telas a partir de 1240 px, uma régua fixa na margem esquerda acompanha a rolagem. As sete partes são marcas numeradas (o nome aparece ao passar o mouse), os quatro interativos são losangos, e um cursor mostra onde o leitor está. Clicar numa marca leva à parte; clicar ou arrastar na régua rola a página. Nas telas menores, a linha de progresso da barra virou uma régua com as partes marcadas.
- **Aberturas que se desenham:** a régua ao lado do "Parte N" se desenha quando entra na tela (nada com movimento reduzido).
- **Sumário no topo:** as sete partes com uma linha sobre cada uma, como marcas de uma régua; glossário, referências, jogo e sobre logo abaixo.
- **Abertura interativa:** o gráfico tempo × qualidade cresceu e o retângulo claro muda com dois controles ou arrastando o canto; a frase embaixo dá a conta e compara com um ano de saúde plena.
- **Limitações lado a lado:** nas telas largas, à esquerda o problema e o exemplo; à direita a resposta de quem defende (em fundo tingido) e o que se faz na prática.
- **Notas de margem:** nas telas a partir de 1180 px, a primeira citação de cada referência numa seção mostra a referência completa na margem. A coluna de leitura passou a ficar à esquerda em todas as seções.
- **Glossário ao toque:** quando um termo do glossário reaparece numa parte posterior (custo de oportunidade, limiar, tarifa, Conitec, NICE e outros, 16 ao todo), a primeira ocorrência em cada parte abre a definição ali mesmo.
- **Números:** a IBM Plex Mono saiu; valores, tabelas e contas usam os algarismos tabulares da Bricolage Grotesque.
- **Fontes no próprio site** (`fonts/`, com as licenças OFL), sem Google Fonts.
- **Compartilhamento:** imagem `og.png` e etiquetas Open Graph; ícone da aba.
- **Impressão:** só o texto, sem interativos nem jogo, cada parte em página nova, links externos por extenso.
- **Testes:** `tests/calc.js` exigia o trecho que carregava o Google Fonts sem travar a página (`media="print" onload=`); com as fontes locais, passa a exigir `font-display:swap` e nenhuma folha de estilo externa. Mesma intenção, outro meio.

## Refinamento de design (30 nov. 2026)

Passada de acabamento visual guiada pelas regras de três skills de design (Impeccable, Taste Skill e Hallmark). Conteúdo, estrutura, cálculos e jogo não mudaram; o portão continua verde (59 verificações). Capturas novas em `review/design/`; algumas do estado anterior em `review/design/antes/`.

- **Abertura de seção com régua:** o "Parte N" e o rótulo do topo vêm seguidos de uma régua graduada (traço a cada 8 px, maior a cada 40 px), em vez de rótulos em caixa alta espaçada.
- **Rótulos em caixa normal:** saem as letras maiúsculas espaçadas dos rótulos ("O problema", indicadores, etiquetas "dado real", decisões do jogo). O jornal do fim do mandato mantém o estilo de jornal.
- **Sem barra lateral em caixa arredondada:** notas, vantagens, limitações, depoimentos e eventos do jogo ganham borda inteira ou fundo tingido. Vantagens e limitações têm o número grande à esquerda.
- **Sem caixa dentro de caixa:** os indicadores dos interativos e do placar viram números com fio acima; as pautas da reunião são itens separados por fio, como numa ata; os quatro passos do peso e as alternativas deixam de ser cartões.
- **Estados e superfícies:** hover e pressão em botões, chips e opções de voto; seleção de texto, cursor, barra de rolagem e sublinhado dos links no tom do site; raios de canto em dois valores (`--r-s`, `--r`).
- **Movimento:** as duas áreas do gráfico de abertura sobem uma vez, sobre contornos já visíveis (nada com movimento reduzido). O medidor da Praça anima `transform`, não `width`.
- **Pequenas mudanças de texto da interface:** "Guia interativo · Avaliação econômica em saúde" → "Guia interativo de avaliação econômica em saúde"; "Experimente · N de 4" → "Interativo N de 4"; "A régua da saúde · Jogo" → "Jogo do guia A régua da saúde"; "1 = saúde plena · 0 = morte" → "1 = saúde plena; 0 = morte"; no jogo, "· marcado:" → "; marcado:", "· reunião N" → "(reunião N)", "partida nº X · normal" → "partida nº X, normal". As setas de texto (←, ↑) viraram ícones desenhados em SVG.
- Regras de CSS sem uso (`.card` e derivadas) removidas.

## Versão 1.1: revisão do texto (26 nov. 2026)

Correções propostas em `docs/REVISAO.md`, a partir do plano (`PLANO.md`) e dos pareceres do Juiz B. A versão aprovada pela bancada passa a ser a 1.0; a 1.1 não foi rejulgada. Portão rodado de novo em `review/revisao/`, sobre a versão de 16 nov., (59 verificações, nenhuma falha; 168 verificações de cálculo; 32.400 partidas).

- **Parte 4:** as duas lógicas do limiar (oferta e demanda), com o relatório da Conitec de 2022; o relatório previa atualização anual pelo PIB per capita e a diretriz de 2026 trocou a regra; custo não é só preço; parágrafo sobre incerteza, com o exemplo do nirsevimabe (Relatório 974).
- **Partes 2 e 3:** origem do QALY com Torrance e colaboradores (1972); "ideia central" no lugar de "principal qualidade"; o experimento de escolha precisa de âncora na morte e na saúde plena; cada pessoa avalia só alguns estados.
- **Limitações:** AME sem a contradição com a exclusão das ultrarraras e com o desfecho real (incorporação com acordo de compartilhamento de risco); limitação 2 sem o rótulo "autores favoráveis" e com "O debate continua aberto"; ligação entre as limitações 2 e 4; frase da vacina na limitação 6.
- **Vantagens:** frases absolutas atenuadas ("fica muito difícil comparar"; "em princípio").
- **Interativo 4:** a nota explica também o caso em que o tratamento poupa dinheiro.
- **Referências novas no site:** Torrance e colaboradores (1972); Conitec, Relatório 974. Fatos F125 a F128.
- **Citação:** versão e data de acesso. **Memorial §7:** −0,177 contra −0,176; R$ 40 mil também com o limite de R$ 120 mil.
- Escrita sobre a versão de 16 nov.; reaplicada em 3 dez. sobre a versão atual (numeração das limitações já ajustada nesta lista).

## Ajuste ao parecer do docente (19 nov. 2026)

O parecer pediu foco no conceito, no cálculo e no uso do QALY em avaliação econômica, sem abordagens mais amplas como a aversão à desigualdade.

- A Parte 7, "Alternativas e complementos" (anos de vida, evLY, DALY, WELLBY, decisão multicritério, pesos de equidade e análise distributiva, deliberação, perguntas "Para pensar"), chegou a ser retirada e foi restaurada a pedido dos autores, com os verbetes DALY e WELLBY e as referências citadas nela, mas sem o bloco "Pesos de justiça (equidade) e análise distributiva", sem a pergunta sobre dar mais valor a quem está em pior situação e sem o verbete Equidade (temas que o parecer pediu para não abordar). Os textos da Ouvidora no jogo passam a falar só em casos graves.
- Saiu a limitação 1 ("a conta não vê quem ganha", com a análise de custo-efetividade distributiva). As demais foram renumeradas de 1 a 7.
- Jogo: saiu a pauta "Mesma conta, pessoas diferentes"; a Ouvidora passa a ser descrita como prioridade aos casos graves (critério que a Conitec admite com o limite de 3 vezes), sem "acesso".
- Novo quadro "A conta completa, passo a passo" no fim da Parte 4: um caso com EQ-5D → peso pela tarifa brasileira → QALYs → QALYs ganhos → desconto → custo por QALY → comparação com a referência; chamada na Parte 2; 10 verificações novas em `tests/calc.js`.
- Proposta revisada do trabalho em `proposta/`.
- Testes: 178 verificações de cálculo, 9 pautas, 32.400 partidas sem falhas; portão na página real verde.

## Melhorias do Plenário (16 nov. 2026)

- Novo título **"Plenário sem rumo"** quando as três notas ficam abaixo de 5; "equilibrista" deixa de aparecer em partidas fracas.
- A tela final mostra a **nota que o Contador daria sem incorporar nada** (custo de oportunidade).
- Nova seção **"O que cada jurado teria escolhido"**: a melhor combinação para cada jurado e as notas que ela daria aos outros dois.
- O jornal não publica mais carta da campanha paga depois da reportagem que a revela.
- A **Praça** passa a ser desenhada como um grupo de três pessoas, que mudam de expressão juntas.
- `docs/JOGO.md` explica por que a regra do "irmão" vale num sentido só.

## Rodada 5 e fechamento (13 nov. 2026)

**Os quatro juízes aprovaram** a versão do commit `48c056b`, sem item bloqueante ou importante, com o portão automático verde. Triagem em `review/rodada-5/TRIAGEM.md`.

Depois da aprovação, entraram só polimentos de redação e documentação em que os juízes coincidiram (concordância de "dominado", rótulo do seletor, empates exatos, ponto neutro no gráfico, frase do bônus de coerência, incoerências de `FONTES.md`). Não foram rejulgados; o portão final está em `review/final/` (168 verificações de cálculo, 32.400 partidas, teste na página).

Resumo das rodadas:

| Rodada | A (leiga) | B (banca) | C (crítico) | D (fatos) |
|---|---|---|---|---|
| 1 | reprova | reprova | reprova | reprova |
| 2 | reprova | aprova | reprova | aprova |
| 3 | reprova | reprova | aprova | aprova |
| 4 | aprova | reprova | aprova | reprova |
| 5 | aprova | aprova | aprova | aprova |

Em aberto: autoria completa (depende do autor); polimentos não aplicados listados na triagem da rodada 5.

## Rodada 4 (13 nov. 2026)

Vereditos: A e C aprovaram; B e D reprovaram pelo mesmo item importante. Triagem em `review/rodada-4/TRIAGEM.md`.

- **Custo por QALY:** "referência" é sempre R$ 40 mil e R$ 120 mil é "limite de 3 vezes", no selo, no veredito e na legenda; a escolha de prioridade é marcada nos dois sentidos (aceitar acima da referência, recusar uma economia acima dela). Testes novos (166 verificações; três itens no portão).
- Limitação 8: condição do Supremo completa. Limitação 3: bloco da defesa em dois parágrafos. Cartão e glossário de equidade. "Dominado" com definição simétrica.
- Jogo: frase do bônus de coerência; aviso quando nenhum pedido cabe.

## Rodada 3 (13 nov. 2026)

Vereditos: C e D aprovaram; A e B reprovaram por um item importante cada. Triagem em `review/rodada-3/TRIAGEM.md`.

- **Custo por QALY:** a saúde deslocada usa sempre a referência de R$ 40 mil, também com o limiar de R$ 120 mil; entre os dois valores, a tela diz que aceitar é escolha de prioridade. Testes novos (149 verificações).
- "Equidade" explicada no cartão e no glossário; aviso quando nenhum pedido da reunião cabe no orçamento.
- Limitação 3: argumento de imparcialidade descrito e réplica de Harris (1995) citada. Limitação 8: frase sobre o Supremo colada à página da Conitec, com referência.
- "Dominante" definido de forma completa; fala do Contador com "hipótese do jogo"; `MODELO.md` §4 reescrito; fatos F122 a F124.

## Rodada 2 (13 nov. 2026)

Vereditos: B e D aprovaram; A e C reprovaram por um item importante cada. Triagem em `review/rodada-2/TRIAGEM.md`.

- Defesa da limitação 3 sem argumento de autoridade; "consulta pública" e "deslocar" explicados; glossário ampliado.
- Jogo: a reunião sem a régua não conta para a regra de coerência; limites das notas calculados reunião a reunião; rótulos e textos da ata corrigidos.
- Interativos: veredito "dominante" correto quando a saúde é igual; campo de QALYs lê o ponto como decimal; exemplos escritos à brasileira; margem do gráfico no celular.
- Documentação: aplicabilidade no memorial; fontes de F116, F119 e F121 corrigidas; teste que confere os orçamentos do jogo contra `JOGO.md`.

## Rodada 1, correções após a bancada (13 nov. 2026)

Vereditos da rodada 1: A, B, C e D reprovaram (1 bloqueante, 28 importantes no total). Triagem em `review/rodada-1/TRIAGEM.md`.

- **Jogo:** partida padrão de 3 reuniões (cerca de 10 minutos; o portão conta as palavras); teto de gasto por reunião; pedido que não cabe aparece marcado; painel final coerente com o jornal; termos explicados; "hipótese do jogo" no texto visível; penalidade da fila retirada da Praça; depoimentos reescritos para dar argumento aos dois lados.
- **Cálculo:** mesma saúde e mais barato é dominante; com desconto, os anos vividos não são mais descontados na frase; vacina do jogo com 1.620 QALYs.
- **Guia:** ressalva em cada vantagem; limitações 2, 3, 6 e 8 reescritas com a crítica na versão forte; fecho e perguntas finais neutros; orçamento como decisão política; qualificadores das situações do limiar de 3 vezes; perspectiva do SUS, incerteza e impacto orçamentário; termos explicados; "sugere" em vez de "pede".
- **Celular:** gráficos com letra legível; instrução junto do gráfico; campos que aceitam "26.000".
- **Fontes e testes:** fatos F115 a F121; referências de Raymakers (2025) e Frijters (2020); os números escritos no texto são conferidos contra o código; capturas conferem a posição da seção; fontes externas não bloqueiam a página.
- **Em aberto:** autoria completa (depende do autor).

## Rodada 1 (13 nov. 2026)

Construção do site conforme `docs/PLANO.md`.

- `index.html`: guia em onze seções, quatro interativos (Desenhe uma vida, Um estado de saúde um número, Qual é o seu peso?, Quanto custa um QALY?) e o jogo Plenário (10 pautas, 21 casos, três jurados, jornal).
- Reaproveitado do site original: estilo, rotas, barra de navegação, gerador com semente, jornal, rostos dos jurados, tutorial.
- `docs/FONTES.md`: 114 fatos e 119 referências com status de verificação; `docs/pesquisa/`: notas brutas.
- `docs/MODELO.md`, `docs/JOGO.md`.
- Testes: `tests/calc.js` (98 verificações), `tests/dados.js`, `tests/equilibrio.js` (21.600 partidas), `tests/pagina.js` (portão na página real, com axe-core e capturas).
- Desvio do plano: a Ouvidora conta pedidos atendidos, não QALYs ponderados (DECISOES D14).
