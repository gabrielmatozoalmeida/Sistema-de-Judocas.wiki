# 4. Requisitos Funcionais

## 4.1 Funcionalidades Principais

### 4.1.1 Características Essenciais
- Cadastro de Alunos (Inserção, Atualização, Busca e Deleção)
- Cadastro de Professores (Inserção, Atualização, Busca e Deleção)
- Cadastro de Entidades (Inserção, Atualização, Busca e Deleção)

### 4.1.2 Características de Alto Valor
- Emissão de relatórios de Alunos, Entidades e Professores
- Emissão da Carteira de Filiado
- Relatório de aniversariantes do mês

## 4.2 Atores

| Nome do Ator | Descrição |
|--------------|-----------|
| **Secretário** | Responsável pela utilização direta do sistema, cadastrando aluno, professores, entidades e emitindo carteira de filiados. |
| **Professor**  | Informa seus dados para que o Secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema. |
| **Aluno**      | Informa seus dados para que o Secretário possa cadastrá-lo; Recebe a carteira de filiado gerada pelo sistema. |

### 4.2.1 Ator: Secretário
Esta pessoa é responsável pela utilização direta do sistema, cadastrando alunos, professores, entidades e emitindo carteira de filiados.  
Não é necessário um alto grau de escolaridade, bastando um grau equivalente ao Ensino Médio. No entanto, é preciso familiaridade com o sistema operacional Microsoft Windows e habilidades de digitação. Essa pessoa será treinada para utilizar o sistema.

### 4.2.2 Ator: Professor
Este ator não interage diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.

### 4.2.3 Ator: Aluno
Este ator não interage diretamente com o sistema. É responsável por informar os dados para que o Secretário possa cadastrá-lo no sistema e receber a carteira assim gerada.

## 4.3 Casos de Uso

| Nome do Caso de Uso         | Prioridade | Nº  | Descrição |
|-----------------------------|------------|-----|-----------|
| **Adicionar Aluno**         | Essencial  | 1   | Permite ao Secretário adicionar um novo aluno no sistema. |
| **Atualizar Aluno**         | Essencial  | 2   | Permite ao Secretário atualizar os dados de um aluno. |
| **Apagar Aluno**            | Essencial  | 3   | Permite ao Secretário apagar do sistema o registro de um aluno. |
| **Buscar Aluno**            | Essencial  | 4   | Permite ao Secretário buscar dados de alunos a partir de seu número de registro. |
| **Adicionar Professor**     | Essencial  | 5   | Permite ao Secretário adicionar um novo professor no sistema. |
| **Atualizar Professor**     | Essencial  | 6   | Permite ao Secretário atualizar os dados de um professor. |
| **Apagar Professor**        | Essencial  | 7   | Permite ao Secretário apagar do sistema o registro de um professor. |
| **Buscar Professor**        | Essencial  | 8   | Permite ao Secretário buscar dados de professor a partir de seu número de registro. |
| **Adicionar Entidade**      | Essencial  | 9   | Permite ao Secretário adicionar uma nova entidade no sistema. |
| **Atualizar Entidade**      | Essencial  | 10  | Permite ao Secretário atualizar os dados de uma entidade. |
| **Apagar Entidade**         | Essencial  | 11  | Permite ao Secretário apagar do sistema o registro de uma entidade. |
| **Buscar Entidade**         | Essencial  | 12  | Permite ao Secretário buscar dados de uma entidade a partir de seu CNPJ. |
| **Emitir Relatórios**       | Alto Valor | 13  | Permite emitir relatórios referentes a Alunos, Professores e Entidades. |
| **Emitir Carteira de Filiado** | Alto Valor | 14 | Permite emissão de primeira ou segunda via da carteira de filiado (Professor ou Aluno). |
| **Relatório de Aniversariantes do Mês** | Alto Valor | 15 | Permite a emissão de relatório dos filiados que aniversariam no mês corrente. |

## 4.4 Aplicações

| Nome da Aplicação | Descrição |
|-------------------|-----------|
| **FPIJ-App**      | Aplicação desktop para gerenciar as transações de inserção, edição, busca e deleção de Filiados e Entidades. Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, H13, H14, H15. |

## 4.5 Requisitos detalhados de Casos de Uso

### 4.5.1 FPIJ-App – Requisitos

| Código do Requisito | Descrição |
|---------------------|-----------|
| **E1-1**           | O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Alunos. |
| **E2-1**           | O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Professores. |
| **E3-1**           | O Sistema deve permitir ao Secretário inserir, buscar, editar e deletar Entidades. |
