# Caso de Uso E6 – Atualizar Professor

## Tabela de Cenários

| **Cenários** | **Fluxos**         | **Fluxo Alternativo**                                      |
|--------------|--------------------|-----------------------------------------------------------|
| **Cenário 1** | Fluxo principal   | -                                                         |
| **Cenário 2** | Fluxo principal   | 3.a - O Secretário não sabe o número de registro do Professor |
| **Cenário 3** | Fluxo principal   | 6.a - Dados inválidos foram fornecidos                    |
| **Cenário 4** | Fluxo principal   | 6.b - Dados obrigatórios não foram fornecidos             |

## Tabela de Decisão

| **Condição**                     | **Regra 1**                      | **Regra 2**                                | **Regra 3**                           | **Regra 4**                            |
|---------------------------------|----------------------------|---------------------------------------|---------------------------------|----------------------------------|
| **Secretario sabe o Nº de Registro do Professor ?** | Indicado                  | Não indicado                         | Indicado                        | Indicado                         |
| **Dados do Professor são validos ?**          | Válidos                   | Válido                               | Inválidos                       | Incompletos                      |
|**Campos obrigatorios preenchidos ?**          |Sim                        | N/A                                  | N/A                             | Não                              |
| **Pós-condição**                | Atualiza os dados do professor | Lista de professores de acordo com a busca | Solicita correção dos dados inválidos | Solicita inserção dos dados obrigatórios |
