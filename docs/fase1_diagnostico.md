# Fase 1 — Diagnóstico das fontes (em andamento)

Atualizado em 10/12/2026.

| Fonte | Método | Situação | O que já se sabe |
|---|---|---|---|
| Imovelweb | e-mail no Gmail | **Já chega** (`meusanuncios@imovelweb.com.br`, quase diário) | São recomendações pelo "último anúncio visto", não uma busca salva com filtros. Cada e-mail traz 8 imóveis com: tipo, preço, condomínio, bairro, código, imobiliária, m², quartos, banheiros, vagas e link. Dá para ler automaticamente. |
| ZAP / VivaReal | e-mail (alerta de busca salva) | A criar | Nenhum alerta encontrado no Gmail. |
| OLX | e-mail (alerta de busca salva) | A criar | Os e-mails da OLX no Gmail são de compra e venda pessoal, não de imóveis. |
| Nestoria / Mitula | e-mail | A criar | — |
| Chaves na Mão | acesso automático (MCP público) | **Bloqueado no ambiente** | A rede deste ambiente não libera `www.chavesnamao.com.br`. Precisa liberar o domínio nas configurações do projeto para testar. |
| Imobiliárias locais | feed XML | Fora do escopo | Decisão do Bernardo: não pedir feed às imobiliárias. |

## Próximos passos da Fase 1
1. Criar os alertas de busca salva com os filtros do perfil (apartamento, venda, Presidente Prudente, 2 quartos, até R$ 400 mil).
2. Liberar o domínio do Chaves na Mão e medir quantos apês ele devolve.
3. Juntar 1–2 semanas de e-mails e medir: quantos imóveis únicos por fonte, quais campos vêm, quantos se repetem entre fontes.
