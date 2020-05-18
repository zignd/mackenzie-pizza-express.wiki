# Diagrama de Classes

![a...](https://i.imgur.com/UofH7Zu.png)

# Dicionário de Dados

**Pedido**: representa um pedido feito por um cliente ou por um atendente em nome de um cliente por telefone.

**Cliente**: representa um cliente dentro do sistema, agrupa as informações necessárias para associar um pedido a um cliente e para realizar a entrega.

**Franquia**: representa uma franquia da pizzaria, agrupa informações importantes para a identificação da melhor franquia para preparar e entregar o pedido.

**ItemPedido**: representa um item em um pedido, um pedido pode ser composto de pizzas, sobremesas e bebidas, é nessa classe que iremos referenciar qual o item e sua quantidade, além também de calcular seu valor.

**Item**: representa um item oferecido pela pizzaria, esses itens possuem nome, valor unitário, e um indicador se estão ou não no cardápio. É uma classe base para a implementação de itens específicos.

**Pizza**: representa uma pizza oferecida pela pizzaria, é implementada herdando de Item e possui informações de tipo de massa e se é metade ou não, a indicação de ser metade é utilizada quando o cliente solicita dois sabores numa mesma pizza, nesse caso uma instância dessa classe será acompanhada por outra representando a outra metade.

**Sobremesa**: representa uma sobremesa oferecida pela pizzaria, é implementada herdando de Item e possui a informação adicional de tamanho.

**Bebida**: representa uma bebida, é implementado herdando de Item, e pode ter tamanhos diferentes, no caso representado pelo atributo litros.