# Análise — LIVE da Isa de 14/09/2026 (noite)

**Fonte dos dados:** Console de LIVE (18:18) e painel "Análise de transmissões ao vivo" (21:56, live rodando há 03:38:27). Conta `isa.seccato`.
**Status dos números:** dados reais lidos do painel do TikTok. Os cálculos de taxa são meus, derivados desses números.

---

## 1. O que aconteceu: saltou de patamar

| Métrica | Live da tarde (diagnóstico anterior) | Live de 14/09 à noite | Variação |
|---|---|---|---|
| GMV atribuído | R$ 153,90 | **R$ 2,74 mil** | **~18×** |
| Itens vendidos | 2 | **38** | 19× |
| Espectadores simultâneos | 18 (PCU) | **90** | 5× |
| Cliques no produto | ~103 | **2,8 mil** | ~27× |
| Produtos na live | 5 | 8 | — |
| Duração | — | 3h38 | — |

Isso é um resultado real e merece ser reconhecido como tal: **uma live de R$ 2,7 mil de GMV gera ~R$ 274 de comissão a 10%.** É a maior performance documentada até agora.

**Mas o crescimento veio de VOLUME, não de conversão.** Essa distinção é tudo o que importa daqui pra frente.

---

## 2. O funil do produto herói (dado exato do Console)

**Vestido Longo Modal Tricot Feminino — R$ 69,90 (de R$ 109,00), oferta relâmpago, fixado**

```
2.500 cliques
    ↓  11,8%
  295 adicionados ao carrinho
    ↓  11,9%
   35 itens vendidos
```

- **CTOR (clique → venda): 35 / 2.500 = 1,4%**
- **Carrinho → compra: 35 / 295 = 11,9%**

Comparando com o diagnóstico anterior:

| Taxa | Antes | Agora | Leitura |
|---|---|---|---|
| CTOR | 1,80% | **1,4%** | não melhorou — piorou um pouco |
| Carrinho → compra | 8,9% (4/45) | **11,9%** (35/295) | melhorou pouco |

**Conclusão dura:** a live cresceu 18× porque o TikTok entregou muito mais tráfego, não porque a operação ficou melhor em vender. A eficiência continua praticamente a mesma.

---

## 3. O custo do vazamento, agora quantificado

**295 carrinhos, 35 compras → 260 carrinhos abandonados em um único produto, numa única live.**

A R$ 69,90 cada:

- **GMV deixado na mesa: 260 × R$ 69,90 = R$ 18.174**
- **Comissão perdida (10%): ~R$ 1.817**

Em uma live. O vazamento é **6,6× maior que o GMV que a live efetivamente fez.**

Cenários de recuperação do carrinho (só esse produto, mesmo tráfego):

| Carrinho → compra | Vendas | GMV do produto | Ganho vs. hoje |
|---|---|---|---|
| 11,9% (hoje) | 35 | R$ 2.447 | — |
| 20% | 59 | R$ 4.124 | +R$ 1.677 |
| 25% | 74 | R$ 5.173 | +R$ 2.726 |
| 30% | 88 | R$ 6.151 | +R$ 3.704 |

> ⚠️ As faixas de 20–30% são **metas internas de trabalho**, não benchmark de mercado citado. Não tenho fonte verificada de conversão média de carrinho em live de moda no Brasil.

Chegar a 25% de conversão de carrinho **mais que dobraria o GMV da live inteira** — sem um espectador a mais.

---

## 4. O número novo que muda a estratégia: 14 segundos

**Duração média de visualização: 14s.**

Esse é o dado mais acionável das duas telas, e ele **invalida parte do que eu recomendei antes.** Preciso corrigir:

O banco de 48 falas de garantia foi montado para rodar **a cada 3 minutos**, seguindo a própria dica do painel do TikTok (que apontava 15,38 min e recomendava 3–5 min). Com retenção média de 14 segundos, essa cadência não funciona:

