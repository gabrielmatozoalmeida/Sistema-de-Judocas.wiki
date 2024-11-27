# Caso de Uso E3 – Atualizar Aluno

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                    |
|--------------|--------------------|---------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                       |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Aluno |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                  |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos           |

## Tabela de Decisão

| **Cenário**                | **1**                   | **2**                              | **3**                           | **4**                            |
|----------------------------|-------------------------|-------------------------------------|---------------------------------|----------------------------------|
| **Nº de Registro do Aluno** | Indicado               | Não Indicado                       | Indicado                        | Indicado                         |
| **Dados do Aluno**          | Válidos                | Válido                             | Inválidos                       | Incompleto                       |
| **Pós-condição**            | Atualiza os dados do aluno | Lista de alunos de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
