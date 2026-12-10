# Perfil do apartamento (contexto vivo)

Versão: **v1 — 10/12/2026**. Este arquivo é a fonte da verdade do perfil. A cada rodada de swipes, o modelo propõe mudanças na seção "Histórico de evolução"; nada muda nos obrigatórios sem aprovação.

## 1. Obrigatórios (filtro rígido)

Quem não passa vai para a lista **Filtrados**, com o motivo, e pode voltar ao deck manualmente.

| Regra | Valor | Origem |
|---|---|---|
| Tipo | Apartamento | busca de nov/2026 |
| Quartos | exatamente 2 | busca de nov/2026 (3 quartos: pendente, ver seção 5) |
| Portaria | física, citada no anúncio; remota ou "inteligente" não conta | busca de nov/2026 |
| Preço | até R$ 400 mil | busca de nov/2026 |
| Cidade | Presidente Prudente | — |

## 2. Pesos atuais (os seus, da busca de nov/2026)

A régua de 10 pontos que você já usava, convertida em pesos. É o ponto de partida do modelo.

| Critério | Regra para pontuar | Pontos (de 10) | Peso |
|---|---|---|---|
| Parque do Povo | até 1 km | 3 | 30% |
| Max Atacadista (qualquer loja: Eldorado, Guanabara ou Cedral; vale a mais próxima) | até 3 km | 2 | 20% |
| Jardim Bongiovani | até 2 km | 2 | 20% |
| Preço na meta | até R$ 300 mil | 1 | 10% |
| Condomínio | até R$ 500 (acima ou não informado = 0) | 1 | 10% |
| Vaga de garagem | ter | 1 | 10% |
| Escritório Cocal | secundário | 0 | 0% |

**Desempate:** prédio com localização confirmada no Google Maps vence.

**Localização:** só vale o endereço do prédio confirmado no Maps, nunca o pino ou o bairro do anúncio. Enquanto não confirmado, os critérios de distância valem 60% (aproximado por rua: 80%).

### Por que pontuação em faixa, e não "sim/não"

Na régua de 10 pontos, um prédio a 1,01 km do parque perde os 3 pontos inteiros. No app, cada critério vira uma nota contínua de 0 a 1 que cai aos poucos depois do limite (ex.: parque 1,0 até 1 km, 0,5 em 2 km, 0 em 3,5 km). O peso de cada critério continua o seu; só some o "degrau".

## 3. Sinais secundários (peso 0 hoje; o modelo testa se importam)

Começam com peso zero e só ganham peso se os seus swipes mostrarem que fazem diferença: varanda/sacada, área (régua: 64 m²), mobiliado, prédio novo, acesso à rodovia / Cocal, perto da academia Alpha Up, preço/m².

## 4. Como o perfil evolui (fluxo dinâmico)

1. Cada swipe gera uma decisão (aceita, rejeita, favorito) e, se você quiser, um motivo (caro, longe, sem portaria...).
2. A cada 10 swipes, o modelo recalcula os pesos, mas "preso" aos pesos desta seção 2: só se afasta deles quando os seus swipes mostram um padrão claro.
3. O modelo escreve aqui na seção 6 o que mudou e por quê, como **proposta**.
4. Você aprova ou recusa. Aprovado, vira a nova versão do perfil (v2, v3...).
5. Obrigatórios nunca mudam sozinhos: o modelo só sugere ("você recusou 9 de 9 sem varanda; tornar obrigatória?").

## 5. Pendências do perfil

- A régua (R. Cap. Alberto Mendes Júnior, 100) tem **portaria remota**, o que quebra a regra de portaria física. Vale manter a regra como está ou aceitar remota com perda de pontos?
- 3 quartos passam a valer? (há dois 3 quartos bem pontuados: Jd. Bela Daria e Santa Helena)
- Vaga: na régua de 10 pontos ela pontua; na conversa ela aparece como obrigatória. Qual vale?

## 6. Histórico de evolução

| Versão | Data | Mudança | Motivo | Aprovado? |
|---|---|---|---|---|
| v1 | 10/12/2026 | Perfil inicial a partir da busca manual de nov/2026 | — | sim |
