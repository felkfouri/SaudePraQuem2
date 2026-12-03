# Revisão do texto (26 nov. 2026)

Revisão do texto do site (`index.html`, guia e "Sobre") com propostas de melhoria. Nada foi alterado no site: cada item traz o trecho atual, o problema e uma redação sugerida, para os autores decidirem.

> **Nota de 3 dez. 2026.** Esta revisão foi feita sobre a versão de 16 nov., antes do ajuste ao parecer do docente (19 nov.), que retirou a antiga limitação 1 e renumerou as demais. Aqui vale a numeração antiga: as limitações 3, 5, 6, 7 e 8 citadas abaixo são, no site atual, as limitações 2, 4, 5, 6 e 7. As correções foram reaplicadas sobre a versão atual do site (ver `CHANGELOG.md`, versão 1.1).

**Material usado.** Não foram encontrados no repositório os documentos da proposta entregue à disciplina nem as críticas dos docentes. Por isso, esta revisão usa:

- como **proposta inicial**, o `docs/PLANO.md` (plano aprovado antes da construção);
- como **críticas do professor**, os pareceres do **Juiz B** (`review/rodada-1` a `rodada-5`), que faz o papel da banca da disciplina. É uma banca **simulada por IA**, não a avaliação dos docentes.

Se houver críticas reais dos docentes, esta revisão precisa ser refeita com elas.

## Situação depois da aplicação (26 nov. 2026, versão 1.1)

As correções foram aplicadas no site em 26 nov. 2026 (ver `CHANGELOG.md`). Antes de entrar, cada fato novo foi conferido na fonte e registrado em `FONTES.md` (F125 a F128). Onde a fonte não abriu, o item ficou de fora.

| Item | Situação |
|---|---|
| 2.1 Valor de referência sem correção | **Aplicado em parte.** Entrou o que o relatório de 2022 e a diretriz de 2026 dizem (F44, verificada): atualização anual prevista em 2022, regra trocada em 2026. O PIB per capita de 2025 (cerca de R$ 59,7 mil) **não entrou**: o site do IBGE bloqueia leitura automatizada e o número continua parcial (F59). |
| 2.2 Duas lógicas do limiar | **Aplicado**, com o relatório da Conitec de 2022 (F126, verificada), que descreve oferta e demanda. Soárez e Novaes (2017) não foi citado: o texto não abriu. |
| 2.3 Incerteza | **Aplicado, com correção desta revisão:** o 0,6% do nirsevimabe é das simulações abaixo de **R$ 120 mil** por QALY, não da referência de R$ 40 mil (F107, F127). |
| 2.4 Custo não é só preço | Aplicado. |
| 2.5 AME | **Aplicado.** A frase sobre a exclusão diz "para discussão à parte", como o relatório, sem atribuir motivo. O desfecho foi conferido no Relatório 793: recomendação por maioria, Portaria SCTIE/MS nº 172/2022, acordo de compartilhamento de risco (F128, verificada). |
| 2.6 ANS | **Não aplicado:** planalto.gov.br e ans.gov.br não abriram; F57 e F58 continuam parciais. |
| 2.7 Âncora do experimento de escolha | Aplicado (F13, F29). |
| 2.8 "Utilidade" em rigor | **Não aplicado** (era opcional e não há fato em `FONTES.md`). |
| 2.9 Limitações 3 e 5 | Aplicado. |
| 3.1 Origem do QALY | **Aplicado** com Torrance e colaboradores (1972), verificado no PubMed (F125). Klarman e Zeckhauser ficaram de fora (referências parciais). |
| 3.2, 3.3, 3.5, 3.7 | Aplicados. |
| 3.4 Limitação 3 | Rótulo retirado e fecho acrescentado. **A citação do National Council on Disability não entrou:** ncd.gov não abriu (R26 parcial). |
| 3.6 STF | **Não aplicado:** o portal do STF não abriu. Continua a citação verificada pela página da Conitec (F123). |
| 3.8 Pequenos | O primeiro foi aplicado; o segundo ("1 é a saúde plena"), não, porque o questionário ainda não foi apresentado nesse ponto do texto. |
| 4.2 Citação | Versão (1.1) e "Acesso em" entraram no site e no README. Programa de pós-graduação e contato (ORCID) dependem dos autores. |
| 4.3 Memorial §7 | Aplicado. |
| 1 (Oregon), 4.1, 4.4, 4.5 | Não aplicáveis ao texto do site, ou dependem dos autores. |

