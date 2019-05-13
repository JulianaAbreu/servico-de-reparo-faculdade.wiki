## Regras de Negócio

| Regras de Negócio |                                                              |
| ----------------- | ------------------------------------------------------------ |
| RN1               | Usuários devem ser maiores de idade                          |
| RN2               | O email deverá ser validado a fim de concluir um cadastro    |
| RN3               | Todo Prestador necessita ter uma Conta Bancária para receber pagamentos |
| RN4               | Todo Prestador necessita informar CPF ou CNPJ para prestar serviços via Plataforma |
| RN5               | O cliente deve ter acesso a listagem de serviços ofertados |


# Manter Cadastro

| Identificador  |UC001   |
|---|---|
|Nome  |Manter Cadastro   | 
|Ator Principal |Usuário   | 
|Resumo|Inserção e armazenamento dos dados do utilizador da plataforma.|
|Complexidade |Baixa|
|Restrições/Validações|RN1 e RN2|
|Pré-condições |A página de cadastro de cliente deve ser carrega e exibida na tela do sistema.|
|Pós-condição |O cadastro deve ser confirmado, os dados do cliente devem ser armazenados e a tela inicial exibida.|
|Inclusão|Não há| 
|Extensão|Tornar-se Provedor |



|Fluxo Principal ||
|---|---|
|Ações do Ator |Ações do Sistema |
|1. Usuário informa os dados pessoais e de contato (nome, e-mail, CPF/CNPJ, telefone e data de nascimento/fundação).||
|| 2. Sistema valida e verifica se já existe algum cadastro com o CPF/CNPJ.|
|3. Insere o CEP do mesmo ou do CNPJ informado.||
||4. Consulta a base de CEPs e preenche a rua, bairro e cidade do formulário.||
|5. Preenche os campos de número e complemento.| |
|6. Lê e concorda com o termo de serviço e privacidade da plataforma, e submete o formulário.| |
| |7. Sistema valida e armazena os dados|
| |8. Sistema informa que o cadastro foi concluído.|
| |9. Encaminha um e-mail para o endereço informado.|
| |10. Sistema solicita que o cliente faça a confirmação da conta.|
|11- Usuário efetua a confirmação via e-mail.| |
| |12. Sistema informa que a conta foi ativada e direciona o usuário para a tela inicial.|



|Fluxo Alternativo  2 – |CPF/CNPJ já cadastrado |
|---|---|
|Ações do Ator|Ações do Sistema |
|4. Usuário solicita a redefinição de senha e insere o e-mail cadastrado.||
||3. Sistema verifique que já existe um cadastro para o CPF/CNPJ informado.|
||5. Sistema valida e envia um link de redefinição de acesso para o e-mail descrito.|
||6.Sistema volta para página de login.|



|Fluxo Alternativo 2 –|Cliente menor de 18 anos|
|---|---|
|Ações do Ator |Ações do Sistema |
||3. Sistema informa que é necessário que o  usuário  seja maior de idade.|
||4.Sistema volta para página de login.|



|Fluxo Alternativo  4  - |Campos preenchidos inadequadamente| 
|---|---|
|Ações do Ator|Ações do Sistema |
| |5. Sistema apresenta os campos que   foram preenchidos incorretamente |
|6. Usuário retorna ao passo 3 | |



|Fluxo Alternativo  7- |Campos preenchidos inadequadamente|
|---|---|
|Ações Ator|Ações do Sistema |
||8. Sistema apresenta os campos que   foram preenchidos incorretamente|
|9. Usuário retorna ao passo 6||


# Tornar-se Provedor




| Identificador  | UC002                                                        |
| -------------- | ------------------------------------------------------------ |
| Nome           | Tornar-se Prestador                                          |
| Ator Principal | Usuário                                                      |
| Resumo         | Complemento das informações cadastrais de forma a possibilitar a especialização do usuário a fim de se tornar um Prestador de Serviços na Plataforma |
| Complexidade   | Media                                                        |
| Restrições/    | RN3, RN4                                                     |
| Pré-condições  | Usuário autenticado e confirmado anteriormente via email     |
| Incluões       | Não Há                                                       |
| Extensões      | Não Há                                                       |



