# Diagrama de Classes

![a...](https://i.imgur.com/DxwvddP.png)

# Dicionário de Dados

**Pedido**: representa um pedido feito por um cliente ou por um atendente em nome de um cliente por telefone.

**Cliente**: representa um cliente dentro do sistema, agrupa as informações necessárias para associar um pedido a um cliente e para realizar a entrega.

**Franquia**: representa uma franquia da pizzaria, agrupa informações importantes para a identificação da melhor franquia para preparar e entregar o pedido.

**Entregador**: representa um entregador de uma franquia.

**Cardapio**: representa um cardápio dentro do sistema, é possível existir mais de um cardápio registrado, para datas especiais.

**ItemCardapio**: representa um item no cardápio, aqui apenas o valor é associado, pois valores de um mesmo produto podem variar de cardápio para cardápio.

**ItemPedido**: representa um item em um pedido, aqui teremos a quantidade desse item no pedido e o valor total calculado.

**Item**: representa um item oferecido pela pizzaria, existem atualmente três tipos de itens oferecidos que são detalhados nas próximas seções, aqui teremos apenas a informação de nome.

**Pizza**: representa uma pizza oferecida pela pizzaria e possui informações de tipo de massa e se é metade ou não, a indicação de ser metade é utilizada quando o cliente solicita dois sabores numa mesma pizza, nesse caso uma instância dessa classe será acompanhada por outra representando a outra metade. O sabor é expresso utilizando o campo nome herdado da classe pai, Item.

**Sobremesa**: representa uma sobremesa oferecida pela pizzaria, é implementada herdando de Item e possui a informação adicional de tamanho.

**Bebida**: representa uma bebida, é implementado herdando de Item, e pode ter tamanhos diferentes, no caso representado pelo atributo litros.

**Entrega**: representa uma entrega relacionada a um pedido. Contém informações que ajudam a manter o controle de status, quem é o entregador e por quem o entregador deverá chamar para entregar o pedido.

**Endereço**: representa um endereço completo, é utilizado pela Entrega e pelo Cliente.