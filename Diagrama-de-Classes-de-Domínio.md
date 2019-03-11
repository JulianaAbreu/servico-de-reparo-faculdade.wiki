<a href="https://imgur.com/OsFgCkK"><img src="https://i.imgur.com/OsFgCkK.jpg" title="source: imgur.com" /></a>

# Padrões de Análise Utilizados

### Party (Usuário): 
Generalizando os usuários do sistema, do cliente ao provedor, para reunir as características comuns dos mesmos.

### Quantity (Quantidade): 
Utilizado para padronizar as alocações de recurso e valores de pagamento de um serviço. A classe agrega o atributo que define valor a ser considerado e a unidade a qual o mesmo está relacionado. 

### Range (Ação, IntervaloTempo):  
Cada atividade a ser executada pelo provedor tem o seu período de execução acompanhado através do sistema. As classes Ação e IntervaloTempo se relacionam determinando o inicio e o fim de uma ação proposta e a dependência entre todas estas ações.

### Contract (Pedido): 
Quando uma demanda de um usuário solicitante é atendida por um provedor, um contrato é gerado para garantir a prestação do serviço e pagamento dos custos do mesmo. 


### Plan (PlanoExecução): 
Um Serviço é composto por um conjunto de ações a serem realizadas para o cliente final. O Plano de Execução determina a ordem e o intervalo de tempo das mesmas de acordo com suas dependências.

### Resouce Allocation(Recurso): 
Para a realização de uma ação proposta, recursos são alocados e utilizados. A classe Recurso apresenta o tipo empregado e se relaciona com o padrão Quantity para demonstrar quanto e em qual medida foi utilizado.


### Account (Ação):

