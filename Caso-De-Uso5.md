# Caso de Uso E5 - Adicionar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 4.4.a - O Sistema não encontra nenhum Professor           |
| **Cenário 3** | Fluxo principal   | 7.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 7.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Cenário**                 | **1**                      | **2**                                | **3**                           | **4**                            |
|-----------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Professor já filiado**    | Sim                        | Não                                  | Sim                             | Sim                              |
| **Dados do Professor**      | Válidos                    | Não Informado                        | Inválidos                       | Incompletos                      |
| **Pós-condição**            | Cadastro concluído         | Sistema informa que não encontrou professor | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
