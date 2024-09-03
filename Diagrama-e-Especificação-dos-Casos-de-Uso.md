# Diagrama UML
![homebroker drawio (1)](https://github.com/user-attachments/assets/11853f43-4c92-4575-a392-7e097179397f)


# Especificação dos Casos de Uso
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
| **Identificação**  | UC-04: Ordem de Venda |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário realize a venda de ações através do sistema. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema e ter ações disponíveis na carteira. |
| **Pós-condição**  | A ordem de venda será registrada no sistema e enviada para execução. |
| **Fluxo principal** | 1. O usuário seleciona a opção de venda de ações.<br>2. O usuário insere os detalhes da venda (quantidade, preço, etc.).<br>3. O sistema verifica se o usuário possui as ações disponíveis.<br>4. Se as ações estiverem disponíveis, a ordem é registrada e enviada para a API da B3.<br>5. O sistema confirma a criação da ordem e atualiza a carteira do usuário. |
| **Fluxo Alternativo** | 3a. Se o usuário não possuir as ações suficientes, o sistema informa o usuário e cancela a operação. |
| **Fluxo Exceção** | 4a. Se ocorrer um erro na comunicação com a API da B3, o sistema armazena a ordem e tenta reenviá-la mais tarde. |

***

| **Identificação**  | UC-05: Consulta de Status |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário consulte o status de suas ordens de compra e venda. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar o status atualizado de suas ordens. |
| **Fluxo principal** | 1. O usuário acessa a opção de consulta de status.<br>2. O sistema recupera o status das ordens junto à API da B3.<br>3. O sistema exibe o status atualizado das ordens para o usuário. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se a API da B3 não responder, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

| **Identificação**  | UC-06: Consulta de Histórico |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário consulte o histórico de suas transações de compra e venda. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar o histórico detalhado de suas transações. |
| **Fluxo principal** | 1. O usuário acessa a opção de consulta de histórico.<br>2. O sistema recupera o histórico de transações do usuário.<br>3. O sistema exibe o histórico para o usuário, permitindo filtrar por data, tipo de transação, etc. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se ocorrer um erro ao acessar o banco de dados, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

| **Identificação**  | UC-07: Visualização de O/D/C por Ação |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize suas ordens de compra e venda por ação específica. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar as ordens associadas a uma ação específica. |
| **Fluxo principal** | 1. O usuário seleciona uma ação específica.<br>2. O sistema recupera as ordens de compra e venda relacionadas àquela ação.<br>3. O sistema exibe as ordens para o usuário. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se não houver ordens para a ação selecionada, o sistema informa o usuário de que não há registros disponíveis. |

***

| **Identificação**  | UC-08: Envio de O/D/C com Gatilho |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário configure ordens de compra ou venda com gatilhos automáticos. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema e ter saldo disponível ou ações em carteira. |
| **Pós-condição**  | A ordem será registrada com as condições de gatilho especificadas pelo usuário. |
| **Fluxo principal** | 1. O usuário seleciona a opção de configurar ordem com gatilho.<br>2. O usuário insere as condições de gatilho (preço, volume, etc.).<br>3. O sistema registra a ordem e monitora as condições de gatilho.<br>4. Quando as condições são atendidas, a ordem é automaticamente executada. |
| **Fluxo Alternativo** | 3a. O usuário pode cancelar a ordem antes do gatilho ser ativado. |
| **Fluxo Exceção** | 4a. Se ocorrer um erro ao monitorar as condições, o sistema informa o usuário e tenta reprocessar a ordem. |

***

| **Identificação**  | UC-09: Visualização da Carteira |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize o estado atual da sua carteira de investimentos. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar a composição e o valor atualizado da sua carteira. |
| **Fluxo principal** | 1. O usuário acessa a opção de visualização da carteira.<br>2. O sistema recupera os dados da carteira do usuário.<br>3. O sistema exibe os dados da carteira, incluindo o valor atual e a performance de cada ativo. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se ocorrer um erro ao acessar os dados da carteira, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

| **Identificação**  | UC-10: Envio de O/C/O/V pela Carteira |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário envie ordens de compra, venda ou outras operações diretamente a partir da visualização da carteira. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema e ter saldo ou ações disponíveis. |
| **Pós-condição**  | A ordem será registrada e enviada para execução conforme solicitado. |
| **Fluxo principal** | 1. O usuário seleciona um ativo na carteira.<br>2. O usuário escolhe entre comprar, vender ou outra operação disponível.<br>3. O sistema registra e envia a ordem para a API da B3.<br>4. O sistema atualiza a carteira com as mudanças após a execução da ordem. |
| **Fluxo Alternativo** | 2a. Se o ativo selecionado não permitir a operação desejada, o sistema informa o usuário e cancela a operação. |
| **Fluxo Exceção** | 3a. Se ocorrer um erro na comunicação com a API da B3, o sistema armazena a ordem e tenta reenviá-la mais tarde. |

***

| **Identificação**  | UC-11: Visualização de Extrato por Período |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize o extrato de suas operações em um período específico. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar o extrato das operações realizadas no período selecionado. |
| **Fluxo principal** | 1. O usuário acessa a opção de visualização de extrato.<br>2. O usuário seleciona o período desejado.<br>3. O sistema recupera e exibe as operações realizadas no período. |
| **Fluxo Alternativo** | 2a. O usuário pode optar por exportar o extrato em formato PDF ou CSV. |
| **Fluxo Exceção** | 3a. Se não houver operações no período selecionado, o sistema informa o usuário e sugere selecionar outro período. |

***

| **Identificação**  | UC-12: Visualização das Ações |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize as ações disponíveis no mercado. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar as ações listadas na bolsa, seus preços e outras informações relevantes. |
| **Fluxo principal** | 1. O usuário acessa a opção de visualização de ações.<br>2. O sistema recupera a lista de ações disponíveis e suas informações.<br>3. O sistema exibe a lista de ações para o usuário, permitindo filtrar e ordenar conforme desejado. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se ocorrer um erro ao acessar os dados das ações, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

| **Identificação**  | UC-13: Visualização de Altas e Baixas |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize as ações com as maiores altas e baixas do dia. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar as ações que tiveram as maiores variações de preço. |
| **Fluxo principal** | 1. O usuário acessa a opção de visualização de altas e baixas.<br>2. O sistema recupera as informações das ações que mais subiram e caíram no dia.<br>3. O sistema exibe a lista de ações com as maiores variações de preço. |
| **Fluxo Alternativo** | Não aplicável. |
| **Fluxo Exceção** | 2a. Se ocorrer um erro ao acessar os dados das ações, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

| **Identificação**  | UC-14: Visualização de Gráficos |
|-------------------|-----------------|
| **Função**        | Permitir que o usuário visualize gráficos das ações e de sua carteira. |
| **Atores**        | Usuário |
| **Pré-condição**  | O usuário deve estar autenticado no sistema. |
| **Pós-condição**  | O usuário poderá visualizar gráficos detalhados das ações selecionadas ou da performance de sua carteira. |
| **Fluxo principal** | 1. O usuário acessa a opção de visualização de gráficos.<br>2. O usuário seleciona a ação ou o período para visualizar o gráfico.<br>3. O sistema gera e exibe o gráfico com as informações solicitadas. |
| **Fluxo Alternativo** | 2a. O usuário pode alterar os parâmetros do gráfico (tipo de gráfico, período, etc.) antes de gerar uma nova visualização. |
| **Fluxo Exceção** | 3a. Se ocorrer um erro ao gerar o gráfico, o sistema informa o usuário e solicita que tente novamente mais tarde. |

***

