# Registro de mudanças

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

## Ajuste ao parecer do docente (19 nov. 2026)

O parecer pediu foco no conceito, no cálculo e no uso do QALY em avaliação econômica, sem abordagens mais amplas como a aversão à desigualdade.

- A Parte 7, "Alternativas e complementos" (anos de vida, evLY, DALY, WELLBY, decisão multicritério, pesos de equidade e análise distributiva, deliberação, perguntas "Para pensar"), chegou a ser retirada e foi restaurada a pedido dos autores, com os verbetes DALY e WELLBY e as referências citadas nela, mas sem o bloco "Pesos de justiça (equidade) e análise distributiva", sem a pergunta sobre dar mais valor a quem está em pior situação e sem o verbete Equidade (temas que o parecer pediu para não abordar). Os textos da Ouvidora no jogo passam a falar só em casos graves.
- Saiu a limitação 1 ("a conta não vê quem ganha", com a análise de custo-efetividade distributiva). As demais foram renumeradas de 1 a 7.
- Jogo: saiu a pauta "Mesma conta, pessoas diferentes"; a Ouvidora passa a ser descrita como prioridade aos casos graves (critério que a Conitec admite com o limite de 3 vezes), sem "acesso".
- Novo quadro "A conta completa, passo a passo" no fim da Parte 4: um caso com EQ-5D → peso pela tarifa brasileira → QALYs → QALYs ganhos → desconto → custo por QALY → comparação com a referência; chamada na Parte 2; 10 verificações novas em `tests/calc.js`.
- Proposta revisada do trabalho em `proposta/`.
- Testes: 178 verificações de cálculo, 9 pautas, 32.400 partidas sem falhas; portão na página real verde.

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
