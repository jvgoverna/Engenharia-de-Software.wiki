# Diagrama de Casos de Uso
![Casos de Uso](https://github.com/jvgoverna/Engenharia-de-Software/blob/main/Captura%20de%20tela%202024-04-26%20175404.png)
# Tabela de Rastreabilidade

| Requisitos Funcionais    | Casos de Uso  |
| -------------            | ------------- |
| RF 01                    | UC 01         |
| RF 02                    | UC 02         |
| RF 03,RF 04              | UC 03         |
| RF 05, RF 06             | UC 04         |
| RF 07                    | UC 05         |

# Especificação dos Casos de Uso
| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 01 : Realizar Cadastro|
| Função                          | Cadastrar O paciente no sistema|
| Atores                          | Cliente                 |
| Pré - Condição                  |                  |
| Pós Condição                    |                  |
| Fluxo Principal                 |Cadastro Válido<br> 1ºPasso: O cliente criará seu cadastro a partir de seus dados pessoais inseridos no formulário <br> 2ºPasso: O sistema irá verificar as informações cadastradas pelo usuário <br> 3ºPasso: O sistema criará um perfil para o cliente com os dados de login e senha inseridos|
| Fluxo Alternativo               |                   |
| Fluxo de Exceção                |Cadastro Inválido <br> 1ºPasso: O cliente criará seu cadastro a partir de seus dados pessoais inseridos no formulário <br> 2ºPasso: O sistema irá verificar as informações cadastradas pelo usuário <br> 3ºPasso: O sistema detecta que as credenciais inseridas pelo usuário são inválidas. <br> 4º Passo: O sistema não cria o perfil do usuário |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 02: Realizar Login                 |
| Função                          | Acesso as funções do aplicativo     |
| Atores                          | Cliente                 |
| Pré - Condição                  | Possuir um cadastro                 |
| Pós Condição                    |                  |
| Fluxo Principal                 | Login Válido <br> 1ºPasso: O cliente insere os dados para o login <br> 2ºPasso: O sistema verifica se os dados inseridos foram cadastrados <br> 3ºPasso: O sistema libera o acesso as funcionalidades do aplicativo |
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                | Login Inválido <br> 1ºPasso: O cliente insere os dados para o login <br> 2ºPasso: O sistema verifica se os dados inseridos foram cadastrados <br> 3ºPasso: Os dados inseridos não existem no sistema, então o sistema não libera acesso as funcionalidades do aplicativo                 |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC-03: Enviar Receita Médica                 |
| Função                          | Receber e validar a receita médica do usuário|
| Atores                          | Cliente e Nutricionista                |
| Pré - Condição                  | Realização do Login                 |
| Pós Condição                    |                  |
| Fluxo Principal                 | Validação da Receita Médica <br> 1ºPasso: O usuário encaminhará a receita médica ao sistema <br> 2ºPasso:O sistema irá encaminhar a receita médica a um nutricionista.<br> 3ºPasso: O Nutricionista verificará a receita médica e validará a mesma <br> 4ºPasso: O sistema será informado que a receita médica é valida e prosseguirá para a compra dos suplementos|
| Fluxo Alternativo               | Invalidação da Receita Médica <br> 1ºPasso: O usuário encaminhará a receita médica ao sistema <br> 2ºPasso: O sistema irá encaminhar a receita médica a um nutricionista <br> 3ºPasso: O Nutricionista verificará a receita médica e invalidará a mesma <br> 4ºPasso: O sistema será informado que a receita médica é inválida <br> 5ºPasso: O sistema informará por e-mail (inserido no cadastro) que a receita médica foi invalidada<br>6ºPasso: O Cliente terá que repetir o UC-03 até a validação|
| Fluxo de Exceção                |                  |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC - 04: Comprar Suplemento|
| Função                          | Escolha e Compra dos Suplementos pelo Cliente|
| Atores                          | Cliente e Sistema de Pagamento                 |
| Pré - Condição                  | Receita Médica Validada                 |
| Pós Condição                    | Enviar mensagem ao fornecedor                 |
| Fluxo Principal                 | Compra Aprovada <br> 1ºPasso: O sistema mostra um catálogo de compras apenas com os suplementos presentes na receita médica <br> 2ºPasso: O cliente escolhe os suplementos desejados <br> 3º Passo: O sistema de pagamento disponibiliza ao cliente o pagamento a escolha <br> 4ºPasso: O cliente escolhe a forma de pagamento e preenche os campos com os dados solicitados<br> 5ºPasso: O sistema de pagamento aprova a transação|
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                |                  |

<br>
<br>

| Especificação dos Casos de Usos |Descrição         |
| -------------                   | -------------    |
| Identificação                   | UC-05 Distribuir Produto                 |
| Função                          | Distribuir o Produto ao Cliente|
| Atores                          | Fornecedor (Dropshipping)                |
| Pré - Condição                  | Pagamento Efetuado com Sucesso                 |
| Pós Condição                    | O sistema atualizará o status do produto                 |
| Fluxo Principal                 | Distribuição do Produto <br> 1ºPasso: O fornecedor envia o produto ao endereço do cliente <br> 2ºPasso: O cliente recebe o Produto                  |
| Fluxo Alternativo               |                  |
| Fluxo de Exceção                |                  |







