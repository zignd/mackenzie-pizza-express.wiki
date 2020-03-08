# Análise inicial do projeto

Os objetivos do desenvolvimento desse projeto são: otimizar o tempo de entrega ao ponto de possibilitarmos a entrega dos pedidos dentro 10 ou 15 minutos; realizar automaticamente a tomada de decisão sobre para qual fábrica enviar o pedido baseando-se na distância até o cliente e no seu estoque; possibilitar a análise de desempenho de funcionários, franquias e entregadores, assim como também avaliações dos clientes; identificar previamente a necessidade de repor o estoque para evitar que determinada fábrica fique impossibilitada de processar pedidos; enviar todos as informações de pedidos e de pagamento para o sistema do setor Financeiro. Para a realização desse objetivo teremos novas fábricas em locais estratégicos onde queremos otimizar a entrega para o novo tempo máximo.

Vale observar também que essas fábricas deverão entregar em no máximo 15 minutos para qualquer pedido feito dentro de uma região de atendimento rápido demarcada geograficamente ao redor dessas fábricas. Por esse motivo o sistema principal deverá rotear o pedido de pizza para a fábrica que estiver mais próxima da localização do cliente (com base na sua latitude e longitude) e esse cliente estará elegível para a entrega de no máximo 15 minutos se sua localização estiver dentro da região de atendimento rápido da fábrica escolhida. É preciso definir também qual a distância máxima que um cliente pode estar da região de atendimento rápido de uma fábrica, nesses casos o cliente não poderá fazer o pedido.

Um ponto que não foi explorado na entrevista e nem do documento de contexto do problema, é com relação ao pagamento do pedido. Atualmente no negócio o pagamento é feito na entrega do pedido de acordo com o diagrama, mas existe a possibilidade de implementar uma função de pagamento online antes da entrega. Será que o desejado seriam os dois métodos de pagamento, ou apenas um? E se for apenas um, qual dos dois, pagamento na entrega ou online?

## Os sistemas

Haverão dois sistemas, resumidamente um principalmente acessado pelos clientes e atendentes, será responsável pela criação e gerenciamento dos pedidos, e o outro será utilizado dentro das fábricas e deverá auxiliar na fabricação do pedido assim como também na atualização dos status de cada pedido para que clientes e atendentes no outro sistema tenham acesso quando desejarem.

### Sistema 1

O primeiro sistema deverá possuir as seguintes responsabilidades:
* Possuir interface para que o cliente possa fazer seu pedido online, mas também uma interface para que os atendentes que recebem pedidos por telefone, possam cadastra-los no mesmo sistema;
* Possibilitar que os clientes consultem o status dos seus pedidos sem a necessidade de entrar em contato com o atendimento;
* Rotear o pedido para uma fábrica baseando-se nas restrições (resumidamente distância e estoque);
* Oferecer as análises desejadas pelo contratante em cima das informações que serão armazenadas;
* Enviar para o sistema do setor Financeiro as informações de pedidos e de pagamentos;
* Gerenciar os estoques das fábricas para evitar que problemas na produção dos pedidos.

### Sistema 2

O segundo sistema deverá possuir as seguintes responsabilidades:
* Receber pedidos;
* Registrar o que foi utilizado na produção dos pedidos para que seja descontado do estoque;
* Atualização do status dos pedidos;
* Delegar pedidos prontos para serem entregues por entregadores disponíveis;
* Registrar informações de pagamento quando o pagamento for realizado na entrega.