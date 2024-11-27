# Caso de Uso E7 - Adicionar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 5.a - Dados inválidos foram fornecidos                    |
| **Cenário 3** | Fluxo principal   | 5.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Cenário**               | **1**                      | **2**                                | **3**                            |
|---------------------------|----------------------------|---------------------------------------|----------------------------------|
| **Dados da Entidade**     | Válidos                   | Inválidos                            | Incompletos                      |
| **Pós-condição**          | Conclui o cadastro da entidade | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
