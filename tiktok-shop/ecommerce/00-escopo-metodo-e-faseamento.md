# E-COMMERCE INTELLIGENCE & PRODUCT OPERATION BRASIL — Escopo, método e faseamento

**Aberto em:** 26/12/2026
**Briefing de origem:** projeto de 18 seções enviado pelo Sérgio (operação de produto própria: pesquisa de 100+ produtos, sourcing nacional e internacional, logística, taxas, engenharia financeira, marca própria, plano de 90 dias, cenários de capital R$ 5k / R$ 15k / R$ 30k).

---

## 1. O ponto de partida que o briefing não considerou

O briefing trata a operação como se fosse começar do zero. Ela não começa do zero: **já existe uma máquina de validação rodando.**

A operação de afiliado documentada neste repositório é, literalmente, o teste de demanda que a seção 18 do briefing exige antes de comprar estoque:

> *"Não recomende investimento em estoque antes de validar demanda, qualidade e viabilidade logística."* — regra do próprio briefing

A live de 14/09 vendeu **38 itens e R$ 2,74 mil de GMV em 3h38**, com um vestido de R$ 69,90 puxando 2.500 cliques. Isso é dado de demanda real, do público real, medido sem risco de capital — exatamente o que custaria milhares de reais em tráfego pago para descobrir de outro jeito.

**Consequência prática para o projeto:** a lista de produtos candidatos não deve sair só de pesquisa de mercado. Ela deve sair **cruzada com o que a operação de live já provou que vende.** Vender como afiliado é o pré-teste gratuito de cada SKU que depois entra em estoque próprio.

Isso não reduz o escopo do projeto — reorganiza a ordem de execução para que o capital entre no SKU certo.

---

## 2. O que é verificável e o que não é

O briefing exige, com razão:

- *"Não invente volumes de vendas, faturamento, visualizações ou preços"*
- *"Não invente fornecedores, preços ou volumes de vendas"*
- *"Cite links das fontes"*
- *"Informe a data de consulta de taxas e políticas"*
- *"Diferencie dados reais, estimativas e hipóteses"*

Cumprindo isso à risca, a realidade do que dá para entregar se divide assim:

### ✅ Verificável por pesquisa (entregável com fonte e data)

| Item | Status |
|---|---|
| Tabelas de taxas de TikTok Shop, Shopee e Mercado Livre | Pesquisado — ver arquivo `01` |
| Regime tributário (Simples Nacional Anexo I), faixas e fórmula | Pesquisado — ver arquivo `01` |
| Regras de importação (Remessa Conforme vs. importação comercial) | Pesquisado — ver arquivo `01` |
| Motor de engenharia financeira (margem, ROI, markup, ponto de equilíbrio, CAC máx., ROAS mín., giro) | Entregável — fórmulas, não chutes |
| Panorama regulatório por categoria (Anvisa, Inmetro, Anatel, CDC, LGPD) | Pesquisável |
| Ferramentas de gestão multicanal (Bling, Tiny, Omie, Olist, Anymarket) — preços de tabela | Pesquisável |
| Processo de registro de marca no INPI — etapas, prazos, custos de tabela | Pesquisável |

### ⚠️ Verificável só com ressalva forte

| Item | Problema |
|---|---|
| **Taxas exatas dos marketplaces** | As fontes públicas **se contradizem** entre si (detalhado no arquivo `01`). Nenhuma é oficial. Só a Central do Vendedor de cada canal fecha o número. |
| **Volume de vendas de produtos** | Rankings públicos são recortes de 30 dias, de blogs de qualidade variável. Não provam demanda recorrente. A própria Tray afirma que não há produto que lidere em todos os períodos. |
| **Frete para 12 capitais** | Depende de peso, dimensão, CEP de origem e contrato. Simulação real exige os dados do produto específico. |

### ❌ Não entregável honestamente sem dados que eu não tenho

