# Dicionário de dados

## Atores

1. Cliente: Faz pedidos de pizza ou verifica status dos seus pedidos

2. Atendente: Realiza atendimento pelo telefone para realizar operações para o cliente em seu nome e tirar dúvidas

3. Pizzaiolo: Prepara os pedidos dos clientes

4. Entregador: Entrega os pedidos aos clientes

5. Financeiro: Sistema externo que é responsável por manter controle dos pedidos e pagamentos

6. Gerente: Gerencia todas as fábricas e verifica relatórios pelo sistema

## Usos

1. Cliente

   1.1. Fazer pedido

   1.2. Verificar status do pedido

2. Atendente

   2.1. Fazer pedido para o cliente (includes 1.1)

   2.2. Verificar status do pedido para o cliente (includes 1.2)

3. Pizzaiolo

   3.1. Pegar pedido para preparar

   3.2. Disponibilizar pedido para o entregador

4. Entregador

   4.1. Pegar pedido para entregar
   
   4.2. Registrar pagamento

   4.3. Finalizar o pedido

5. Financeiro

   5.1. Receber registros de pedidos realizados

   5.2. Receber registros de pagamento
   
6. Gerente

   6.1. Visualizar relatórios de análise de desempenho (fábricas e funcionários)

# Diagrama

![Diagram de Casos de Uso](https://i.imgur.com/fp6zEi0.jpg)