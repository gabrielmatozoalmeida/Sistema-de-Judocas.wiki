# Caso de Uso E3 – Atualizar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Aluno |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                  |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Condição**                     | **Regra 1**              | **Regra 2**                 | **Regra 3**                       |**Regra 4**    |
|----------------------------------|--------------------------|-----------------------------|------------------------------------|
| **Secretário sabe o número de registro do Aluno?**      | Sim                      | Não                         | Sim                                |
| **Os dados fornecidos são validos ?** | Sim                      | Sim                         | Não                                |
| **Os campos obrigatorios estão preenchidos ?** |Sim                      |N/A                      |N/A                      |Não                   |
| **Ação**                         | Cadastro com sucesso     | Solicitar correção de dados | Solicitar que os campos sejam preenchidos |