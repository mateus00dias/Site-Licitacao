# SDG MG — Controle de Licitações

Sistema de gestão de orçamentos e processos licitatórios do SDG de Minas Gerais.

## Funcionalidades

- ✅ Cadastro com ID de orçamento, **consultor**, escola, data
- ✅ Múltiplos produtos por licitação (nome, link, valor unitário, quantidade)
- ✅ Cálculo automático do valor final
- ✅ **Situação**: Aberto / Em Processo / Finalizado
- ✅ **Status**: Em Processo / Aceito / Recusado
- ✅ **Painel de filtros**: por situação, status e faixa de datas
- ✅ Contador de filtros ativos
- ✅ Cards de estatísticas dinâmicos
- ✅ Modal de detalhe de produtos
- ✅ Avatar colorido por consultor

## Campos por Registro

| Campo          | Descrição                                      |
|----------------|------------------------------------------------|
| ID Orçamento   | Identificador no SDG                           |
| Consultor      | Nome de quem realizou a cotação                |
| Escola         | Nome da escola                                 |
| Produtos       | Lista: nome, link, valor unitário, quantidade  |
| Situação       | Aberto / Em Processo / Finalizado              |
| Status         | Em Processo / Aceito / Recusado                |
| Data           | Data do orçamento                              |
| Valor Final    | Calculado automaticamente ou manual            |
| Observações    | Notas livres                                   |

## Tabela: `licitacoes` → `tables/licitacoes`

## Próximos Passos

- Exportação CSV/Excel
- Filtro por consultor
- Histórico de alterações
