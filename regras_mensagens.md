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
Quando um pedido for realizado deve seguir uma sequencia de passos.

 - Ser requerido ao garçom
 - Ser encaminhado para o preparo
 - Ser entregue ao cliente
 - Ser inserido na comanda
 - O gerente deve ter todas as funções 


***

## 2. Mensagens do Sistema  

### MSG001:  
Email ou senha inválidos [**Erro**]  
### MSG002:  
Pedido Realizado [**Notificação**]  
### MSG003:  
Pedido X pronto [**Alerta**] 