Os itens abaixo estão em ordem de prioridade dentro de cada seção. Onde uma sugestão depende de fonte, o grau de conferência em `FONTES.md` vem indicado.

---

## 1. O que a proposta prometeu e o texto não entregou

| Item do plano | Situação no site | Proposta |
|---|---|---|
| Explicar que o valor de R$ 40 mil não foi corrigido e o que isso significa (`PLANO.md` §5, linha "≈ 1 PIB per capita") | O site diz só "Os valores são de 2022. A diretriz de 2026 repete os mesmos R$ 40 mil e R$ 35 mil." O leitor não fica sabendo que o valor real caiu. O Juiz B pediu a mesma coisa da rodada 2 à 5. | Ver 2.1. |
| ANS: "uma frase, sem número" (`PLANO.md` §5, item 12) | Não há menção à saúde suplementar. | Ver 2.6. |
| Quando e por quem o termo foi criado (item 2) | "A ideia tomou forma nos anos 1970… (Weinstein e Stason, 1977)". O F3 de `FONTES.md` diz que a ideia é anterior (Klarman 1968; Fanshel e Bush 1970; Torrance 1972) e que o termo aparece impresso em Zeckhauser e Shepard (1976). | Ver 3.1. |
| Oregon, Noruega e Holanda na limitação 6 (item 19); neutralidade ao risco na limitação 7 (item 20) | Ausentes. | Opcional. O caso do Oregon (F90, Hadorn 1991, verificada) ilustra bem a regra do resgate, e é a origem do termo no debate de priorização. |
| Partida de 6 reuniões | Virou 3 (ou 4, ou 6) para caber em 10 minutos. | Mudança justificada em `DECISOES.md`. Nada a fazer. |
| Marca "da série Saúde para quem?" e ponte para o site original | Retiradas no último commit. | Decisão dos autores; nada a fazer. |

---

## 2. Conteúdo: o que mais pesaria numa banca real de ATS

### 2.1 Mostrar que o valor de referência perdeu valor real (Parte 4, "Alguns detalhes que costumam se perder")

**Hoje:** "Os valores são de 2022. A diretriz do Ministério da Saúde de 2026 repete os mesmos R$ 40 mil e R$ 35 mil."

**Problema:** o relatório de 2022 justificou os R$ 40 mil por estarem perto de 1 PIB per capita. Sem correção, esse vínculo se perdeu, e isso muda a leitura do limiar: hoje ele é mais exigente do que era.

**Proposta:**
> Os valores são de 2022 e não foram corrigidos: a diretriz do Ministério da Saúde de 2026 repete os mesmos R$ 40 mil e R$ 35 mil. Em 2021, R$ 40 mil eram quase 1 PIB per capita; com o PIB per capita de 2025 (cerca de R$ 59,7 mil), equivalem a cerca de dois terços. Na prática, a régua ficou mais exigente sem que ninguém mudasse a regra.

**Fonte:** F59 (status **parcial**: o site do IBGE não abriu). Conferir o PIB per capita de 2025 no IBGE antes de publicar. Se o relatório de 2022 prever atualização periódica, dizer isso também (pedido do Juiz B, polimento 8 da rodada 5).

### 2.2 As duas lógicas do limiar (Parte 4, "O limiar: uma referência, não uma sentença")

**Hoje:** "A lógica: se um tratamento custa mais por QALY do que o sistema costuma gastar para produzir um QALY com o que já faz, pagar por ele tira do sistema mais saúde do que acrescenta."

**Problema:** o texto apresenta uma só justificativa para o limiar, a do custo de oportunidade (lado da oferta). Na literatura há duas: quanto o sistema gasta para produzir um QALY (oferta) e quanto a sociedade estaria disposta a pagar por um QALY (demanda). A segunda só aparece na limitação 8 (Ryen e Svensson, 2015). Para uma banca de avaliação econômica, essa distinção é central, e ela explica por que os números divergem tanto.

