# Caso de Uso E3 – Atualizar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Aluno|
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                  |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Condição**                                  | **Regra 1**                                   | **Regra 2**                        | **Regra 3**                         | **Regra 4**                          |
|----------------------------------------------|-----------------------------------------------|-------------------------------------|--------------------------------------|---------------------------------------|
| **Sabe o número de registro do Aluno?** | Sim                                           | Não                                 | Sim                                  | Sim                                   |
| **Dados são válidos?**  | Sim                                           | N/A                                 | Não                                  | Sim                                   |
| **Os campos obrigatórios estão preenchidos?**   | Sim                                           | N/A                                 | N/A                                  | Não                                   |
| **Ação a ser executada**                                      | Exibe os dados do Aluno a ser atualizado| Solicitar busca de Aluno pelo Secretário | Informar dados inválidos e solicitar correção | Solicitar preenchimento obrigatório  |

## Teste dos cenários
## Cenário 1
![image](https://github.com/user-attachments/assets/3b1371cf-dcbb-40d2-8a8c-940c7c3afa3f)
Como previsto, após modificar algum dado do aluno, o mesmo foi atualizado

## Cenário 2
![image](https://github.com/user-attachments/assets/08d71c50-cf12-4e0b-a43f-883192e53e79)
Conforme esperado, o sistema foi capaz de encontrar o aluno e exibir ele apenas com o nome.

## Cenário 3
![image](https://github.com/user-attachments/assets/3f1267e6-11cc-4a35-93e0-c1d887d37091)
Neste caso, foi coloca letra ao invés de numeros no campo do CPF, e o sistema deixou a atualização ocorrer, indicando um erro em relação a documentação do Caso de Uso.

## Cenário 4
![image](https://github.com/user-attachments/assets/8247e1f8-545d-42cd-aa9d-f4c9a0142cda)
Neste teste, dados obrigatório dos campos de preenchimento da tela de atualizar um aluno foram deixados em branco, e após clicar no "Atualizar", o sistema atualiza normalmente indicando um erro em relação a documentação do Caso de Uso.