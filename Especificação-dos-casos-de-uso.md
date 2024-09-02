| **Identificação**  | UC-01: Cadastro |
|-------------------|-----------------|
| **Função**        | Permitir que um usuário novo se cadastre no sistema Homebroker. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve ter acesso à internet. |
| **Pós-condição**  | O usuário estará registrado no sistema e poderá realizar o login. |
| **Fluxo principal** | 1. O usuário acessa a página de cadastro.<br>2. O usuário preenche os dados necessários (nome, e-mail, senha, etc.).<br>3. O sistema valida os dados e cria uma nova conta.<br>4. O sistema envia um e-mail de confirmação para o usuário.<br>5. O usuário confirma o cadastro através do link enviado. |
| **Fluxo Alternativo** | 2a. Se o e-mail já estiver registrado, o sistema informa o usuário e solicita que ele use outro e-mail ou recupere a senha. |
| **Fluxo Exceção** | 3a. Se ocorrer um erro no servidor durante a criação da conta, o sistema informa o usuário e solicita que tente novamente mais tarde. |


***

| **Identificação**  | UC-02: Login |
|-------------------|-----------------|
| **Função**        | Permitir que um usuário cadastrado realize o login no sistema. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar cadastrado no sistema. |
| **Pós-condição**  | O usuário estará autenticado e poderá acessar as funcionalidades restritas do sistema. |
| **Fluxo principal** | 1. O usuário acessa a página de login.<br>2. O usuário insere seu e-mail e senha.<br>3. O sistema verifica as credenciais.<br>4. Se as credenciais forem válidas, o usuário é redirecionado para a página inicial autenticada. |
| **Fluxo Alternativo** | 4a. Se a senha estiver incorreta, o sistema informa o usuário e oferece a opção de recuperação de senha. |
| **Fluxo Exceção** | 3a. Se o servidor estiver indisponível, o sistema exibe uma mensagem de erro e solicita que o usuário tente novamente mais tarde. |

***

| **Identificação**  | UC-03: Ordem de Compra |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário realize a compra de ações através do sistema. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema e ter saldo disponível. |
| **Pós-condição**  | A ordem de compra será registrada no sistema e enviada para execução. |
| **Fluxo principal** | 1. O usuário seleciona a opção de compra de ações.<br>2. O usuário insere os detalhes da compra (quantidade, preço, etc.).<br>3. O sistema verifica se há saldo disponível.<br>4. Se houver saldo, a ordem é registrada e enviada para a API da B3.<br>5. O sistema confirma a criação da ordem e atualiza a carteira do usuário. |
| **Fluxo Alternativo** | 3a. Se não houver saldo suficiente, o sistema informa o usuário e cancela a operação. |
| **Fluxo Exceção** | 4a. Se ocorrer um erro na comunicação com a API da B3, o sistema armazena a ordem e tenta reenviá-la mais tarde. |

***
