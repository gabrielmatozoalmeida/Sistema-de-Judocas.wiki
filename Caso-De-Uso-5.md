# Caso de Uso E5 - Buscar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhum Professor com os dados informados |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                |
|---------------------------|----------------------------|---------------------------------------|
| **Dados Fornecidos válidos ?**    | Sim                   | Sim                      |
| **Professor foi cadastrado ?**    | Sim                   | Não
| **Ação a ser executada**          | Retorna lista de possíveis professores | Informa que nenhum professor foi encontrado |
