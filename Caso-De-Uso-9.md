# Caso de Uso E9 - Atualizar Entidade

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro da Entidade |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**               | **Regra 1**                      | **Regra 2**                                | **Regra 3**                           | **Regra 4**                            |
|---------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Secretário é informado do número de registro da Entidade ?**    | Sim                  | Não                         | Sim                       | Sim                         |
| **Os dados são válidos ?**     | Sim                  | N/A                       | Não                       | Sim                      |
| **Os campos obrigatórios foram preenchidos ?**             | Sim                               | N/A                           | N/A                    |Não              |
| **Ação a ser executada**          | Atualiza os dados da entidade | Lista de entidades de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |

## Teste de Cenário
## Cenário 1
![image](https://github.com/user-attachments/assets/9acc3eab-68b7-467a-a234-43d9724aa60c)
Como esperado, o sistema atualizou a entidade com sucesso após o preenchimento correto de todos os campos obrigatórios com novos dados válidos. No entanto, não é possível buscar entidades pelo número de registro, apenas pelo nome. Assim, o cenário 1 só pode ser concluído selecionando uma entidade disponível na lista.

## Cenário 2
![image](https://github.com/user-attachments/assets/c06c4580-a7b4-455e-aec1-534727522f9f)
Como esperado, o sistema conseguiu localizar a entidade buscada pelo secretário e exibi-la utilizando apenas o nome.

## Cenário 3
![image](https://github.com/user-attachments/assets/7f0b094d-ef38-4b40-81a6-75f1b08364f1)
Durante o teste, foram inseridas letras no campo de CNPJ ao tentar atualizar uma entidade. Após pressionar o botão "Atualizar", o sistema informou que a entidade foi atualizada com sucesso, evidenciando uma inconsistência em relação à documentação do Caso de Uso.

## Cenário 4
![image](https://github.com/user-attachments/assets/3d83632a-ddaf-4bae-b1ca-067f1d69937c)
Durante o teste, os campos obrigatórios da tela de atualização de uma entidade foram deixados em branco. Ao pressionar o botão "Atualizar", o sistema informou que a entidade foi atualizada com sucesso, evidenciando uma inconsistência em relação à documentação do Caso de Uso.