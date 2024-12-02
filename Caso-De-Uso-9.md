# Caso de Uso E9 - Atualizar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro da Entidade |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                | **Regra 3**                           | **Regra 4**                            |
|---------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Secretário é informado do número de registro da Entidade ?**    | Sim                  | Não                         | Sim                       | Sim                         |
| **Os dados são válidos ?**     | Sim                  | N/A                       | Não                       | Sim                      |
| **Os campos obrigatórios foram preenchidos ?**             | Sim                               | N/A                           | N/A                    |Não              |
| **Ação a ser execultada**          | Atualiza os dados da entidade | Lista de entidades de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
