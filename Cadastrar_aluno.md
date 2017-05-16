# CADASTRAR ALUNO

### NOME
{CADASTRAR ALUNO}

### DESCRIÇÃO
{Realiza o cadastramento do aluno no sistema.}

### ATORES
1. {Secretária} 


### PRÉ-CONDIÇÕES
1. {Cadastramento do curso}

### FLUXO PRINCIPAL
1. {Usuário abre a janela do cadastro}
2. {Sistema mostra dados a serem preenchidos}
3. {Usuário preenche todos os campos}
4. {Usuário clica em cadastrar para efetuar a validação do aluno no sistema}
5. {Sistema verifica as informações preenchidas e compara com as RN}
6. {Sistema mostra mensagem em tela: "Aluno cadastrado!"}

### FLUXOS ALTERNATIVOS
**{Informações incorretas ou duplicadas)**
1. {Sistema utiliza as regras RN}
2. {Sistema mostra em tela: "RG/CPF/CEP inválido}
3. {Sistema mostra em tela: "CPF já cadastrado, favor use outro"}

### ESTRUTURA DE DADOS
**{ALUNO}**
1. {NOME}
2. {DATA DE NASCIMENTO}
3. {CEP}
4. {CPF}
5. {RG}


### REGRAS DE NEGÓCIO
**(RN1)** {Validar CPF/RG/CEP}
   - O sistema não deve permitir CPF/RG/CEP inválido
**(RN2)** {Verificar duplicidade}
   - O sistema deve verificar se há duplicidade nos dados dos documentos, e não permitir