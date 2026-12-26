# Fase 2 — Análise de produtos, engenharia de preço e cenários de capital

**Data: 26/12/2026** · CNPJ confirmado pelo Sérgio (ativo, apto a vender).

## Premissas declaradas (o que assumi para não travar a análise)

| Premissa | Base |
|---|---|
| **Categoria = moda feminina**, com moda masculina como frente secundária | É onde a operação já tem demanda provada (live da Isa: 35 vestidos em 3h38) e público aquecido. Moda não tem barreira de Anvisa/Inmetro/Anatel — entrada regulatória ~zero. |
| **Canal primário = TikTok Shop** | É onde está o canal de aquisição orgânico. Shopee e Mercado Livre entram como escoamento de estoque parado, não como canal principal. |
| **Tributação = Simples Anexo I, 1ª faixa (4% efetivo)** | Operação começando; permanece até R$ 180 mil de RBT12. |
| **Capital: os três cenários do briefing** (R$ 5k / R$ 15k / R$ 30k) | O Sérgio não informou o valor. Cobri os três em vez de esperar. |

> **Status dos dados:** demanda = pesquisa com fonte citada + dado real da própria operação. Taxas = pesquisa de 26/12/2026 (ver arquivo `01`, com divergências). Custos de fornecedor = **não cotados**; trabalho com **teto de custo**, que é o número que importa para decidir compra.

---

# PARTE 1 — A engenharia de preço (a descoberta mais importante)

Antes de escolher produto, é preciso entender onde a faixa de preço destrói ou protege a margem. Rodei a estrutura de taxas do arquivo `01` preço a preço.

## 1.1 TikTok Shop — o custo do canal por faixa de preço

Fórmula: abaixo de R$ 50 → 10% + 6% SFP + R$ 4. De R$ 50 em diante → 6% + 6% SFP + R$ 6.

| Preço de venda | Taxa total | % do preço |
|---|---|---|
| R$ 20,00 | R$ 7,20 | **36,0%** 🔴 |
| R$ 30,00 | R$ 8,80 | **29,3%** 🔴 |
| R$ 40,00 | R$ 10,40 | **26,0%** 🟡 |
| R$ 49,99 | R$ 12,00 | **24,0%** 🟡 |
| R$ 50,00 | R$ 12,00 | **24,0%** 🟡 |
| R$ 69,90 | R$ 14,39 | **20,6%** 🟢 |
| R$ 99,90 | R$ 17,99 | **18,0%** 🟢 |
| R$ 129,90 | R$ 21,59 | **16,6%** 🟢 |
| R$ 179,90 | R$ 27,59 | **15,3%** 🟢 |

**Três conclusões:**

1. **Abaixo de R$ 40, vender com estoque próprio no TikTok Shop é estruturalmente inviável.** A R$ 30, o canal leva 29,3% antes de você pagar o produto, o imposto ou a embalagem. Não existe fornecedor barato o suficiente para compensar isso.
2. **O degrau de R$ 50 é neutro.** Calculando os dois lados: R$ 49,99 custa 24,00% e R$ 50,00 custa 24,00% — a tabela foi calibrada para não ter salto. *(Correção do que escrevi no arquivo `01`: eu havia alertado para verificar os dois lados desse degrau. Verifiquei: no TikTok ele não existe. Na Shopee existe, e é grave — ver abaixo.)*
3. **A taxa cai assintoticamente para 12%.** Quanto maior o ticket, melhor a margem percentual. Isso empurra a operação para cima, não para baixo.

## 1.2 Shopee — a zona morta de R$ 80 a R$ 87,78

Aqui há um degrau real e caro. Faixa até R$ 79,99: 20% + R$ 4,50. Acima: 14% + R$ 16 a R$ 26.

