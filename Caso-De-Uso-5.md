# Caso de Uso E5 - Buscar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhum Professor com os dados informados |

## Tabela de Decisão

| **Cenário**               | **1**                      | **2**                                |
|---------------------------|----------------------------|---------------------------------------|
| **Dados do Professor**    | Válidos                   | Não encontrados                      |
| **Pós-condição**          | Retorna lista de possíveis professores | Informa que nenhum professor foi encontrado |
