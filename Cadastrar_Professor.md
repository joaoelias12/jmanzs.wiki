
# CADASTRAR PROFESSOR

### NOME 
{CADASTRAR PROFESSOR}
### DESCRIÇÃO
{Adiciona um novo professor através do cadastramento no sistema}

### ATORES
1. {Secretária} 


## PRÉ- CONDIÇÕES
1. {Cadastro de turma}

### FLUXO PRINCIPAL
1. {Sistema exibe em tela alguns campos a serem preenchidos}
2. {Sistema exibe em tela lista de professores já adicionados}
3. {Sistema exibe botão de opção INCLUIR}
4. {Usuário preenche todos os campos disponíveis} 
5. {Usuário clica no botão ADICIONAR PROFESSOR} 
6. {Sistema exibe em tela: PROFESSOR ADICIONADO} 

### FLUXOS ALTERNATIVOS
**(Professor duplicado)
1. {Sistema valida de acordo com as regras}
2. {Sistema exibe em tela: PROFESSOR JÁ CADASTRADO}


### ESTRUTURA DE DADOS
**(PROFESSOR)
1. {NOME}
2. {DISCIPLINA FORMADA}
3. {CPF}
4. {RG}
5. {CEP} 

### REGRAS DE NEGÓCIO
**(RN1)** {Professor duplicado}
  - Sistema não permite dois professores iguais no sistema.
