# DIGITAR AVALIAÇÃO

### NOME
{Digitar notas das avaliações}

### DESCRIÇÃO
{O professor digita a nota da avaliação no sistema para os alunos.}

### ATORES
1. {Professor} 


### PRÉ-CONDIÇÕES
1. [Cadastrar professor](Cadastrar_professor)

### FLUXO PRINCIPAL
1. {O usuário seleciona a opção "Digitar notas da avaliação"}
2. {Sistema exibe em tela uma lista de avaliações e suas datas realizadas}
3. {Usuário seleciona a avaliação a qual deseja lançar as notas}
4. {Sistema exibe em tela a turma a qual o professor está avaliando}
5. {O usuário digita a nota de acordo com as regras de negócio RN1}
6. {Após preencher todas as notas de todos os alunos o usuário clica na opção "lançar notas"}
7. {Sistema exibe mensagem em tela: Notas lançadas!}


### FLUXOS ALTERNATIVOS
**{Nota negativa ou maior que 10}**
1. {Sistema valida as regras de negócio}
2. {Se o professor digitar a nota maior que 10 ou menor que 0 uma mensagem aparece me tela: Nota inválida}

**{Relançar nota}**
1. {Usuário clica na opção digitar notas da avaliação}
2. {Usuário seleciona avaliação que as notas já foram lançadas} 
3. {Usuário seleciona opção "corrigir nota"}
4. {Usuário seleciona o aluno o qual deve ser corrigido}
5. {Usuário altera a nota de acordo com as regras de negócio RN1}

### ESTRUTURA DE DADOS
**{Estrutura 1}**
1. {Data}
2. {Turma}
3. {Avaliação}
4. {Nota} 

### REGRAS DE NEGÓCIO
**(RN1)** {Validar nota fora do padrão}
- O sistema não permite que notas acima de 10 ou abaixo de 0 sejam lançadas.