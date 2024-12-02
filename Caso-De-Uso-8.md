# Caso de Uso E8 - Buscar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.a - O Sistema não encontrou nenhuma Entidade com os dados informados |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                |
|---------------------------|----------------------------|---------------------------------------|
| **Dados da Entidade são válidos ?**     | Sim                  | Sim                      |
| **Entidade foi cadastrada ?**          | Sim                           | Não
| **Ação a ser executada**          | Retorna lista de possíveis entidades | Informa que nenhuma entidade foi encontrada |

## Teste de Cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/c667825a-5b87-4571-924b-88710130eb7b)
Como esperado, o sistema realizou a busca da entidade com sucesso após o preenchimento correto de todos os campos obrigatórios com dados válidos.

## Cenário 2
![image](https://github.com/user-attachments/assets/3d9a0137-3a33-4912-a701-f20ef309f5b6)
Durante o teste, foram inseridos dados inexistentes no banco de dados, mas o sistema não informou que nenhum resultado foi encontrado, contrariando a especificação do Caso de Uso.
