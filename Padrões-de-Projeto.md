### Abaixo será apresentado os padrões de projetos usados

## Factory
Implementamos o padrão Factory para simplificar a criação dos quatro tipos de açaí de nossa loja, que variam conforme o tamanho (small, medium, large e extra large).Com esse padrão de projeto, centralizamos o processo de criação dos objetos em um único lugar e quando o cliente escolhe um determinado tamanho de açaí basta percorrer o código da fábrica e o açaí é criado. O uso do Factory é muito importante para garantir a eficiência, consistência e organização no processo de criar os açaís, pois organiza a lógica de criação de todos os tamanhos em um mesmo lugar em vez de espalhar o código por diversas partes do projeto. Isso simplifica o código deixando-o mais fácil de entender e manter, além de estar aberto a extensões no futuro caso a loja decida vender um novo tamanho basta adicioná-lo dentro da fábrica.


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223735133585150153/image_3.png?ex=661aef27&is=66087a27&hm=7a5d76d300590bbd078642eca88b0a89ddae41ca5097222f34cc6254b56fcf81&" alt="Diagrama Factory"/>
</p>


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223735454927421611/factory.png?ex=661aef74&is=66087a74&hm=10c3f29720419e6da76a0cdf55bc7b679b9b925b15ef5c9651f87404131cf837&" alt="TrechoCodigoFactory" width="900" height="700"/>
</p>

## Singleton
Como nossa loja possui 4 tamanhos de açaí, o padrão de projeto Singleton permite garantir que será criada apenas uma instância para cada tamanho disponível, ou seja, independente do tamanho escolhido pelo cliente, o sistema terá apenas uma instância que corresponde a esse tamanho de açaí. Isso garante a consistência no processo de produção, garantindo que cada tamanho oferecido aos clientes seja único e de alta qualidade.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223733881782538360/aaaaa.png?ex=661aedfd&is=660878fd&hm=ae2c95b4e6deb664b4349553223580b2ea7c5c6b501e84a708b94b101735628f&" alt="Diagrama Singleton" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223734127866675301/SingletonAcaiStore1.png?ex=661aee37&is=66087937&hm=3dfbc168d32f560ab16cae83a144d52d23134607565087db4ea4df891109e75f&" alt="TrechoCodigoSingleton" width="900" height="700"/>
</p>

## Decorator
O padrão Decorator permite adicionar ingredientes extras nos produtos de nossa loja, como granola, frutas e cobertura. Isso significa que podemos criar diferentes combinações de açaí de acordo com o pedido de cada cliente.
Além disso, o Decorator nos possibilita ajustar a descrição e o preço de cada produto conforme os extras vão sendo adicionados no produto, garantindo que o cliente saiba exatamente o que está sendo adicionado e quanto custa cada personalização.
Esse método para adicionar ingredientes também mantém o nosso código flexível para extensões no futuro (caso exista a inclusão de novos ingredientes não é necessário modificar o código atual, apenas estender a classe AcaiDecorator e criar a classe do novo ingrediente).

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223731868873265204/12a17ced-1b79-4d0c-9dbc-6169fee15eba.jpg?ex=661aec1d&is=6608771d&hm=9271da6da037fb74ab358fda5b45ffc09e9f7f6f92d091bff9f439d074e4c17c&" alt="DiagramaDecorator"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223733652278743080/decorator.png?ex=661aedc6&is=660878c6&hm=1bbb9335d90191417588315df5ff53268161125c6a9cc6fe3a9a1df5d5abbe4e&" alt="TrechoCodigoDecorator" width="900" height="700"/>
</p>

## Fachada
Utilizamos a Fachada para evitar a repetição de código e tornar nosso processo mais eficiente, pois percebemos que todos os itens possuem etapas comuns, independente do tamanho. Sendo assim, criamos uma fachada que possui o método ReadyRequest que simula o pedido, e dentro dele está a chamada aos métodos de produzir, embalar e precificar os produtos.
Dessa forma, o pedido é feito de forma consistente e padronizada para todos os produtos, economizando tempo e recursos e fornece uma interface simplificada e unificada, ao encapsular grande parte da complexidade do sistema.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223734335459299440/fachada.JPG?ex=661aee69&is=66087969&hm=158a0b872b70e8201b4fccd4fde257eb7a6c1a49652649ea1fcd95c71df93865&" alt="DiagramaFachada"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223734971219574915/facade.png?ex=661aef01&is=66087a01&hm=47da6f7effc4a8773ab8d19e60393e86da4ea1e8677b246760b67fa0cd2c6d45&" alt="TrechoCodigoFachada" width="900" height="700"/>
</p>

## Observer
Quando acontecer algum evento comemorativo na loja de açaí, o padrão visitor consegue emitir alerta para os observadores caso existam atualizações. 
Usamos o padrão de projeto Visitor para lidar com eventos comemorativos que acontecem em nossa loja de açaí. Esse padrão possibilita ao sistema enviar alerta aos observadores sempre que o sujeito é alterado.
No nosso código, o sujeito é um eventoComemorativo (do tipo EventoComemorativo) e o observador é o Instagram, então sempre que alguma propriedade do eventoComemorativo (nome, data e desconto) é adicionada ou atualizada, o observador é notificado e cria um post com esses dados no Instagram.
Isso proporciona uma maneira eficiente de manter nossos clientes informados sobre eventos especiais e promoções que acontecerão em nossa loja. 


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223735840908513310/cec5b92a-7c0d-4cf6-b89e-817f8cc6545f.jpg?ex=661aefd0&is=66087ad0&hm=eb29fd9002a77937f7764adcae4ca75212b6e5922fb3bec47a87096ba5026bc5&" alt="DiagramaObserver"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223737051762131024/obsever.png?ex=661af0f1&is=66087bf1&hm=ce649519b6b7bae76fb69b8490129ee5d1e39bee80f8482089ce178b2ce9bbf5&" alt="TrechoCodigoObserver" width="900" height="700"/>
</p>
