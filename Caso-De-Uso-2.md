# Caso de Uso E2 - Buscar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhum Aluno com os dados informados |

## Tabela de Decisão

| **Condição**                     | **Regra 1**              | **Regra 2**                 |
|----------------------------------|--------------------------|-----------------------------|
| **Os dados são válidos ?**      | Sim                      | Não                         |
| **O aluno foi cadastrado ?** | Sim                      | Sim                         | 
| **Ação a ser executada**                         | Retorna lista de alunos     | O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos |


## Teste dos Cenários
## Cenário 1
