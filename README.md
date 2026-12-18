# Simulador da Reforma Tributária — CBS e IBS

Site leve, em pt-BR, para simular quanto de CBS + IBS incide num produto de loja em **2026 (ano-teste)** e na **simulação de 2027**.

Feito por Eduardo Silva de Siqueira, Ouricuri/PE, em 18/12/2026.

## Como o cálculo é feito (de verdade)

Este site **não chama a API oficial da Receita Federal** a cada cálculo. Ele aplica, no navegador do visitante, as alíquotas e reduções oficiais conferidas executando de verdade a [Calculadora de Tributos da Receita Federal](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular) (código aberto, licença MIT, Portaria Cotec nº 342/2026) em 18/12/2026, com chamadas reais guardadas como evidência.

- **2026 — alíquotas oficiais cadastradas na calculadora:** CBS 0,9% + IBS estadual 0,1% + IBS municipal 0%.
- **2027 — simulação** com as alíquotas anunciadas até dezembro de 2026: CBS 10,4% + IBS estadual 0,05% + IBS municipal 0,05%. A própria API oficial marca esse resultado como `CALCULO_SIMULADO`. Muda se a alíquota de referência mudar.
- Categorias: tributação integral, redução de 60% da alíquota e cesta básica com alíquota zero (redução de 100%).
- Arredondamento por componente, como na resposta da API oficial.

Validação contra as chamadas reais à API oficial (18/12/2026):

| Produto | Base | 2026 | 2027 (simulado) |
|---|---:|---:|---:|
| Cimento 50 kg (integral) | R$ 38,00 | R$ 0,38 | R$ 3,99 |
| Geladeira frost free (integral) | R$ 2.499,00 | R$ 24,99 | R$ 262,40 |
| Arroz polido 5 kg (cesta básica) | R$ 25,00 | R$ 0,00 | R$ 0,00 |

## O que fica fora

Regimes especiais, Imposto Seletivo, monofásicos, créditos presumidos, Simples Nacional e a classificação definitiva de cada produto (NCM, CST, cClassTrib). Isso é decisão da empresa com o contador habilitado.

## Ressalva

**Isto é uma simulação, não é consultoria tributária nem planejamento fiscal.** Nenhum número aqui garante economia ou imposto futuro. A decisão sobre regime, classificação, preço e recolhimento é da empresa com o seu contador.

## Rodar localmente

É um único arquivo `index.html`, sem dependências. Abra no navegador ou sirva a pasta com qualquer servidor estático.

## Fontes

- LC 214/2025
- Portaria Cotec nº 342/2026
- github.com/ReceitaFederal/calculadora-rtc-regime-regular (licença MIT)
