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

- Devera ser possível o usuário se cadastrar.
- Deverá ser possível fazer login.
- Deverá ser possível cadastrar um serviço e horários.
- Deverá ser possível listar os usuários cadastrado na aplicação.
- Deverá ser possível filtros de listagem
  - Por dia da semana
  - Horário
- Deverá ser possível atualizar o perfil
- Deverá ser possível recuperar a senha
- Deverá ser possível salvar arquivo no disco
  - Foto de perfil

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
