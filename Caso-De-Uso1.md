# Caso de Uso E1 - Adicionar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 6a. - Dados inválidos foram fornecidos                  |
| **Cenário 3** | Fluxo principal   | 6b. - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Cenário**          | **1**                                     | **2**                                                               | **3**                                                                |
|-----------------------|-------------------------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------|
| **Dados do Aluno**    | Válidos                                  | Inválidos                                                          | Incompletos                                                         |
| **Pós-condição**      | O sistema emite a carteira de filiado    | O Sistema informa que dados inválidos foram fornecidos e solicita correção. | O Sistema informa que dados obrigatórios não foram fornecidos e solicita inserção. |
