Foram utilizados essencialmente quatro templates html para visualização.

### login.html

Tela de login comum para qualquer acesso. Faz verificação do nome de usuário e senha; e libera o acesso às interações seguintes.

### calendar-admin.html

Tela de exibição do calendário para o administrador (funcionário). Tem-se a exibição do calendário do mês corrente com acesso aos detalhes dos eventos e funcionalidade de excluir determinada consulta.

### calendar-user.html

Tela de exibição do calendário para o usuário comum (pacientes). Tem-se a exibição do calendário do mês corrente com os eventos marcados (caso existam), mas sem acesso aos detalhes. O usuário deve possuir o poder de agendamento de eventos, assim basta acessar o botão do link "Agendar" e será guiado para a exibição da tela "task.html".

### task.html

Tela para adição de um evento. Nessa página as informações do evento são preenchidas e após confirmação tem-se adição do evento ao banco de dados; retorna-se à tela do calendário com o novo evento já sendo exibido.