**Proposta:**
> Há duas maneiras de pensar esse "até quanto". Uma pergunta quanto o sistema já gasta para produzir um QALY com o que faz hoje: acima disso, o tratamento novo tira de outros serviços mais saúde do que acrescenta. A outra pergunta quanto a sociedade estaria disposta a pagar por um QALY. As duas dão números diferentes, e o limiar de um país costuma ser uma escolha política informada por elas.

**Leitura sugerida:** Soárez PC, Novaes HMD. Cost-effectiveness thresholds and the Brazilian Unified National Health System. Cad Saude Publica. 2017;33(4):e00040717. doi:10.1590/0102-311X00040717. PMID 28538787. O registro foi conferido no PubMed, mas não há resumo disponível. Ler o texto antes de citá-lo para uma afirmação específica. As autoras são docentes da disciplina.

### 2.3 Incerteza (Parte 4)

**Hoje:** "E toda estimativa tem incerteza: os estudos podem estar errados para mais ou para menos."

**Problema:** é a única frase sobre incerteza. Análise de sensibilidade é parte obrigatória de toda avaliação econômica submetida à Conitec, e os relatórios trazem a probabilidade de o tratamento ser custo-efetivo. O próprio `FONTES.md` tem um exemplo pronto, o F107: nirsevimabe, "apenas 0,6% das simulações abaixo do limiar".

**Proposta** (um parágrafo curto, depois do impacto orçamentário):
> E toda estimativa tem incerteza. Por isso as análises refazem a conta milhares de vezes, variando os números dentro do que os estudos permitem, e mostram em quantas o tratamento fica abaixo do limiar. Num relatório recente da Conitec sobre um imunizante para bebês, só 0,6% dessas simulações ficaram abaixo da referência.

### 2.4 Custo não é só preço (Parte 4, primeira frase)

**Hoje:** "Saber quantos QALYs um tratamento ganha é metade da conta. A outra metade é o preço."

**Proposta:** "A outra metade é o custo: não só o preço do remédio ou do aparelho, mas também as consultas, os exames e as internações que ele traz ou evita."

### 2.5 Limitação 6: dizer o que aconteceu no caso da AME

**Hoje:** "…observou que não havia limiar definido para doenças ultrarraras (Conitec, Relatório 793). Pela regra geral, seria um 'não'. Para muita gente, um 'não' a esse bebê é inaceitável."

**Problemas:**
1. A Parte 4 diz que as ultrarraras e as terapias gênicas ficaram **fora** da regra. Escrever "pela regra geral, seria um 'não'" contradiz isso.
2. O leitor não fica sabendo o desfecho. Esse desfecho é o melhor exemplo do site para "o que se faz na prática": a incorporação veio com acordo de compartilhamento de risco.

**Proposta:**
> Pelo valor de referência, seria um "não" muitas vezes; mas esse tipo de tratamento ficou fora da regra, justamente porque ela não dá conta dele. Para muita gente, um "não" a esse bebê é inaceitável.

E, em "O que se faz na prática", depois de conferir na fonte:
> No caso da AME, o SUS passou a oferecer a terapia com um acordo de compartilhamento de risco: o pagamento depende de o tratamento funcionar como prometido.

**Fonte:** F106. O custo por QALY está **verificado**. A incorporação com compartilhamento de risco é **parcial**: conferir a portaria antes de publicar.

### 2.6 ANS e saúde suplementar (Parte 4, depois do parágrafo do NICE)

**Proposta:**
> Nos planos de saúde, a ANS também passou a exigir avaliação econômica para incluir tratamentos no rol, mas não adotou um valor de referência por QALY.

**Fonte:** F57 e F58 (status **parcial**: lei e resolução conferidas por fonte secundária; a ausência de limiar, por uma fonte jornalística). Conferir a RN 555/2022 antes de publicar, ou deixar de fora.

### 2.7 Experimento de escolha precisa de âncora (Parte 3)

**Hoje:** "A pessoa vê dois estados de saúde e só diz qual prefere. Milhares de escolhas assim revelam quanto cada problema pesa."

