# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/09/2018|1.0|Regras de Negócio|Alex, Bruno,  Fabrício e Ketlyn
## 1. Regras de Negócio
  
### RNG001  
Somente funcionários devem acessar o sistema.

 - Funcionários podem ter funções diferentes
 - O gerente deve ter todas as funções

### RNG002  
Um pedido deve ser aceito pelo barista.

 - Barista deve verificar a disponibilidade de ingredientes antes de aceitar um pedido

### RNG003
As comandas só podem ser cadastradas e alteradas pelo gerente

 - Cada comanda deve ter um identificador único

### RNG004
Todo funcionário pode fazer um pedido mas apenas o barista pode preparar o pedido

***

## 2. Mensagens do Sistema  

### MSG001:  
Email ou senha inválidos [**Erro**]  
### MSG002:  
Pedido Realizado [**Notificação**]  
### MSG003:  
Pedido X pronto [**Alerta**] 