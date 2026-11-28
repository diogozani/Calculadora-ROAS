# Calculadora de Preço com ROAS

Single-page web calculator that answers a practical e-commerce question: **how much do I need to raise my product price to absorb the ad cost, given my target ROAS?**

Built for daily use at an auto parts store running Google Ads and marketplace campaigns.

## How it works

- Enter your target **ROAS (%)** — the field "Porcentagem gasta por venda" auto-fills with the equivalent ad spend per sale (and vice versa: the two fields convert in both directions).
- Enter the current product price.
- The calculator returns the new price that keeps your margin intact after paying for ads:

```
new price = price / (1 - (100 / (ROAS + 100)))
```

Example: with a ROAS of 500% (ads take 16.67% of revenue), a product sold at R$ 500 needs to be repriced to R$ 600.

## Stack

Plain HTML, CSS and JavaScript — no dependencies, no build. Open `index.html` in a browser and use it.

---

*Ferramenta interna da operação de e-commerce: calcula o novo preço de venda necessário para absorver o custo de anúncios dado um ROAS alvo.*
