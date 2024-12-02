# Caso de Uso E6 – Atualizar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Professor |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**                     | **Regra 1**                      | **Regra 2**                                | **Regra 3**                           | **Regra 4**                            |
|---------------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Secretário sabe o Nº de Registro do Professor ?** | Sim                 | Não                         | Sim                        | Sim                         |
| **Dados do Professor são válidos ?**          | Sim                   | N/A                               | Não                       | Sim                      |
|**Campos obrigatórios preenchidos ?**          |Sim                        | N/A                                  | N/A                             | Não                              |
| **Ação a ser executada**                | Atualiza os dados do professor | Lista de professores de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |


## Teste de Cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/fca2b304-8cf9-4214-9b0c-3705043cb2af)
Conforme era esperado, o sistema atualizou as informações do professor após preencher todos os campos obrigatórios.

## Cenário 2
![image](https://github.com/user-attachments/assets/7da9f2af-9fbb-4d76-b9bf-4b02e0528b09)
Conforme esperado, o sistema foi capaz de encontrar o professor buscado e exibir ele apenas com o nome.

## Cenário 3
![image](https://github.com/user-attachments/assets/dabe3a05-ad73-419f-82d4-3426d1d77115)
Ao inserir letras no campo de CPF ao tentar atualizar um Professor e pressionar o botão "Atualizar", o sistema informou que a atualização foi realizada com sucesso, evidenciando uma inconsistência em relação à documentação do Caso de Uso.

## Cenário 4
![image](https://github.com/user-attachments/assets/a9895145-9385-4ec1-a504-6c1ed0810be4)
Durante o teste, os campos obrigatórios da tela de atualização de um Professor foram deixados em branco. Ao pressionar o botão "Atualizar", o sistema informou que a atualização foi realizada com sucesso, indicando uma inconsistência em relação à documentação do Caso de Uso.