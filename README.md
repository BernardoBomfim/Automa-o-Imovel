# Automação Imóvel

Ferramenta pessoal para achar o apartamento em Presidente Prudente (SP): junta anúncios de várias fontes, mostra em cartões (aceitar / rejeitar) e aprende o perfil com as escolhas.

Roteiro completo (fases 0 a 8): https://claude.ai/artifact/GrxZD1SXBgTFzQbLfXTQNY

## Estrutura

| Pasta | O que tem |
|---|---|
| `perfil/perfil.md` | O perfil do apartamento em texto: obrigatórios, pesos, respostas e histórico de mudanças. É o "contexto" que evolui. |
| `perfil/perfil.json` | Os mesmos pesos em formato que o código lê. |
| `dados/swipes_iniciais.csv` | Imóveis já avaliados na busca manual (nov/2026), usados como primeiras decisões do modelo. |
| `docs/fase1_diagnostico.md` | Resultado da Fase 1: o que cada fonte entrega. |

## Regras do projeto

- Nunca descartar dado em silêncio: todo imóvel filtrado fica registrado com o motivo.
- Obrigatórios só mudam com aprovação do Bernardo; os swipes só ajustam pesos.
- Sem dados pessoais de corretores; fotos só por link para o anúncio original.
- Cada fase é aprovada antes da próxima.
