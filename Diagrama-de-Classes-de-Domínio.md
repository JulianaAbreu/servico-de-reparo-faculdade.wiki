<a href="https://imgur.com/OsFgCkK"><img src="https://i.imgur.com/OsFgCkK.jpg" title="source: imgur.com" /></a>

# Padrões de Análise Utilizados

### Party (Usuário): 
Generalizando os usuários do sistema, do cliente ao provedor, para reunir as características comuns entre eles.


### Quantity (Quantidade): 
Utilizado para padronizar as alocações de recurso e valores referentes ao pagamento de um serviço. A classe agrega o atributo que define valor a ser considerado e a unidade a qual este está relacionado. 


### Range (Ação, IntervaloTempo):  
Cada atividade a ser executada pelo provedor tem o seu período de execução acompanhado através do sistema. As classes Ação e IntervaloTempo se relacionam determinando o intervalo de inicio e fim de uma ação proposta e a dependência entre todas estas ações.


### Contract (Pedido): 
Quando a solicitação demandada por um usuário é atendida por um provedor, um contrato é gerado para garantir a prestação do serviço e pagamento dos custos do mesmo. 


### Plan (PlanoExecução): 
Um Serviço é composto por um conjunto de ações a serem realizadas para o cliente final. O Plano de Execução determina a ordem e o intervalo de tempo das mesmas de acordo com suas dependências.


### Resouce Allocation (Recurso): 
Para a realização de uma ação proposta, recursos necessários são alocados e utilizados. A classe Recurso apresenta o tipo empregado e se relaciona com o padrão Quantity para demonstrar quanto e em qual medida será consumido.


### Account (Ação, Status):
A fim de que o cliente possa obter informações a respeito de seu pedido, o sistema armazena um Status sobre aquele contrato. Cada ação efetuada pode, ou não, fazer alterações nesse estado. O registro dessas ações é armazenado para possíveis consultas. Essa funcionalidade faz um paralelo com o padrão Account, que além de armazenar o montante presente em uma conta bancária, armazena também logs a respeito de saques e depósitos para consulta futura.
