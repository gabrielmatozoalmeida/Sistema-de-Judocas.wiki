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
![image](https://github.com/user-attachments/assets/0591bfe2-d813-400d-a60f-6c4f985a3eb1)
Após a busca ser efetuada, com os dados corretos, o aluno foi encontrado

## Cenário 2
![image](https://github.com/user-attachments/assets/927ace9b-c2d0-47a6-b5eb-870dc2193268)
Agora foi colocado dados nao existentes no banco de dados, indo contra a especificação dos casos de uso