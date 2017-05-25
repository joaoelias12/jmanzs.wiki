# ENTURMAR ALUNO

### NOME
{ENTURMAR ALUNO}

### DESCRIÇÃO
{Enturma o aluno dentro de uma turma através do sistema}

### ATORES
1. {Secretária} 


### PRÉ-CONDIÇÕES
1. [Cadastro aluno](Cadastrar_aluno)
2. [Cadastro turma](Cadastrar_de_turma)

### FLUXO PRINCIPAL
1. {O usuário acessa a tela de enturmação}
2. {O sistema exibe em tela as turmas já cadastradas}
3. {Usuário seleciona a opção "Enturmar Aluno"}
4. {Sistema exibe em tela a janela de cadastro alunos}
5. {Sistema mostra todos os alunos cadastrados}
6. {Usuário seleciona qual aluno deseja enturmar}
7. {Sistema adiciona o aluno na turma desejada de acordo com as regras RN's}
8. {Sistema atualiza o total de alunos}

### FLUXOS ALTERNATIVOS
**{Limite máximo de alunos ultrapassados)**
1. {Sistema valida regra de negócio RN2}
2. {Sistema exibe mensagem em tela "Limite de alunos ultrapassado, processo cancelado}


### ESTRUTURA DE DADOS
**{Estrutura 1}**
1. {ALUNO}
2. {TURMA}
3. {TURNO}
4. {DISCIPLINA}
5. {ANO LETIVO}

### REGRAS DE NEGÓCIO
**(RN1)** (Validar limite máximo de alunos)
- Sistema não permite adicionar mais alunos caso o limite seja ultrapassado. 