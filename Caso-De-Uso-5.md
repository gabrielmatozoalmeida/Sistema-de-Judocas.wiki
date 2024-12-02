# Caso de Uso E5 - Buscar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhum Professor com os dados informados |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                |
|---------------------------|----------------------------|---------------------------------------|
| **Dados Fornecidos válidos ?**    | Sim                   | Sim                      |
| **Professor foi cadastrado ?**    | Sim                   | Não
| **Ação a ser executada**          | Retorna lista de possíveis professores | Informa que nenhum professor foi encontrado |


## Teste de Cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/bd349ef7-6bf5-4b55-b75d-3353574fe2a2)
Conforme era esperado, o professor foi encontrado após a pesquisa feita

## Cenário 2
![image](https://github.com/user-attachments/assets/58f49837-e66f-446d-9afc-8573d83405df)
O sistema não informou nenhum resultado, indo contra a espcificação do Caso de Uso.