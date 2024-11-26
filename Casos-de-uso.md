# Caso de Uso: E1 - Adicionar Aluno

## Descrição
Este caso de uso descreve o processo de registro de dados de um aluno no sistema.

## Ator(es)
- **Primário:** Secretário  
- **Secundário:** Aluno, Professor  

## Prioridade
Alta

## Risco
Baixo

## Precondições / Suposições
1. O Secretário está com o sistema iniciado na tela principal.
2. A taxa de filiação já foi paga.

## Trigger
O Aluno ou Professor solicita ao Secretário a filiação de um aluno na Federação.

---

## Fluxo de Eventos Principal
1. O Aluno ou Professor solicita a filiação de um aluno;
2. O Secretário seleciona a opção "Cadastrar Aluno" no sistema;
3. O Sistema exibe a tela de cadastro de alunos;
4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;
5. O Secretário insere os dados do aluno no sistema;
6. O Secretário seleciona a opção "Confirmar Cadastro";
7. O Sistema confirma a filiação do aluno e fornece o número de filiado.

---

## Fluxo Alternativo
### 6.a Dados inválidos foram fornecidos
1. O Sistema informa que dados inválidos foram fornecidos e solicita a correção dos mesmos;
2. Retorna ao passo **3** do fluxo principal.

### 6.b Dados obrigatórios não foram fornecidos
1. O Sistema informa que dados obrigatórios não foram fornecidos e solicita que sejam preenchidos;
2. Retorna ao passo **3** do fluxo principal.

---

## Pós-condições
1. O Sistema emite a carteira de filiado.

---

## Requisitos Não-Funcionais Relacionados
- **E1-1:** Usabilidade  
- **E1-2:** Confiabilidade
