# Caso de Uso E9 - Atualizar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro da Entidade |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Cenário**               | **1**                      | **2**                                | **3**                           | **4**                            |
|---------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Secretario é informado do número de registro da Entidade ?**    | Indicado                  | Não indicado                         | Indicado                        | Indicado                         |
| **Os dados são validos ?**     | Válidos                   | Não informados                       | Inválidos                       | Incompletos                      |
| **Os campos obrigatorios foram preenchidos ?**             | Sim                               | N/A                           | N/A                    |Não              |
| **Pós-condição**          | Atualiza os dados da entidade | Lista de entidades de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