- Um ciclo de 3 min = 180s. Com 14s de média, **aproximadamente 1 em cada 13 espectadores chega a ouvir uma garantia.**
- O "reset a cada 10–15 minutos" do playbook de lives: a esmagadora maioria **nunca** presencia um reset.
- Os blocos de 15 minutos do roteiro "Provador ao Vivo" pressupõem uma audiência que acompanha. Ela não acompanha.

### A correção

**O loop completo precisa caber em 60–90 segundos, não em 15 minutos.**

Cada minuto de live tem que ser uma live inteira para quem acabou de entrar. O ciclo mínimo:

```
0–15s   PRODUTO  — nome + para quem serve  ("esse é o modal tricot, veste do P ao GG")
15–30s  PREÇO    — âncora + preço atual     ("tava 109, na live tá 69,90")
30–50s  TAMANHO  — a objeção nº 1 da moda   ("sou tamanho X e uso Y, veja o caimento")
50–65s  GARANTIA — 1 fala do banco das 8    (rotaciona a cada ciclo)
65–90s  CTA      — ação específica          ("carrinho, cupom, fecha agora")
```

Isso dá **~40 ciclos completos em 1h**, e cerca de 145 numa live de 3h38. Quem entra em qualquer segundo ouve o pacote inteiro em no máximo 90 segundos.

**O banco de 48 falas continua válido** — o que muda é a frequência: uma garantia por ciclo de 60–90s, rotacionando a Roda das 8. Em 3h38 de live não há repetição perceptível porque o público troca o tempo todo.

### Por que 14s também explica o carrinho abandonado

Com 14s de média, a pessoa clica no produto, vai pro carrinho e **sai antes de ouvir qualquer coisa que resolva a dúvida dela** (tamanho, prazo, troca). O carrinho não é abandonado por preço — é abandonado por **dúvida não respondida**, porque a resposta nunca chegou aos ouvidos dela.

Encurtar o loop ataca o CTOR e o carrinho abandonado ao mesmo tempo. É a mesma alavanca.

---

## 5. Ponto de atenção: 8 produtos com 1 herói

O produto fixado concentrou **2.500 dos 2.800 cliques (~89%)**. Os outros 7 produtos dividiram ~300 cliques.

Isso não é necessariamente ruim — concentrar é bom para a oferta relâmpago. Mas significa que **7 produtos estão ocupando espaço na lista sem produzir.** Vale testar na próxima live:

- **4 produtos no lugar de 8**, com o herói fixado e 3 de apoio em faixas de preço diferentes (uma entrada mais barata, uma intermediária, uma mais cara).
- A lista enxuta reduz a paralisia de escolha e concentra o estoque de atenção.

---

## 6. Prioridade para a próxima live

1. **Loop de 60–90 segundos.** Única mudança realmente estrutural. Sem custo.
2. **Bloco de recuperação de carrinho a cada ~5 minutos** (não 15), usando o número real do console em voz alta: *"tem 295 pessoas com esse vestido no carrinho agora"* — é prova social e urgência ao mesmo tempo, e é verdade.
3. **Tamanho dito em todo ciclo.** É a objeção nº 1 e a que mais trava o carrinho na moda feminina.
4. **Enxugar para 4 produtos.**
5. Fundo (critério "Fundo criativo", reprovado no painel) — o Sérgio disse que resolve.

### O que medir para saber se funcionou

A métrica de sucesso **não é GMV** (ele oscila com o tráfego que o TikTok entrega). É:

- **CTOR** (itens vendidos ÷ cliques) — hoje 1,4%
- **Carrinho → compra** — hoje 11,9%
- **Duração média de visualização** — hoje 14s

Se o loop curto funcionar, a duração média sobe antes de tudo. É o indicador antecedente.

---

## 7. Observação sobre a data dos dados

Estes prints são de **14/09/2026**. Vale confirmar se os números atuais ainda são esses antes de agir sobre eles como retrato do presente — três meses de operação mudam bastante coisa. O diagnóstico do funil (loop curto, carrinho, tamanho) é estrutural e não expira, mas as taxas precisam ser relidas no painel atual.
