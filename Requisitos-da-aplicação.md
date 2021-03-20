# Protótipo

### Requisito funcionais

- Devera ser possível cadastrar um usuário juntamente com serviço e horários.
- Também será necessário listar os usuários cadastrado na aplicação com filtro de serviços e horários.

### Requisito NÃO funcionais
Listar o total de usuário cadastrados na aplicação.

* * *

### Criação de usuário - Tabela
* id - (Identificação do usuário)
* Name - (Nome do usuário)
* Avatar - (URL do avatar)
* Whatsapp - (Numero de telefone compatível com whatsapp)
* Biography - (Biografia do usuário)
* created_at - (Data de criação do usuário)

### Criação do serviço - Tabela

* id - (Identificação na tabela)
* skill - (Serviço prestado pelo usuário)
* cost - (Preço do serviço prestado)

### Criação da agenda - Tabela

* id - (Identificação na tabela)
* week_day - (Dia da semana)
* from - (Horário de inicio)
* to - (Horário de termino)
* service_id - (Referencia na tabela de serviços)

### Criação das conexões - Tabela

* id - (Identificação na tabela)
* user_id - (Referencia na tabela de usuários)

* * *

# MVP

### Requisito funcionais

**Cadastro de usuário**
Requisitos funcionais
* O usuário deve fornecer e-mail e senha para se cadastrar

Requisitos não funcionais

* Persistir os dados em Postgresql
* Validação dos dados recebidos

Regras de negócio

* Não deve ser possível se cadastrar com um e-mail já existente
* Deve ser enviado um e-mail de confirmação de cadastro
* A senha do usuário cadastrado deve ser criptografada

**Atualizar perfil**

Requisitos funcionais

* O usuário deve estar autenticado para atualizar seu perfil

Requisitos não funcionais

* Deve ser permitido atualizar nome, senha

Regras de negócio

* Não deve ser permitido atualizar o perfil para um já existente
* Apenas o dono da conta poderá atualizar seu perfil

**Autenticação**

Requisitos funcionais
* Deve ser possível a autenticação do usuário
* O usuário deve fornecer e-mail e senha para se autenticar

Requisitos não funcionais

* Utilizar JWT Token para a autenticação

Regras de negócio

* Apenas o usuário cadastrado poderá se autenticar

**Recuperação de senha**

Requisitos funcionais

* O usuário deve fornecer e-mail para receber comunicado de recuperação de senha
* Deve ser enviado um e-mail com instruções para troca de senha

Requisitos não funcionais

* Deve ser enviado um Token JWT para a confirmação de recuperação de senha

Regras de negócio

* Apenas o usuário cadastrado deve solicitar uma recuperação de senha
* Deve ser enviado um Token de recuperação
* Token deve expirar em 3 minutos
* O usuário deve fornecer uma nova senha
* A nova senha deve ser criptografada

**Painel do prestador**

Requisitos funcionais

* O usuário deve poder listar seus agendamentos com filtros de dia e mês
* O usuário deve receber uma notificação para cada nova requisição de serviço
* O usuário deve poder definir o preço de seu serviço
* O usuário deve poder definir o tempo do seu serviço

Requisitos não funcionais

* A notificação deve ser enviada em tempo real com Socket.IO
* A notificação deve ser armazenada em um banco de dados

Regras de negócio

* O usuário deve poder listar todos seus agendamentos
* A notificação deve ter um status de lida e não lida

**Painel do cliente**

Requisitos funcionais

* O usuário deve poder listar todos os prestadores de serviço cadastrados
* O usuário deve poder listar com filtros de horário e dia.
* O usuário deve poder realizar um novo agendamento com um prestador

Requisitos não funcionais

* A listagem de prestadores deve ser armazenadas em cache

Regras de negócio

* O usuário não pode agendar em um horário já ocupado
* O usuário não pode agendar em um horário que já passou
* O usuário não pode agendar serviços consigo mesmo


* * *
### Criação de usuário - Tabela
* id - (Identificação do usuário)
* name - (Nome do usuário)
* email - (E-mail do usuário)
* password - (Senha do usuário)
* avatar - (URL do avatar)
* whatsapp - (Numero de telefone compatível com whatsapp)
* instagram - (Usuário (@) compatível com instagram)
* biography - (Biografia do usuário)
* created_at - (Data de criação do usuário)
* updated_at - (Data de criação do usuário)

### Criação do serviço - Tabela

* id - (Identificação na tabela)
* skill - (Serviço prestado pelo usuário)
* cost - (Preço do serviço prestado)

### Criação da agenda - Tabela

* id - (Identificação na tabela)
* week_day - (Dia da semana)
* from - (Horário de inicio)
* to - (Horário de termino)
* service_id - (Referencia na tabela de serviços)

* * *

# Final release
