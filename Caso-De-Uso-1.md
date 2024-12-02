# Caso de Uso E1 - Adicionar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 6a. - Dados inválidos foram fornecidos                  |
| **Cenário 3** | Fluxo principal   | 6b. - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Condição**                     | **Regra 1**              | **Regra 2**                 | **Regra 3**                       |
|----------------------------------|--------------------------|-----------------------------|------------------------------------|
| **Os dados do aluno são validos ?**      | Sim                      | Não                         | Sim                                |
| **Os campos obrigatorios foram preenchidos ?** | Sim                      | Sim                         | Não                                |
| **Ação**                         | Cadastro com sucesso     | Solicitar correção de dados | Solicitar que os campos sejam preenchidos |
