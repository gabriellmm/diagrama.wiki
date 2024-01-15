![https://private-user-images.githubusercontent.com/136648301/285907558-489dbb41-11a1-4981-9cbe-e05b57eef733.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9](https://private-user-images.githubusercontent.com/136648301/285907558-489dbb41-11a1-4981-9cbe-e05b57eef733.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9)# Introdução 

# 1.1Finalidade
Este documento possui como finalidade a solução do problema do gerenciamento das chaves relacionadas à implementação arquitetural de controle de chaves, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal os servidores da escola.
# 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2.Visão dos Casos de Uso
[![](https://private-user-images.githubusercontent.com/136648301/272354501-b1f83038-0aeb-4f1e-b437-9fd922faea1d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9%0A)](https://private-user-images.githubusercontent.com/136648301/272354501-b1f83038-0aeb-4f1e-b437-9fd922faea1d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDUxMDM3NjgsIm5iZiI6MTcwNTEwMzQ2OCwicGF0aCI6Ii8xMzY2NDgzMDEvMjcyMzU0NTAxLWIxZjgzMDM4LTBhZWItNGYxZS1iNDM3LTlmZDkyMmZhZWExZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMTEyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDExMlQyMzUxMDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMmE3NzlhOGRiNTVhOTJmMWI5ODdkNTM1NjViZGMzYTViOGUzYzQ1ZDg3NzYyOGUxNTE5YmI1NWE2YWU4ZDEyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.H-LaWMgv5Dpzdo26x_uk9hAWS0GUDJpVrGzzFoSdd_I)![](https://private-user-images.githubusercontent.com/136648301/272354501-b1f83038-0aeb-4f1e-b437-9fd922faea1d.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDUxMDM3NjgsIm5iZiI6MTcwNTEwMzQ2OCwicGF0aCI6Ii8xMzY2NDgzMDEvMjcyMzU0NTAxLWIxZjgzMDM4LTBhZWItNGYxZS1iNDM3LTlmZDkyMmZhZWExZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMTEyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDExMlQyMzUxMDhaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMmE3NzlhOGRiNTVhOTJmMWI5ODdkNTM1NjViZGMzYTViOGUzYzQ1ZDg3NzYyOGUxNTE5YmI1NWE2YWU4ZDEyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.H-LaWMgv5Dpzdo26x_uk9hAWS0GUDJpVrGzzFoSdd_I)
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
![https://private-user-images.githubusercontent.com/136648301/285907558-489dbb41-11a1-4981-9cbe-e05b57eef733.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDUzMzkxMDIsIm5iZiI6MTcwNTMzODgwMiwicGF0aCI6Ii8xMzY2NDgzMDEvMjg1OTA3NTU4LTQ4OWRiYjQxLTExYTEtNDk4MS05Y2JlLWUwNWI1N2VlZjczMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMTE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDExNVQxNzEzMjJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03ZTlhZjU0ODU1ZjY4YmJkZGZmMGQ4NzAyNjc4NDUwZjkwYTU4OGJlY2U4YWI1MzliMTA0MTUyODNmZGIwNmIyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.sFRMrJ8cVBf2wTy4JhfS09Lyfgq6S5hqeDfPvD8e31M)# Introdução 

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