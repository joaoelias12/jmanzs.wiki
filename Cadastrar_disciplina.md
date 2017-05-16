# CADASTRAR DISCIPLINA 

### NOME
{CADASTRAR DISCIPLINA}

### DESCRIÇÃO
{Adiciona uma disciplina em um curso}

### ATORES
1. {Secretária} 


### PRÉ-CONDIÇÕES
1. {Professor cadastrado}

### FLUXO PRINCIPAL
1. {Sistema exibe em tela informações a serem preenchidas}
2. {Sistema exibe disciplinas já cadastradas}
3. {Usuário seleciona a opção INCLUIR}
4. {Sistema exibe tela de cadastro de disciplina com vários campos}
5. {Usuário preenche os campos e clica em ADICIONAR DISCIPLINA}
6. {Sistema valida informações com as regras}
7. {Sistema exibe em tela: 'Disciplina adicionada com sucesso!'}

### FLUXOS ALTERNATIVOS
**{Disciplina duplicada)**
1. {Sistema valida de acordo com as regras}
2. {Sistema exibe em tela: "Disciplina já adicionada"}


### ESTRUTURA DE DADOS
**{DISCIPLINA}**
1. {NOME DA DISCIPLINA}
2. {NOME DO PROFESSOR}
3. {CARGA HORÁRIA DA DISCIPLINA}

### REGRAS DE NEGÓCIO
**(RN1)** {Validar disciplina duplicada}
   - Sistema não permite disciplinas iguais no curso 