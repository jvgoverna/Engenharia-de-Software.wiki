# Diagrama de Casos de Uso
![Casos de Uso](https://github.com/jvgoverna/Engenharia-de-Software/blob/main/Diagrama%20de%20Casos%20de%20Uso.png)
# Tabela de Rastreabilidade

| Requisitos Funcionais    | Casos de Uso  |
| -------------            | ------------- |
| RF 01                    | UC 01         |
| RF 02                    | UC 02         |
| RF 03,RF 04              | UC 03         |
| RF 05, RF 06, RF 07      | UC 04         |

<br>

# Especificação dos Casos de Uso
| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 01 : Realizar Cadastro|
| Função                          | Cadastrar O paciente no sistema|
| Atores                          | Cliente                 |
| Pré - Condição                  |                  |
| Pós - Condição                    |                  |
| Fluxo Principal                 |Cadastro Válido<br> 1ºPasso: O cliente criará seu cadastro a partir de seus dados pessoais inseridos no formulário <br> 2ºPasso: O sistema irá verificar as informações cadastradas pelo cliente <br> 3ºPasso: O sistema criará um perfil para o cliente com os dados de login e senha inseridos|
| Fluxo Alternativo               |                   |
| Fluxo de Exceção                |Cadastro Inválido <br> 1ºPasso: O cliente criará seu cadastro a partir de seus dados pessoais inseridos no formulário <br> 2ºPasso: O sistema irá verificar as informações cadastradas pelo cliente <br> 3ºPasso: O sistema detecta que as credenciais inseridas pelo cliente são inválidas. <br> 4º Passo: O sistema não cria o perfil do cliente |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 02: Realizar Login                 |
| Função                          | Acesso as funções do aplicativo     |
| Atores                          | Cliente                 |
| Pré - Condição                  | Possuir um cadastro                 |
| Pós - Condição                    |                  |
| Fluxo Principal                 | Login Válido <br> 1ºPasso: O cliente insere os dados para o login <br> 2ºPasso: O sistema verifica se os dados inseridos foram cadastrados <br> 3ºPasso: O sistema libera o acesso as funcionalidades do aplicativo |
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                | Login Inválido <br> 1ºPasso: O cliente insere os dados para o login <br> 2ºPasso: O sistema verifica se os dados inseridos foram cadastrados <br> 3ºPasso: Os dados inseridos não existem no sistema, então o sistema não libera acesso as funcionalidades do aplicativo                 |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC-03: Enviar Receita Médica                 |
| Função                          | Receber e validar a receita médica do cliente|
| Atores                          | Cliente e Nutricionista                |
| Pré - Condição                  | Realização do Login                 |
| Pós - Condição                  | O sistema disponibilizará os suplementos para compra, conforme descritos na receita médica                  |
| Fluxo Principal                 | Validação da Receita Médica <br> 1ºPasso: O cliente encaminhará a receita médica ao sistema a partir de uma foto <br> 2ºPasso: O sistema irá encaminhar a receita médica a um nutricionista por e-mail<br> 3ºPasso: O Nutricionista verificará a receita médica e validará a mesma <br> 4ºPasso: O sistema será informado que a receita médica é valida <br> 5ºPasso: O sistema informará por e-mail (inserido no cadastro) ao cliente que a receita médica foi validada|
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                |Invalidação da Receita Médica <br> 1ºPasso: O cliente encaminhará a receita médica ao sistema a partir de uma foto <br> 2ºPasso: O sistema irá encaminhar a receita médica a um nutricionista por e-mail <br> 3ºPasso: O Nutricionista verificará a receita médica e invalidará a mesma <br> 4ºPasso: O sistema será informado que a receita médica é inválida <br> 5ºPasso: O sistema informará por e-mail (inserido no cadastro) ao cliente que a receita médica foi invalidada|

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 04: Comprar Suplemento|
| Função                          | Escolha e Compra dos Suplementos pelo Cliente|
| Atores                          | Cliente e Sistema de Pagamento                 |
| Pré - Condição                  | Receita Médica Validada                 |
| Pós - Condição                    | Enviar mensagem ao fornecedor                 |
| Fluxo Principal                 | Compra Aprovada <br> 1ºPasso: O sistema mostra um catálogo de compras apenas com os suplementos presentes na receita médica <br> 2ºPasso: O cliente escolhe os suplementos desejados <br> 3º Passo: O sistema disponibiliza ao cliente as opções de pagamento <br> 4ºPasso: O cliente escolhe a forma de pagamento e preenche os campos com os dados solicitados<br> 5ºPasso: O sistema de pagamento aprova a transação|
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                | Compra Reprovada <br> 1ºPasso: O sistema mostra um catálogo de compras apenas com os suplementos presentes na receita médica <br> 2ºPasso: O cliente escolhe os suplementos desejados <br> 3º Passo: O sistema disponibiliza ao cliente as opções de pagamento <br> 4ºPasso: O cliente escolhe a forma de pagamento e preenche os campos com os dados solicitados<br> 5º Passo: O sistema identifica um erro no preenchimento dos campos e cancela a compra|


| Identificação       | UC02 - Login no Sistema                                |
|---------------------|--------------------------------------------------------|
| Função              | Permitir que um usuário autenticado acesse o sistema.  |
| Atores              | Usuário                                                |
| Pré-condição        | O usuário deve estar cadastrado no sistema.            |
| Pós-condição        | O usuário está autenticado no sistema.                 |
| Fluxo Principal     | 1. O usuário acessa a página de login.                 |
|                     | 2. O usuário insere seu nome de usuário e senha.       |
|                     | 3. O sistema valida as credenciais.                    |
|                     | 4. O sistema autentica o usuário.                      |
|                     | 5. O sistema redireciona o usuário para a página inicial.|
| Fluxo Alternativo   | 3a. Se as credenciais estiverem incorretas, o sistema exibe uma mensagem de erro. |
| Fluxo de Exceção    | 3b. Se o usuário exceder o número de tentativas, o sistema bloqueia o acesso. |