| Fluxo Principal                                              |                                                              |
| :----------------------------------------------------------- | ------------------------------------------------------------ |
| Ações do Ator                                                | Ações do Sistema                                             |
|                                                              | 1. Sistema verifica se usuário já é Prestador                |
| 2. Escolhe modalidade para prestar serviço (PF ou PJ) e informa os dados referentes a modalidade | 3. Verifica autenticidade dos dados informados.<br />4. Sistema solicita dados para recebimento de pagamento |
| 5. Prestador informa dados referentes a uma conta bancária para recebimento | 6. Sistema valida as informações referentes a conta<br />7. Sistema exibe Termos de Uso e solicita aprovação |
| 8. Confere os termos, realiza aprovação e submete todos os dados | 9. Sistema valida e armazena os dados<br />10. Sistema envia email com um prazo de resposta para total aceitação |



| Fluxo Alternativo - Passo 1              | Provedor já cadastrado |
| ---------------------------------------- | ---------------------- |
| Ações do Ator                            | Ações do Sistema       |
| 2. Executa Caso de Uso "Manter Cadastro" |                        |



| Fluxo de Exceção - Passo 3 | Dados informados Incorretamente                        |
| -------------------------- | ------------------------------------------------------ |
| Ações do Ator              | Ações do Sistema                                       |
|                            | 4. Sistema fornece feedback sobre os campos incorretos |
| 5. Retorna ao Passo 2      |                                                        |



| Fluxo de Exceção - Passo 6 | Informações de Conta Inválidas                         |
| -------------------------- | ------------------------------------------------------ |
| Ações do Ator              | Ações do Sistema                                       |
|                            | 7. Sistema fornece feedback sobre os campos incorretos |
| 8. Retorna ao Passo 5      |                                                        |



| Fluxo de Exceção - Passo 9 | Formulário submetido sem aceitar Termos                      |
| -------------------------- | ------------------------------------------------------------ |
| Ações do Ator              | Ações do Sistema                                             |
|                            | 10. Sistema fornece feedback sobre a ausência de confirmação |
| 11. Retorna ao Passo 7     |                                                              |


# Orçar serviço
| Identificador |  UC003 |
| ------------------- | ----------------------------------------------------------------------------------- |
| Ator Principal | Cliente
| Resumo | O cliente contrata o serviço prestado pelo provedor, o que inclui planejar a execução do mesmo.
| Complexidade | Baixa
| Restrições/Validações | RF5
| Pré-condições |  A lista de serviços ofertados deve estar disponível para ser vista por este usuário.
| Pós-condições | O provedor deve confirmar a execução do serviço solicitado
| Inclusão | Planejar execução do serviço
| Inclusão | Não há
----------------------------------------------------

| Fluxo Principal |   |
| ------------------------------------------ | -------------------------------------------------------------- |
| 1. O usuário solicita o serviço oferecido | 2. O sistema avisa o provedor da solicitação do seu serviço
| 3. O Sistema aguarda a resposta do Provedor | 4. O Provedor confirma a execução do serviço
| 5. O sistema gera um contrato, garantindo a prestação do serviço e pagamento dos custos. | 6. O usuário planeja a execução do serviço.
| 7. O sistema altera a ordem e o intervalo de tempo das ações a serem executadas no serviço | 8. O serviço é finalizado 
| 9. O sistema altera o status do serviço para "finalizado".
------------------------------------------------------



| Fluxo Alternativo |   |
| ------------------------------------------- | ---------------------------------------------------------- |
| 1. O usuário solicita o serviço oferecido | 2. O sistema avisa o provedor da solicitação do seu serviço
| 3. O sistema aguarda a confirmação do Provedor | 4. O Provedor não confirma a execução do serviço | 5. O sistema não altera os dados do serviço em questão


