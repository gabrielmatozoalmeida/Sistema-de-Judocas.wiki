# Caso de Uso E8 - Buscar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhuma Entidade com os dados informados |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                |
|---------------------------|----------------------------|---------------------------------------|
| **Dados da Entidade são válidos ?**     | Sim                  | Sim                      |
| **Entidade foi cadastrada ?**          | Sim                           | Não
| **Ação a ser execultada**          | Retorna lista de possíveis entidades | Informa que nenhuma entidade foi encontrada |
