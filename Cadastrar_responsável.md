
### DESCRIÇÃO
{Cadastra um responsável de um aluno no sistema.}

### ATORES
1. {Secretária} 


### PRÉ-CONDIÇÕES
1. {Cadastro do curso}

### FLUXO PRINCIPAL
1. {A secretária abre a janela clicando na opção cadastrar responsável}
2. {O sistema exibe uma tela com vários campos de dados a serem preenchidos}
3. {O usuário preenche os dados referentes ao responsável}
4. {O usuário preenche dados referentes ao aluno}
5. {Usuário clica na opção Cadastrar} 
### FLUXOS ALTERNATIVOS
**{Informações incorretas ou duplicadas)**
1. {Sistema utiliza as regras RN}
2. {Sistema mostra em tela:"RG/CPF/CEP inválido}
3. {Sistema mostra em tela:"CPF já cadastrado}

### ESTRUTURA DE DADOS
**{Estrutura 1}**
1. {NOME RESPONSÁVEL}
2. {NOME ALUNO}
3. {CPF RESPONSÁVEL}
4. {CPF ALUNO}
5. {RG RESPONSÁVEL}
6. {CEP}
7. {MATRÍCULA}

### REGRAS DE NEGÓCIO
**(RN1)** {Validar CPF/RG/CEP}
- O sistema não deve permitir CPF/RG/CEP inválido (RN2){Verificar duplicidade}
- O sistema deve verificar se há duplicidade nos documentos, e não permitir