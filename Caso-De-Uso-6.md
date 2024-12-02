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

O sistema não informou nenhum resultado, indo contra a especificação do Caso de Uso.

## Cenário 3

O sistema não informou nenhum resultado, indo contra a especificação do Caso de Uso.

## Cenário 4

O sistema não informou nenhum resultado, indo contra a especificação do Caso de Uso.