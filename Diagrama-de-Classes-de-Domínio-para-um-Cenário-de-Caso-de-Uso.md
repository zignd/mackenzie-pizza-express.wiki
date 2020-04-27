# Diagrama de Classes

![a...](https://i.imgur.com/rgQCM7Q.png)

# Dicionário de Dados

**Classe Pedido**: representa um pedido que o cliente faz ou requisita ao atendente – não representa o conteúdo do pedido. Este pedido vai ser preparado ser entregado por uma filial da firma. Por isso, os relacionamentos com as classes Cliente e Filial. Os atributos dessas classe são o status do pedido, a data\Hora da criação, o alteraStatus do pedido e o calculaValorTotal referente ao preço, sendo esse últimos dois, atributos públicos, ou seja, que podem ser acessados e mudados com mais facilidade.

**Classe Pedido**: representa o cliente que vai fazer um pedido. Este cliente vai ser atendido por um atendente. Por isso, essa classe tem relacionamento com a classe Pedido. Os atributos dela são o nome de uma instância de Cliente, seu CPF, seu telefone e seu endereço, sendo esses atributos importantes na identificação do cliente quando este faz um pedido.

**Classe Filial**: representa uma filial da firma Pizza Express. Quando um cliente faz um pedido, este pedido vai ser direcionado a uma filial para ser preparado e depois entregue. Essa classe tem relação com a classe Pedido. Seus atributos são o endereço dessa instância de Filial e seu região de Cobertura de entrega, para dependendo de onde o cliente quer que seja entregue o pedido, uma certa filial irá realizar o trabalho.

**Classe ItemPedido**: representa o conteúdo do pedido. Essa classe se relaciona com a classe Pedido por seu o “Item(conteúdo)” da classe Pedido. Os atributos dessa classe são a quantidade e o valor unitário do certo item requisitado. Outro atributo, este público, é o calcularValor, referindo-se ao preço. Esta classe é uma generalização das classes Pizza e Bebida, que herdam os atributos desta classe ItemPedido.

**Classe Pizza**: é uma herança da classe ItemPedido, ou seja, herda os atributos da classe acima. Além desses atributos, ela possui os atributos Sabor e tipoMassa, que são só dessa classe Pizza. Estes são atributos privados, ou seja, que não podem ser acessados e mudados facilmente.

**Classe Bebida**: é outra herança da classe ItemPedido, ou seja, também herda os atributos da classe de cima e além desses, possui seus atributos próprios nome e litros, que são apenas dessa classe Bebida. Estes são atributos privados, ou seja, que não podem ser acessados e mudados facilmente.

**Classe Sobremesa**: é outra herança da classe ItemPedido, ou seja, também herda os atributos da classe acima e além disso, possui os seus próprios atributos que são nome e tamanho, que estão apenas na classe Sobremesa. Esses são atributos privados, ou seja, que não podem ser facilmente acessados e mudados.