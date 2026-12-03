# A régua da saúde

**O que é o QALY, como se calcula, como ajuda o SUS a decidir o que paga, e quais são suas vantagens e limitações.**

Guia interativo para o público geral, com quatro interativos e o jogo **Plenário**. Produto técnico da disciplina MPR5762 – Avaliação Econômica de Tecnologias em Saúde, programa de pós-graduação da Faculdade de Medicina da USP, 2026.

**Para ler e jogar:** https://felkfouri.github.io/SaudePraQuem2/

## Para quem é

Pessoas sem formação em economia da saúde: usuários do SUS, conselheiros de saúde, estudantes, jornalistas. Foi escrito para ser lido no celular por alguém com ensino médio completo. Cada termo técnico é explicado na primeira vez que aparece.

## O que tem

- **Guia em sete partes:** o problema (orçamento finito e custo de oportunidade); o que é o QALY; de onde vem o peso (EQ-5D, valoração, tarifa brasileira); como vira decisão (custo por QALY, dominância, limiar da Conitec, desconto); cinco vantagens; sete limitações, cada uma com o problema, um exemplo, a resposta de quem defende o QALY e o que se faz na prática; alternativas e complementos. Mais glossário, referências e uma nota sobre o que é dado real e o que é ilustrativo.
- **Desenhe uma vida:** a qualidade de vida ano a ano, com e sem o tratamento; o QALY é a soma; opção de desconto.
- **Um estado de saúde, um número:** cinco respostas viram o peso da tarifa brasileira do EQ-5D-3L (Santos et al., 2016).
- **Qual é o seu peso?:** uma escada de troca de tempo (time trade-off) que compara o peso do leitor com o da tarifa.
- **Quanto custa um QALY?:** custo e QALYs do tratamento novo contra o atual; custo por QALY, dominância, plano de custo-efetividade, saúde deslocada.
- **Plenário:** o jogador integra um comitê de incorporação por três reuniões (ou quatro, ou seis). A primeira é jogada sem a régua (só custo e depoimentos); nas seguintes, cada pedido traz custo, QALYs e um depoimento que expõe o que a conta não vê, ou em que ela acerta contra a pressão. Três jurados (Contador, Ouvidora, Praça) sem nota única, jornal no fim, três dificuldades, tutorial e partidas reproduzíveis por código. Cerca de 10 minutos na partida padrão.
- **Para ler melhor:** sumário das sete partes no topo; uma régua de leitura que acompanha a rolagem nas telas largas (clicar numa parte ou arrastar leva até lá); a referência completa na margem, ao lado da citação; termos do glossário que abrem a definição ao toque quando reaparecem; versão de impressão só com o texto.

## Como usar

É um site estático, sem build e sem dependências: `index.html` e as fontes em `fonts/` (Bricolage Grotesque e Source Serif 4, licença OFL), além da imagem de compartilhamento `og.png`. Funciona sem rede.

- **Direto no navegador:** abra `index.html` com duplo clique.
- **Servidor local** (opcional):

  ```bash
  python3 -m http.server 8000
  ```

- **GitHub Pages:** Settings → Pages → branch `main`, pasta `/`.

`index.html#jogo` abre direto o jogo. O tema escuro segue o sistema; para forçar, `<html data-theme="dark">`.

## Como o código está organizado

```
index.html          guia + interativos + jogo (HTML, CSS e JS num arquivo)
fonts/              as duas famílias de letra do site (woff2) e as licenças OFL
og.png              imagem de compartilhamento (WhatsApp, redes); docs/og-fonte.html gera de novo
docs/PLANO.md       o plano aprovado: mapa do site, fórmulas, conceitos de jogo
docs/MODELO.md      as fórmulas de cada interativo, com exemplos calculados à mão
docs/JOGO.md        regras, dados e jurados do Plenário; como acrescentar pautas
docs/FONTES.md      cada afirmação factual do site, a fonte e o grau de verificação
docs/pesquisa/      notas brutas da checagem de fatos
docs/MEMORIAL.md    memorial descritivo do produto técnico
docs/INVENTARIO.md  registro do reconhecimento inicial (fase 0)
docs/BANCADA.md     critérios dos quatro avaliadores simulados
docs/COMPREENSAO.md cinco perguntas de compreensão para leigos, com gabarito
docs/DECISOES.md    decisões tomadas e por quê
docs/IDEIAS.md      ideias que ficaram fora desta entrega
docs/REVISAO.md     revisão do texto com propostas de melhoria (26 nov. 2026)
tests/              testes dos cálculos, dos dados e do equilíbrio do jogo, e o portão na página real
review/rodada-N/    capturas de tela, relatório do portão, pareceres e triagem de cada rodada
review/design*/     capturas e portão das rodadas de design
CHANGELOG.md
```

