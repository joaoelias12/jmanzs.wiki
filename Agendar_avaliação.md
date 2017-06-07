# AGENDAR AVALIAÇÃO

### NOME 
{Agendar avaliação}

### DESCRIÇÃO
{Realiza o agendamento de uma avaliação através do sistema}

### ATORES
1. {Professor}

## PRE CONDIÇÕES
1. {Cadastro professor}[Cadastrar_Professor] 
2. {Cadastro turma}[Cadastro-de-turma] 

### FLUXO PRINCIPAL
1. {Usuário clica na opção agendar avaliação}
2. {Sistema exibe em tela uma agenda pré moldada com os dias o mês e o ano}
3. {Exibe também um campo para selecionar a turma}
4. {Usuário seleciona o dia e o mês desejado}
5. {Usuário seleciona a turma que vai realizar a avaliação}
6. {Usuário escreve se quiser uma mensagem antes de clicar na opção agendar}
7. {Usuário clica na opção agendar avaliação}
8. {Sistema exibe mensagem: Avaliação agendada}

### FLUXOS ALTERNATIVOS
**(Cancelar avaliação)**
1. {Usuário seleciona a opção agendar avaliação}
2. {Sistema exibe para o professor avaliações já agendadas e as datas referentes}
3. {Professor clica na avaliação agendada desejada}
4. {Logo em seguida no canto inferior esquerdo clica na opção cancelar agendamento}
5. {Sistema pergunta: Tem certeza de tal ação?}
6. {Usuário clica em ok e sistema exibe mensagem: Agendamento cancelado!}

### ESTRUTURA DE DADOS
**(Estrutura 1)**
1. {Dia}
2. {Mês}
3. {Ano}
4. {Turma}
5. {Recado}

### REGRAS DE NEGÓCIO
**(RN1)**(Validar avaliação duplicada)
- O sistema não permite que o usuário agende a mesma avaliação em dias diferentes, ou a mesma avaliação no mesmo dia