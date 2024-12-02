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
| **São válidos os dados da Entidade ?**     | Sim                   | Não                            | Sim                     |
| **Os campos obrigatórios foram preenchidos ?**      | Sim                            | Sim                     | Não
| **Ação a ser executada**          | Conclui o cadastro da entidade | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |


## Teste de Cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/b1602024-16ae-415a-ab58-44ffe2d612fe)
Como esperado, o sistema realizou o cadastro da entidade com sucesso após o preenchimento correto de todos os campos obrigatórios com dados válidos.

## Cenário 2
![image](https://github.com/user-attachments/assets/560386b2-7502-45f8-bfd9-134d966f142d)
Durante o teste, foram inseridas letras nos campos de CNPJ e telefone ao tentar cadastrar uma entidade. Ao pressionar o botão "Cadastrar", o sistema informou que o cadastro foi realizado com sucesso, evidenciando uma inconsistência em relação à documentação do Caso de Uso.

## Cenário 3
![image](https://github.com/user-attachments/assets/6a5da652-fed9-4844-b900-6368718ed44b)
Durante o teste, os campos obrigatórios da tela de cadastro de uma entidade foram deixados em branco. Ao pressionar o botão "Cadastrar", o sistema informou que o cadastro foi realizado com sucesso, evidenciando uma inconsistência em relação à documentação do Caso de Uso.