| Preço | Taxa | Receita líquida |
|---|---|---|
| R$ 79,99 | R$ 20,50 | **R$ 59,49** |
| R$ 80,00 | R$ 27,20 | R$ 52,80 🔴 |
| R$ 85,00 | R$ 27,90 | R$ 57,10 🔴 |
| **R$ 87,78** | R$ 28,29 | **R$ 59,49** ← empata |
| R$ 95,00 | R$ 29,30 | R$ 65,70 ✅ |

**Vender entre R$ 80,00 e R$ 87,78 na Shopee rende menos do que vender a R$ 79,99.** São quase R$ 8 de zona morta: você cobra mais caro do cliente e recebe menos. Para superar o que R$ 79,99 entrega, é preciso pular direto para **R$ 88 ou mais.**

> ⚠️ Esse cálculo usa R$ 16,00 como taxa fixa da primeira faixa acima de R$ 79,99 — valor que vem de fonte não-oficial e **com divergência entre fontes** (ver arquivo `01`). A existência da zona morta é robusta; a largura exata precisa de confirmação na Central do Vendedor.

## 1.3 Teto de custo — quanto você pode pagar no fornecedor

Este é o número que decide a compra. Trabalhando com **margem de contribuição alvo de 35%**, no TikTok Shop, imposto de 4% e R$ 1,50 de embalagem:

| Preço de venda | Taxa canal | Imposto | MC alvo (35%) | **Teto de custo** | Markup |
|---|---|---|---|---|---|
| R$ 49,90 | R$ 11,98 | R$ 2,00 | R$ 17,47 | **R$ 16,95** | 2,94× |
| R$ 69,90 | R$ 14,39 | R$ 2,80 | R$ 24,47 | **R$ 26,74** | 2,61× |
| R$ 99,90 | R$ 17,99 | R$ 4,00 | R$ 34,97 | **R$ 41,44** | 2,41× |
| R$ 129,90 | R$ 21,59 | R$ 5,20 | R$ 45,47 | **R$ 56,14** | 2,31× |
| R$ 179,90 | R$ 27,59 | R$ 7,20 | R$ 62,97 | **R$ 80,64** | 2,23× |

**Como usar:** chegou no fornecedor e a peça que você quer vender a R$ 69,90 custa mais de **R$ 26,74**? Ou você sobe o preço de venda, ou não compra. Sem exceção, sem "nessa eu aceito menos margem".

Note que o markup necessário **cai** conforme o ticket sobe (2,94× a R$ 49,90 contra 2,23× a R$ 179,90). Ticket alto exige menos de você na negociação com o fornecedor.

---

# PARTE 2 — Ranking ponderado dos candidatos

Rubrica do briefing: **Demanda 20% · Margem 20% · Logística 15% · Viral 15% · Concorrência 10% (invertida) · Aquisição 10% · Marca própria 10%.**

## 2.1 O que a pesquisa confirmou sobre demanda

- **Moda feminina e lingerie lideram as vendas do TikTok Shop Brasil**, seguidas por beleza e cuidados pessoais.
- Dentro de moda, os mais vendidos são, nesta ordem: **calças femininas → camisetas e blusinhas femininas → vestido casual feminino.**
- Moda e beleza cresceram **mais de 150%** nas vendas do TikTok Shop no 1º semestre de 2026.
- **Não existe ranking oficial e permanente de SKUs.** Os percentuais que circulam vêm de pesquisa de consumo, não de dados de venda da plataforma.

