# TRANSFERIR ALUNO 

### NOME
{TRANSFERIR ALUNO}

### DESCRIÇÃO
{Realiza a transferência do aluno de uma turma para a outra pelo sistema.}

### ATORES
1. {Secretária} 
2. {Administrador}

### PRÉ-CONDIÇÕES
1. [Cadastro aluno](Cadastrar_aluno)
2. [Cadastro turma](Cadastro-de-turma)

### FLUXO PRINCIPAL
1. {Usuário seleciona a opção transferir aluno}
2. {Sistema exibe tela com lista de turmas disponíveis}
3. {Sistema exibe um campo com um protocolo para autenticação da transferência}
4. {Usuário exibe um campo de busca para aluno}
5. {Usuário seleciona o aluno}
6. {Usuário preenche o campo do protocolo}
7. {Usuário seleciona a turma conforme ordenado pelo protocolo}
8. {Sistema aplica a transferência de acordo com as regras de negócio}
9. {Sistema exibe a mensagem em tela: "Aluno "Fulano" foi transferido para turma selecionada"}

### FLUXOS ALTERNATIVOS
**{Turma excedida com o limite de alunos)**
1. {Sistema valida a regra de negócio RN1}
2. {Sistema exibe em tela: Turma com limite de alunos excedido!}


**{Protocolo incorreto}**
1. {Sistema valida a regra de negócio RN2}
2. {Sistema exibe em tela: Não é possível realizar a transferência do aluno, protocolo incorreto!}
 

### ESTRUTURA DE DADOS
**{Estrutura 1}**
1. {Protocolo}
2. {Turma}
3. {Aluno}

### REGRAS DE NEGÓCIO
**(RN1)** {Validar limite máximo de alunos)
- Sistema não permite transferir aluno em uma turma cujo o limite tenha sido alcançado

**(RN2)** {Validar protocolo}
- Sistema não permite transferir aluno se o protocolo estiver incorreto 