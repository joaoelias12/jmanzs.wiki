# CONSULTAR NOTA

### NOME
{Consultar nota}

### DESCRIÇÃO
{O professor realiza a consulta de notas já lançadas no sistema}

### ATORES
1. {Professor} 


### PRÉ-CONDIÇÕES
1. [Cadastrar professor](Cadastrar_professor)
2. [Notas lançadas](Digitar_notas_avaliação)

### FLUXO PRINCIPAL
1. {O usuário acessa a janela clicando na opção "consultar notas"}
2. {O sistema exibe uma janela mostrando alguns campos a serem selecionados} 
3. {O usuário seleciona se a nota é de um trabalho ou de uma avaliação} 
4. {Depois disso informa a data a qual foi realizado determinada avaliação ou trabalho}
5. {Após isso seleciona a turma} 
6. {Por fim clica na opção "buscar"} 
7. {O sistema exibe então a lista de alunos da turma com suas respectivas notas ao lado} 



### FLUXOS ALTERNATIVOS
**{Turma/Trabalho selecionado inválido}**
1. {O usuário seleciona alguma turma/trabalho a qual não foi feito nenhuma atividade} 
2. {Sistema aplica regra de negócio RN1}
3. {Sistema exibe em tela: Não há notas a serem consultadas!} 


### ESTRUTURA DE DADOS
**{Estrutura 1}**
1. {Turma} 
2. {Data}
3. {Avaliação}
4. {Trabalho}
5. {Nota} 
 

### REGRAS DE NEGÓCIO
**(RN1)** {Trabalho ou turma não confere}
- O sistema não permite realizar consultas as quais não existem trabalhos ou avaliações realizadas.
