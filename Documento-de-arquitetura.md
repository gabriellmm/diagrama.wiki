# Introdução 

# 1.1Finalidade
Este documento possui como finalidade a solução do problema do gerenciamento das chaves relacionadas à implementação arquitetural de controle de chaves, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal os servidores da escola.
# 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2.Visão dos Casos de Uso

# 2.1 Atores de Casos de Uso

|Ator | Descrição |
|--------------|----------|
| Coodenador |O coordenador autorizara o pedido de uso das chaves e cadastrara novas chaves.|
| Vigilante |O vigilante autorizara os pedidos de uso das chaves dos usuários assim como o coordenador.|
|Professor | O professor ira fazer o pedido de uso das chaves e também poderá autorizar alunos a pegarem chaves sobre responsabilidade do propio.|
|Aluno |o aluno poderá entrar nesse sistema e pedir alguma chave através de alguma permissão de um professor ou supervisão de um monitor.
# 2.2 Descrições de Casos de Uso

|Caso de Uso | Descrição |
|--------------|----------|
|UC01-Registrar novas chaves|Registro de novas chaves ou ate chaves reservas|
|UC02-notificação de lembrete|Notificação mandada a um usuário que esta com a posse de uma chave quando o horário de devolução estiver proximo.|
|UC03-Notificação de confirmação|Notificação mandada a um usuário que fez uma solicitação|
|UC04-Registro de chave em uso|confirmação de uso de uma chave,ou seja a confirmação de que um usuário|
# 3 Visão Lógica

# 3.2 Colaboração de classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
# 3.2.1 Cartão CRC
## Classe posse 
|Classe | Responsabilidade |
|--------------|----------|
|cadastrar()| colaboradora:Usuario e Chave e Autorização,Colaboração:pesquisar, Usuario, pesquisar, Chave, getDisponivel,Autorização da  chave verificar(usuario,chave)|
|emAberto()| colaboradora: Usuario e chave. colaboração: Usuario: getNome() chave: getChave()|
|retirar|
|transferir(usuario)|Colaboração: retira e cadastra posse.|
|pesquisar(chave)|Colaboração:posse em aberto|
# 3.2.2 Lógica das Responsabilidades
classe: Posse 
Responsabilidade: cadastrar() - cadastrar a posse de uma chave para um usuário 
* Criar um objeto usuário com os dados recebidos.
* Criar um objeto chave com os dados recebidos.
* Verificar se o usuário e chave existem
* Verificar se a chave está disponível para uma nova posse
* Verificar se o usuário tem autorização para receber a posse da chave.

Responsabilidade: emAberto() - listar as chaves não devolvidas 
* Verificar posses que estejam com data de devolução em aberto.
* Listar os dados do usuário e da chave