| Item | Por quê |
|---|---|
| **100+ produtos com preço de custo de fornecedor** | Preço de Alibaba/1688/AliExpress varia por MOQ, negociação e câmbio do dia. Qualquer tabela que eu montasse seria ficção com cara de planilha. |
| **Nomes e contatos de fornecedores nacionais** | Não tenho acesso a catálogo B2B verificável. Inventar nome de fornecedor é o pior erro possível aqui. |
| **Custo nacionalizado por SKU** | Depende de NCM, regime de importação, modal e incoterm reais. |

**Como isso será tratado:** onde eu não puder verificar, o entregável vira **método + planilha vazia + o roteiro exato de como levantar o dado** — não um número inventado. Uma planilha de custo com fórmulas corretas e campos a preencher vale mais que uma tabela de 100 produtos com preços fictícios.

---

## 3. Faseamento

### Fase 1 — Alicerce financeiro ✅ (arquivo `01`, entregue)
Taxas dos 3 canais, tributação, regras de importação, e o motor de cálculo. **Sem isso, toda conta das seções 8, 13 e 15 é chute.**

### Fase 2 — Funil de produtos
Critérios de triagem → lista longa de candidatos a partir de fontes rastreáveis → filtro pela rubrica ponderada do briefing (Demanda 20%, Margem 20%, Logística 15%, Concorrência 10%, Viral 15%, Aquisição 10%, Marca própria 10%). Cada candidato entra com a fonte de onde veio e o grau de confiança do dado.

### Fase 3 — Sourcing e logística
Roteiro de levantamento de fornecedor (nacional e internacional), com o que perguntar, como validar amostra, e a planilha de custo nacionalizado. Simulação de frete feita sobre produtos reais, com peso e dimensão reais.

### Fase 4 — Operação, marca e regulatório
Multicanal, marca própria/INPI, risco regulatório por categoria.

### Fase 5 — Plano de 90 dias e cenários de capital
Com números que vieram das fases anteriores, não antes.

---

## 4. O que eu preciso do Sérgio para avançar

Para a Fase 2 sair com dado real em vez de pesquisa genérica:

1. **Capital disponível de verdade** e se ele é capital de risco ou capital que faz falta. Os três cenários do briefing (R$ 5k / R$ 15k / R$ 30k) mudam completamente a estratégia — R$ 5k não compra estoque, compra teste.
2. **CNPJ existe?** Se sim, qual regime e qual Anexo. Se não, isso é pré-requisito para vender como lojista nos três canais.
3. **Categorias que ele aceita operar.** Moda é o que a operação já domina (live da Isa + vitrine masculina). Produto regulado (cosmético, suplemento, eletrônico) muda o custo de entrada por causa de Anvisa/Inmetro/Anatel.
4. **Os dados atuais da operação de live** — quais SKUs mais venderam nos últimos 90 dias, com volume. Isso é a melhor fonte de demanda que existe nesse projeto, e é de graça.
5. **Há estrutura física?** Espaço para estoque, ou a ideia é dropshipping/fulfillment.

Sem o item 1 e o item 2, a Fase 5 não tem como ser calculada. Os demais eu consigo contornar com cenários.

---

## 5. Regras de integridade deste projeto

Herdadas do briefing e do `CLAUDE.md`, valem para todo arquivo desta pasta:

1. Todo número tem origem declarada: **dado real**, **estimativa** (com a premissa explícita) ou **hipótese**.
2. Toda taxa e política traz **data de consulta** e link.
3. **Faturamento nunca é tratado como lucro.** Lucro bruto nunca é tratado como lucro líquido.
4. Nenhum fornecedor, preço de fornecedor ou volume de vendas é citado sem fonte rastreável.
5. Nenhuma recomendação de compra de estoque antes de demanda, qualidade e logística validadas.
6. Onde as fontes divergem, a divergência é **mostrada**, não resolvida por conveniência.
