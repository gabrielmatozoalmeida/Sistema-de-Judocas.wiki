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
| **Os dados do aluno são válidos ?**      | Sim                      | Não                         | Sim                                |
| **Os campos obrigatórios foram preenchidos ?** | Sim                      | Sim                         | Não                                |
| **Ação a ser executada**                         | Cadastro com sucesso     | Solicitar correção de dados | Solicitar que os campos sejam preenchidos |


## Teste do cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/f0afd223-dd04-4687-a441-0e438d0b4e15)
Após ser inserido corretamente os dados, o sistema efetuou o cadastro

## Cenário 2
![image](https://github.com/user-attachments/assets/c16abf66-6f2b-4dc6-9368-567bedf19677)
Após inserir os dados incorretamente, um erro foi detectado, pois o aluno foi cadastrado