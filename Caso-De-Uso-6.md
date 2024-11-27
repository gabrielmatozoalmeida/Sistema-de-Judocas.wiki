# Caso de Uso E6 – Atualizar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Professor |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Cenário**                     | **1**                      | **2**                                | **3**                           | **4**                            |
|---------------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Nº de Registro do Professor** | Indicado                  | Não indicado                         | Indicado                        | Indicado                         |
| **Dados do Professor**          | Válidos                   | Válido                               | Inválidos                       | Incompletos                      |
| **Pós-condição**                | Atualiza os dados do professor | Lista de professores de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
