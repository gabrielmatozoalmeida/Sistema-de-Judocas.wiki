| **Campo**                    | **Descrição**                                                                                                                                         |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome do Caso de Uso**       | E1 - Adicionar Aluno                                                                                                                                  |
| **Descrição**                 | Registra os dados de um aluno no sistema.                                                                                                            |
| **Ator(es)**                  | **Primário:** Secretário<br>**Secundário:** Aluno, Professor                                                                                          |
| **Prioridade**                | Alta                                                                                                                                                 |
| **Risco**                     | Baixo                                                                                                                                                |
| **Precondições / Suposições** | 1. O Secretário está com o sistema iniciado na tela principal.<br>2. A taxa de filiação já foi paga.                                                 |
| **Trigger**                   | O Aluno ou Professor solicita ao Secretário a filiação de um aluno na Federação.                                                                     |
| **Fluxo de Eventos Principal**| 1. O Aluno ou Professor solicita a filiação de um aluno.<br>2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema.<br>3. O Sistema exibe a tela de cadastro de alunos.<br>4. O Aluno ou Professor fornece os dados do aluno.<br>5. O Secretário insere os dados no sistema.<br>6. O Secretário seleciona a opção “Confirmar Cadastro”.<br>7. O Sistema confirma a filiação e fornece o número de filiado. |
| **Fluxo Alternativo**         | **6.a Dados inválidos foram fornecidos:**<br>1. O Sistema informa que os dados são inválidos e solicita correção.<br>2. Retorna ao passo 3.<br>**6.b Dados obrigatórios não foram fornecidos:**<br>1. O Sistema informa que dados obrigatórios não foram preenchidos e solicita que sejam fornecidos.<br>2. Retorna ao passo 3.                                              |
| **Pós-condições**             | O Sistema emite a carteira de filiado.                                                                                                               |
| **Requisitos Não-Funcionais** | **E1-1:** Usabilidade<br>**E1-2:** Confiabilidade                                                                                                    |




| **Campo**                    | **Descrição**                                                                                                                                         |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Nome do Caso de Uso**       | E2 - Buscar Aluno                                                                                                                                     |
| **Descrição**                 | Pesquisa por alunos cadastrados no sistema.                                                                                                          |
| **Ator(es)**                  | **Primário:** Secretário                                                                                                                              |
| **Prioridade**                | Alta                                                                                                                                                 |
| **Risco**                     | Baixo                                                                                                                                                |
| **Precondições / Suposições** | 1. Já existem alunos cadastrados no sistema.  
                                 2. O Secretário já sabe qual aluno deseja buscar e alguns dados sobre ele.  
                                 3. O Secretário está com o sistema iniciado na tela principal. |
| **Trigger**                   | O Secretário necessita dos dados de um aluno para consulta ou atualização.                                                                           |
| **Fluxo de Eventos Principal**| 1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema.  
                                 2. O Sistema exibe a tela de busca de alunos.  
                                 3. O Secretário fornece ao sistema os dados conhecidos sobre o aluno.  
                                 4. O Secretário seleciona a opção “Buscar”.  
                                 5. De acordo com os dados fornecidos, o sistema retorna uma lista de possíveis alunos. |
| **Fluxo Alternativo**         | **4.a Nenhum aluno foi encontrado com os dados informados:**  
                                 1. O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos.  
                                 2. Retorna para o passo 2. |
| **Pós-condições**             | Os dados do aluno buscado ficam disponíveis para consulta ou atualização.                                                                            |
| **Requisitos Não-Funcionais** | **E1-1:** Performance                                                                                                                               |