Dentro do `<script>` de `index.html`:

| Parte | O que contém |
|---|---|
| `Calc` (entre `CALC:INICIO` e `CALC:FIM`) | funções puras: tarifa do EQ-5D, área sob a curva e desconto, escada de time trade-off, custo por QALY e dominância, e o motor do jogo (dados, sorteio com semente, jurados) |
| Interativos | estado, `render` e gráficos SVG de cada um |
| Rotas e barra | `#jogo` mostra o jogo, o resto mostra o guia; cada vista guarda a rolagem e o foco |
| Telas do jogo | reunião, ata, jornal e resultado |

## Como verificar e replicar

Precisa de Node 20 ou mais novo.

```bash
npm install
```

```bash
npx playwright install chromium
```

Cálculos, dados e equilíbrio do jogo, sem navegador (segundos):

```bash
npm test
```

Portão na página real: console sem erros, interativos com os valores esperados, links internos, teclado, três partidas completas, acessibilidade (axe-core) e capturas de tela em 375 px e 1280 px:

```bash
node tests/pagina.js review/rodada-1
```

Se já houver um Chromium instalado: `CHROMIUM_PATH=/caminho/do/chromium node tests/pagina.js`.

Os testes leem o bloco `Calc` do próprio `index.html`, então testam o código que roda na página. Os valores esperados estão calculados à mão em [`docs/MODELO.md`](docs/MODELO.md).

## Dado real e dado ilustrativo

- **Reais, com fonte em [`docs/FONTES.md`](docs/FONTES.md):** a tarifa brasileira do EQ-5D-3L; os valores de referência da Conitec (R$ 40 mil por QALY, R$ 35 mil por ano de vida ganho, até 3 vezes em quatro situações); a taxa de desconto de 5% da Diretriz de Avaliação Econômica (3ª ed., 2026); os dados do NICE; as leis e os estudos citados.
- **Ilustrativos:** os exemplos numéricos do texto, os cenários prontos dos interativos e tudo no jogo (tecnologias fictícias, custos, QALYs, depoimentos, pontos dos jurados).

## Como foi feito

Escrito com apoio de inteligência artificial (Claude, da Anthropic), sob direção e revisão dos autores. A revisão usou uma bancada de quatro avaliadores simulados por IA (leiga, banca da disciplina, crítico do QALY, checador de fatos), com pareceres e triagem em `review/`. Isso não substitui a leitura por pessoas reais do público-alvo.

## Como citar

> Kfouri F, Amaral LP, Mota MVP, Santos TR. *A régua da saúde: o que é o QALY e como ele ajuda o SUS a decidir* [guia interativo]. Versão 1.1. São Paulo: Faculdade de Medicina da Universidade de São Paulo; 2026. Disponível em: https://felkfouri.github.io/SaudePraQuem2/. Acesso em: [data].

## Autoria

Felipe Kfouri, Leonardo Pinho do Amaral, Marcos Vinícius Pereira Mota e Tainara Rodrigues Santos. Disciplina MPR5762 – Avaliação Econômica de Tecnologias em Saúde, Faculdade de Medicina da USP, 2026. Docentes: Alessandro Gonçalves Campolina, Hillegonda Maria Dutilh Novaes e Patrícia Coelho de Soárez.

## Licença

Texto e código: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Este site não é o questionário EQ-5D oficial (que pertence à EuroQol Research Foundation), não avalia a saúde de ninguém e não representa a posição da Conitec, do Ministério da Saúde ou da USP.