**Problema:** escolhas entre dois estados dão uma ordem e distâncias relativas, não um peso entre 0 e 1. Para virar peso, é preciso ancorar a escala na morte e na saúde plena. A tarifa brasileira do EQ-5D-Y-3L, citada no site, fez isso com troca de tempo: o arquivo da EuroQol se chama "Santo **DCE TTO** 2024".

**Proposta:** acrescentar "Para virar um peso entre 0 e 1, essas escolhas precisam ser ligadas à morte e à saúde plena, em geral com uma pergunta de troca de tempo."

### 2.8 "Utilidade" (Parte 3)

**Hoje:** "Os economistas chamam esse peso de utilidade."

**Sugestão opcional** (glossário ou nota): "Em rigor, só a aposta padrão mede utilidade no sentido da teoria da decisão, porque envolve risco; a troca de tempo mede um valor. Na prática, os dois são chamados de utilidade." Um professor de ATS tende a cobrar essa distinção (Drummond e colaboradores); para o leitor leigo ela é dispensável, por isso vai para o glossário.

### 2.9 Limitações 3 e 5 puxam em sentidos opostos

**Problema:** a limitação 3 critica o peso baixo, porque prolongar a vida de quem tem deficiência rende menos. A limitação 5 critica que o peso venha de quem não vive o estado, já que pacientes dão pesos mais altos. A defesa da limitação 5 já diz que pesos altos fazem tratar a doença "render" menos. Falta ligar as duas: a mesma troca de pesos que ameniza a limitação 3 agrava a outra ponta. É um ponto fino, bom para a autonomia do leitor (critério do Juiz C).

**Proposta**, no fim da defesa da limitação 5:
> Repare que isso conversa com a limitação 3: pesos mais altos diminuem a "dupla penalização" de quem tem deficiência, mas diminuem também o ganho de tratamentos que melhoram a vida dessas pessoas.

---

## 3. Precisão e redação

### 3.1 Origem do QALY (Parte 2)

**Hoje:** "A ideia tomou forma nos anos 1970, em trabalhos que propunham ajustar os anos de vida pela qualidade para comparar tratamentos diferentes (Weinstein e Stason, 1977)."

**Proposta:**
> A ideia de ajustar os anos de vida pela qualidade aparece no fim dos anos 1960; o nome QALY, em meados dos anos 1970. Ela se espalhou pelas análises de custo-efetividade a partir de um artigo de 1977 (Weinstein e Stason, 1977).

O texto não cita Klarman nem Zeckhauser, cujas referências estão **parciais** em `FONTES.md`, e respeita a nota do F3: "não escrever 'inventaram o QALY'".

### 3.2 Juízo de valor antes da hora (Parte 2)

**Hoje:** "Essa é a principal qualidade da medida: ela junta as duas coisas num número só."

**Problema:** "principal qualidade" é juízo de valor no trecho que só define a medida. As vantagens vêm na Parte 5.

**Proposta:** "Essa é a ideia central da medida: ela junta as duas coisas num número só."

### 3.3 Frases absolutas nas vantagens (Parte 5; apontado pelo Juiz C e não aplicado)

- "Sem uma medida única, não há como comparar…": a análise multicritério compara sem medida única (Parte 7). **Proposta:** "Sem uma medida comum, fica muito difícil comparar…".
- "E a mesma regra vale para o pedido de uma grande empresa e para o de um hospital universitário." **Proposta:** "…vale, em princípio, para…".

### 3.4 Limitação 3: rótulo dos autores e fecho (Juiz B, polimento 6 da rodada 5, ainda aberto)

- "Um artigo de autores favoráveis à medida examinou…": o rótulo não tem fonte. **Proposta:** "Um artigo que examinou a objeção da dupla penalização reconheceu…".
- O bloco "O que responde quem defende" termina com a réplica do crítico. **Proposta:** acrescentar no fim "O debate continua aberto."
- "Movimentos de pessoas com deficiência fazem a crítica em primeira pessoa" está sem referência. **Proposta:** citar o relatório do National Council on Disability (2019), que recomendou rejeitar o QALY (F81 e R26, status **parcial**: conferir o relatório).

### 3.5 Limitação 7: frase obscura

**Hoje:** "O desconto. Com 5% ao ano, um ganho daqui a 30 anos conta menos de um quarto. A vacina de hoje perde para o remédio de hoje."

