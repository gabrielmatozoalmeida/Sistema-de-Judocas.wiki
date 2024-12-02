# Caso de Uso E4 - Adicionar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.4.a - O Sistema não encontra nenhum Professor           |
| **Cenário 3** | Fluxo principal   | 7.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 7.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**                        | **Regra 1**               | **Regra 2**               | **Regra 3**           | **Regra 4**             | **Regra 5**                   |
|-------------------------------------|---------------------------|---------------------------|-----------------------|-------------------------|-------------------------------|
| **Professor já registrado como Aluno?** | Sim                       | Não                       | Não                   | Não                     | Não                           |
| **Busca retornou resultados?**      | Sim                       | N/A                       | N/A                   | Não                     | N/A                           |
| **Dados do Professor válidos?**     | N/A                       | Não                       | Sim                   | Sim                     | Sim                           |
| **Campos obrigatórios preenchidos?**| N/A                       | Sim                       | Sim                   | Sim                     | Não                           |
| **Ação a ser executada**                            | Associar ao registro existente | Solicitar correção de dados | Inserir novo registro | Solicitar nova busca    | Solicitar preenchimento obrigatório |

## Teste dos Cenários
## Cenário 1
![image](https://github.com/user-attachments/assets/b6da03d0-18d0-4344-8ac1-c20519e6154a)
Não é possível prosseguir com a etapa "4.6", já que não da para selecionar o professor que está procurando para as demais funcionalidades

## Cenário 2
![image](https://github.com/user-attachments/assets/f235f92f-b335-4d83-9cac-0483e7822189)
Neste teste, foi colocado dados nao existentes no banco, e o sistema nao informou nada, indo contra a especificação do caso de uso

## Cenário 3
![image](https://github.com/user-attachments/assets/667f615f-da43-430e-9a0b-b38fbf486f5d)
Neste teste, foram colocados letras no lugar de numeros no RG e CPF, após isso, foi clicado em "Cadastrar" e o professor foi cadastrado, indicando um erro em relação a documentação do Caso de Uso.

## Cenário 4
![image](https://github.com/user-attachments/assets/aac68e74-a4a6-4b4e-8e60-064111ae61b5)
Neste teste, todos os campos obrigatórios não foram preenchidos, e o professor foi cadastrado. Indicando um erro em relação a documentação do Caso de Uso.