# Caso de Uso E7 - Adicionar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 5.a - Dados inválidos foram fornecidos                    |
| **Cenário 3** | Fluxo principal   | 5.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                | **Regra 3**                            |
|---------------------------|----------------------------|---------------------------------------|----------------------------------|
| **São validos os dados da Entidade ?**     | Sim                   | Não                            | Sim                     |
| **Os campos obrigatorios foram preenchidos ?**      | Sim                            | Sim                     | Não
| **Pós-condição**          | Conclui o cadastro da entidade | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
