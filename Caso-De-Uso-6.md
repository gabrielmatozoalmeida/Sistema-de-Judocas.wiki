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
![image](https://github.com/user-attachments/assets/f29cdebb-7e69-41d8-8d0d-9ef064b73395)
Conforme era esperado, o sistema atualizou as informações do professor após preencher todos os campos obrigatórios.

## Cenário 2
![image](https://github.com/user-attachments/assets/58f49837-e66f-446d-9afc-8573d83405df)
O sistema não informou nenhum resultado, indo contra a espcificação do Caso de Uso.

## Cenário 3
![image](https://github.com/user-attachments/assets/58f49837-e66f-446d-9afc-8573d83405df)
O sistema não informou nenhum resultado, indo contra a espcificação do Caso de Uso.

## Cenário 4
![image](https://github.com/user-attachments/assets/58f49837-e66f-446d-9afc-8573d83405df)
O sistema não informou nenhum resultado, indo contra a espcificação do Caso de Uso.