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