Fontes: [Mercado&Consumo](https://mercadoeconsumo.com.br/06/09/2026/ecommerce/vendas-de-moda-e-beleza-no-tiktok-shop-crescem-mais-de-150-no-brasil/) · [Canaltech](https://canaltech.com.br/mercado/1-ano-de-tiktok-shop-no-brasil-o-que-o-brasileiro-mais-compra-na-plataforma/) · [TikTok Newsroom](https://newsroom.tiktok.com/tiktok-shop-cresce-102-vezes-em-seu-primeiro-ano-no-brasil?lang=pt-BR) · [TecMundo](https://www.tecmundo.com.br/mercado/413615-tiktok-shop-cresce-102-vezes-em-um-ano-e-transforma-compra-online-dos-brasileiros.htm)

## 2.2 A tabela

| # | Candidato | Dem | Mar | Log | Vir | Conc | Aqu | MP | **NOTA** | |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Vestido casual feminino** | 8 | 8 | 7 | 10 | 4 | 10 | 7 | **78,5** | 🟢 BOA |
| 2 | **Conjunto feminino (2 peças)** | 6 | 9 | 6 | 9 | 6 | 9 | 8 | **75,5** | 🟢 BOA |
| 3 | **Calça feminina** | 9 | 8 | 5 | 8 | 3 | 8 | 8 | **72,5** | 🟢 BOA |
| 4 | **Moda masculina básica** | 5 | 6 | 8 | 7 | 8 | 7 | 9 | **68,5** | 🟢 BOA |
| 5 | Blusinha / cropped | 8 | 4 | 9 | 6 | 3 | 8 | 6 | **63,5** | 🟡 TESTAR |
| 6 | Saia | 5 | 6 | 7 | 7 | 7 | 7 | 6 | **63,0** | 🟡 TESTAR |
| 7 | Lingerie | 7 | 5 | 6 | 4 | 5 | 5 | 7 | **56,0** | 🟡 TESTAR |

*Notas de 0 a 10. Concorrência é invertida (nota alta = menos saturado). Demanda apoiada em fonte citada + dado da própria operação; demais critérios são julgamento estruturado, não dado medido.*

## 2.3 As três leituras que a rubrica produziu

**A categoria nº 1 em demanda não é a nº 1 em oportunidade.** Calça feminina lidera as vendas da plataforma, mas cai para 3º lugar por dois motivos: é a peça com **pior índice de devolução em moda** (caimento e tamanho em calça é implacável) e é a mais saturada justamente por ser a mais vendida.

**A categoria nº 2 em demanda é uma armadilha de margem.** Blusinha/cropped vende muito e é a melhor logística da lista — mas o preço natural dela é R$ 29–59, exatamente a faixa onde o TikTok cobra 26–36%. Alta demanda em faixa de preço ruim não é oportunidade, é volume sem lucro. Despencou para 5º.

**O vencedor é o que a operação já provou.** Vestido casual lidera por uma razão que nenhum concorrente consegue copiar: **nota 10 em Aquisição e nota 10 em Viral.** A Isa já vendeu 35 unidades de um vestido de R$ 69,90 em uma única live, sem um centavo de anúncio, e o formato "provador ao vivo" foi feito para vestido — gira, mostra caimento, transforma. O ponto fraco é Concorrência (nota 4), e ele é compensado pelo canal próprio.

**Menção ao conjunto feminino (2º lugar, 75,5):** é o candidato mais subestimado. Tem o **melhor ticket natural da lista** (R$ 99–179, onde a taxa cai para 16–18%), concorrência bem menor que vestido e calça, e resolve a objeção de tamanho melhor que calça porque a parte de cima é mais tolerante. Se o vestido é a aposta segura, o conjunto é a aposta de margem.

---

# PARTE 3 — Sazonalidade: o que comprar AGORA

Hoje é **26 de dezembro**. Isso importa muito e muda o SKU de entrada:

- Estamos em **pico de verão** e entrando em **janeiro**, que concentra liquidação, troca de presente e volta às aulas.
- **O SKU provado da operação é de setembro** — "Vestido Longo Modal Tricot". Tricot é malha de meia-estação. **O produto que provou a demanda não é necessariamente o produto certo para comprar em estoque agora.**

O que a demanda provada realmente diz: **o público da Isa compra vestido longo a R$ 69,90.** O tecido é variável, a categoria e a faixa de preço são o ativo. Para dezembro/janeiro, a tradução é tecido leve — viscose, linho, malha leve, laise — na mesma faixa de preço e no mesmo comprimento.

> ⚠️ Comprar tricot em dezembro porque tricot vendeu em setembro seria ler o dado errado. A faixa de preço e o formato são o que se repete; o tecido acompanha a estação.

---

# PARTE 4 — Cenários de capital

Regra que vale nos três: **estoque nunca recebe 100% do capital.** Marketplace repassa com atraso — esse dinheiro fica parado e, se todo o capital virou peça, a operação trava na primeira reposição.

Divisão aplicada: **60% estoque · 25% giro/reserva · 15% operação.**

Cálculos com teto de custo de **R$ 26,74** (vestido a R$ 69,90) e MC unitária de **R$ 24,47**.

## 🔹 Cenário R$ 5.000 — compra teste, não compra estoque

| Destino | Valor |
|---|---|
| Estoque | R$ 3.000 → **~112 peças** |
| Giro / reserva de reposição | R$ 1.250 |
| Operação (embalagem, etiqueta, fotos) | R$ 750 |

- **1 SKU**, 2 cores, grade P/M/G/GG = 8 variantes ≈ 14 peças por variante.
- GMV potencial com venda total: **R$ 7.829** · MC total: **R$ 2.741**
- **Horizonte de escoamento:** a live de 14/09 moveu 35 unidades do produto herói. 112 peças ≈ **3 lives** — de 2 a 4 semanas.

**Veredito:** R$ 5.000 não monta operação, monta **um teste de um SKU**. E está certo que seja assim: é exatamente o que a regra do seu briefing manda fazer antes de comprometer capital.

## 🔹 Cenário R$ 15.000 — operação mínima viável

| Destino | Valor |
|---|---|
| Estoque | R$ 9.000 → **~336 peças** |
| Giro / reserva | R$ 3.750 |
| Operação + ferramenta de gestão | R$ 2.250 |

- **3 SKUs** (ex.: vestido longo, conjunto, calça), 2–3 cores cada.
- GMV potencial: **R$ 23.486** · MC total: **R$ 8.222**
- Já comporta um **SKU de ticket mais alto** (R$ 99–129) para melhorar a margem média da operação.

**Veredito:** é o menor capital que sustenta reposição sem quebrar o caixa. Abaixo disso, um SKU que vende bem esgota e você fica sem produto no ar justamente no momento em que o algoritmo está entregando.

## 🔹 Cenário R$ 30.000 — operação com marca própria

| Destino | Valor |
|---|---|
| Estoque | R$ 18.000 → **~673 peças** |
| Giro / reserva | R$ 7.500 |
| Operação + marca própria (etiqueta, tag, INPI) | R$ 4.500 |

- **5 a 6 SKUs**, com grade completa.
- GMV potencial: **R$ 47.043** · MC total: **R$ 16.468**
- Comporta **private label**: etiqueta própria em peça de confecção, o que tira você da guerra de preço do produto idêntico.

**Veredito:** é a partir daqui que a operação deixa de ser revenda e começa a construir ativo.

> 📌 Todos os GMV acima são **potencial de venda total do lote**, não previsão. Nenhum é lucro: a MC ainda precisa pagar os custos fixos (contador, ferramenta, pró-labore). **Faturamento não é lucro, MC não é lucro líquido.**

---

# PARTE 5 — O protocolo de compra (a regra que protege o capital)

A regra nº 18 do seu próprio briefing: *"Não recomende investimento em estoque antes de validar demanda, qualidade e viabilidade logística."*

Você tem uma vantagem que quase nenhum lojista tem: **pode testar o SKU exato como afiliado antes de comprar uma única peça.** O teste custa zero e ainda paga comissão.

```
1. ESCOLHE o SKU candidato no Central de Afiliados
   (vestido longo, tecido de verão, faixa R$ 69-99)
         ↓
2. VENDE como afiliado em 2 lives + 5 vídeos
   Mede: cliques, CTOR, carrinho→compra, devolução
         ↓
3. CORTA se CTOR < 1,5% ou se devolução for alta
   Custo do erro: R$ 0
         ↓
4. PASSOU? Vai ao Brás/Bom Retiro, pede AMOSTRA
   Confere tecido, costura, grade e caimento na mão
         ↓
5. COMPRA só o que passou nos dois filtros,
   e só se o custo estiver abaixo do TETO da Parte 1.3
```

Cada etapa só existe para impedir que capital entre em SKU não validado. **O passo 2 é o seu diferencial competitivo** — concorrente nenhum descobre de graça o que você descobre.

## Sourcing — o que a pesquisa apurou

| Polo | Perfil | Observação |
|---|---|---|
| **Brás (SP)** | Moda feminina, fast fashion, grande variedade para revenda | Porta de entrada natural |
| **Bom Retiro (SP)** | Moda feminina premium, alfaiataria, maior valor agregado | Onde está o conjunto de ticket alto |
| **Goiânia (GO)** | Jeans moderno, forte apelo visual para redes sociais | Relevante se entrar em calça feminina |

**Pedido mínimo (dados de anúncios de terceiros, a confirmar):** entrada típica de atacado entre **R$ 300 e R$ 500**; "alto-atacado" a partir de **R$ 1.500**, geralmente exigindo 3+ unidades por produto. Alguns fornecedores trabalham por peça (6 ou 12 peças sortidas).

**Leitura:** os mínimos são **baixos o suficiente para o cenário de R$ 5.000 funcionar.** Não há barreira de MOQ no fornecedor nacional — o que confirma a decisão do arquivo `01` de começar nacional e não importado.

Fontes: [Tray — fornecedores do Brás](https://tray.com.br/escola/fornecedores-de-roupas-bras/) · [Nuvemshop](https://nuvemshop.com.br/blog/fornecedores-de-roupa/) · [Loggi](https://loggi.com/conteudos/empreendedorismo/lista-de-fornecedores-de-roupas/) · [Shopify](https://www.shopify.com/br/blog/fornecedores-de-roupas-femininas-em-atacado)

> ⚠️ Não cito nome de fornecedor específico. As listas públicas são de blogs comerciais, muitas com link de afiliado, e não tenho como verificar preço, qualidade ou se a empresa segue ativa. Nome de fornecedor é o tipo de dado que precisa ser checado presencialmente — e é exatamente o que o passo 4 do protocolo faz.

---

# PARTE 6 — Decisão

**EU TESTARIA:** vestido longo feminino em tecido de verão, faixa **R$ 69,90 a R$ 99,90**, comprado no Brás, validado antes como afiliado.

**Por quê:** é o único candidato com demanda provada pela própria operação (35 unidades/live), nota máxima em viralização e aquisição, faixa de preço na zona boa da tabela de taxas (18–20,6%), MOQ nacional compatível com qualquer um dos três cenários de capital, e risco regulatório zero.

**O que eu NÃO faria agora:**
- Comprar **blusinha/cropped** por causa do volume de vendas — a faixa de R$ 29–59 entrega o canal 26–36% e não sobra margem.
- Comprar **calça feminina** como primeiro SKU — é a nº 1 em demanda e a pior em devolução; é SKU para quando a operação já tiver caixa para absorver troca.
- **Importar da China** em qualquer um dos três cenários — regime comercial, não Remessa Conforme (arquivo `01`), e capital parado no desembaraço mata o giro.
- Precificar qualquer coisa **entre R$ 80 e R$ 87,78 na Shopee.**

**O que falta para fechar o plano de 90 dias:** qual dos três cenários de capital é o real. A estratégia de R$ 5.000 (um SKU, teste) e a de R$ 30.000 (seis SKUs, marca própria) são operações diferentes, não a mesma em escalas diferentes.