**Proposta:** "…conta menos de um quarto. Por isso, uma vacina que evita doença daqui a décadas perde, na conta, para um remédio que ajuda já."

### 3.6 Limitação 8: fonte primária para o STF

**Hoje:** a condição do Supremo é citada pela página "Judicialização" da Conitec (F123, verificada).

**Proposta:** manter a página e acrescentar a decisão do próprio Supremo (tese do Tema 6, RE 566.471, e as súmulas vinculantes de 2024 sobre fornecimento de medicamentos). **Conferir no portal do STF antes de citar:** o número do recurso e o das súmulas foram lembrados nesta revisão, não verificados.

### 3.7 Interativo 4: nota sob o gráfico (Juiz B, polimento 4 da rodada 5, pendente em parte)

A nota explica só "Saúde que sai de outro lugar". Quando o tratamento novo poupa dinheiro, o título na tela é outro. **Proposta:** acrescentar "Quando o tratamento novo poupa dinheiro, a conta é a mesma ao contrário: o que se poupa dividido por R$ 40 mil."

### 3.8 Pequenos

- Parte 3: "Pesquisadores entrevistam milhares de pessoas e pedem que comparem esses estados…". No caso brasileiro, cada pessoa avaliou 7 estados, e o conjunto cobriu os 243 (F16). Uma oração resolve: "cada pessoa avalia alguns estados, e juntas cobrem todos".
- Parte 2: "1 é a saúde plena: nenhum problema." Pode virar "nenhum problema em nenhuma das perguntas do questionário", para não sugerir uma saúde perfeita absoluta.

---

## 4. Produto técnico (o que ainda limita a nota, segundo o Juiz B)

1. **Teste com leitores reais.** É a maior lacuna do produto, declarada no memorial (§7) e apontada pelo Juiz B em todas as rodadas. Proposta mínima e viável: aplicar as cinco perguntas de `COMPREENSAO.md` antes e depois da leitura a 5 a 10 pessoas do público-alvo (por exemplo, conselheiros de saúde, residentes de outras áreas ou estudantes de graduação), cronometrar uma partida do jogo e registrar os resultados no memorial (§4a, "Como medir"). Mesmo um piloto pequeno transforma uma "validação simulada" em evidência.
2. **Citação completa.** Os autores já estão no site, mas a citação ainda não tem versão nem data de acesso. Falta também o programa de pós-graduação e um contato ou ORCID. **Proposta:** "Kfouri F, Amaral LP, Mota MVP, Santos TR. A régua da saúde: o que é o QALY, suas vantagens e limitações [recurso eletrônico]. Versão 1.0. São Paulo: Faculdade de Medicina da USP; 2026. Disponível em: https://felkfouri.github.io/SaudePraQuem2/. Acesso em: <data>." Depositar a versão no Zenodo daria um DOI permanente. A abreviação dos sobrenomes precisa ser conferida pelos autores (D35).
3. **Memorial §7** (Juiz B, polimento 8 da rodada 5): acrescentar uma linha sobre −0,177 (soma dos coeficientes arredondados) contra −0,176 (literatura). Na limitação da saúde deslocada, acrescentar "também quando o limite escolhido é R$ 120 mil".
4. **Números USP no memorial.** O repositório é público; cabe aos autores decidir se esses números ficam (D35).
5. **Teste que prende os `limites` do jogo** (Juiz B, polimento 7; Juiz D). É questão técnica, sem efeito no texto. Fica registrado.

---

## 5. O que está bom e não deve ser desfeito

- A estrutura fixa de cada limitação (problema, exemplo, defesa, prática) e a ressalva em cada vantagem. É o que dá ao texto o equilíbrio que o tema pede.
- Os qualificadores das quatro situações do limite de 3 vezes, conferidos no Quadro 1 do relatório de 2022.
- A separação entre referência (R$ 40 mil) e limite (R$ 120 mil) no interativo 4, com o "escolha de prioridade, não resultado da conta".
- "O que fica de pé dos dois lados" e o fecho com perguntas, sem conclusão.
- A precisão sobre a lei americana ("não proíbe o QALY, como às vezes se diz").
- A nota de transparência em "Sobre", que separa o que é dado real do que é ilustrativo.
