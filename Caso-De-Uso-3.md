# Caso de Uso E3 – Atualizar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Aluno |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                  |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Condição**                                  | **Regra 1**                                   | **Regra 2**                        | **Regra 3**                         | **Regra 4**                          |
|----------------------------------------------|-----------------------------------------------|-------------------------------------|--------------------------------------|---------------------------------------|
| **Secretário sabe o número de registro do Aluno?** | Sim                                           | Não                                 | Sim                                  | Sim                                   |
| **Dados fornecidos pelo Secretário são válidos?**  | Sim                                           | N/A                                 | Não                                  | Sim                                   |
| **Campos obrigatórios estão preenchidos?**   | Sim                                           | N/A                                 | N/A                                  | Não                                   |
| **Ação**                                      | Exibir dados do Aluno e prosseguir com a atualização | Solicitar busca de Aluno pelo Secretário | Informar dados inválidos e solicitar correção | Solicitar preenchimento obrigatório  |
