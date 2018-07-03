Essencialmente, foram utilizados arquivos .json (**J**ava**S**cript **O**bject **N**otation) para armazenamento dos dados.

# Usuários

Os usuários estão indicados no arquivo _users.json_, basta seguir o modelo já existente para adicionar mais usuários. Percebe-se que, por simplicidade, tem-se acesso explícito às senhas; no caso de futuras atualizações pode-se ativar o uso da função "_hash_password(str)", no arquivo authentication.py, assim haverá maior confidencialidade.

Lembrando que no atual exemplo o acesso será por: 
   a_username/a_password
ou
   admin/b_password

***
# Eventos

Os eventos são armazenados no arquivo _sample.json_, nele tem-se os eventos a serem exibidos no calendário. Os templates html de exibição (calendar-admin.html e calendar-user.html) são baseados na consulta desse arquivo. Toda vez que um evento é removido ou adicionado, tem-se a respectiva atualização.