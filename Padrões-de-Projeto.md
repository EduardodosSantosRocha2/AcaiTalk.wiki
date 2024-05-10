# Apresentação dos padrões de projetos usados

## Factory
Implementamos o padrão Factory para simplificar a criação dos quatro tipos de açaí de nossa loja, que variam conforme o tamanho (small, medium, large e extra large). Com esse padrão de projeto, centralizamos o processo de criação dos objetos em um único lugar e quando o cliente escolhe um determinado tamanho de açaí basta percorrer o código da fábrica e o açaí é criado. O uso do Factory é muito importante para garantir a eficiência, consistência e organização no processo de criar os açaís, ao organizar a lógica de criação de todos os tamanhos em um mesmo lugar em vez de espalhar o código por diversas partes do projeto. Isso simplifica o código deixando-o mais fácil de entender e manter, além de estar aberto a extensões no futuro caso a loja decida vender um novo tamanho basta adicioná-lo na fábrica.


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223692368889249943/a_resized.JPG?ex=663fb153&is=663e5fd3&hm=bbfc26ae50350a89666b859a11db98b957bd1afe9566c5013bf325a235b1607f&" alt="Diagrama Factory"/>
</p>


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223693116645703813/factoryAcaiStore1_resized_1.png?ex=663fb206&is=663e6086&hm=af1708e8effaa618a775dd8b46bcfeb64f56a177725d60edfd11fca6e688005e&" alt="TrechoCodigoFactory"/>
</p>

## Singleton
O padrão de projeto Singleton garante uma única instância para a loja, assegurando a centralização e consistência das informações em toda a aplicação.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223699454088187998/aaaaa_resized.png?ex=663fb7ed&is=663e666d&hm=2117c28dd4fa88f657c2cdc76951bdfdb9d54f99de882f7ba5ba49d816e60543&" alt="Diagrama Singleton" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223700059313410088/SingletonAcaiStore1_resized.png?ex=663fb87d&is=663e66fd&hm=c8fb67bafe1f15a9751951c43b4a790c4f86c97e9d412923bfc598300ae27c05&" alt="TrechoCodigoSingleton" />
</p>

## Decorator
O padrão Decorator permite adicionar ingredientes extras nos produtos de nossa loja, como granola, frutas e cobertura. Isso significa que podemos criar diferentes combinações de açaí conforme o pedido de cada cliente.
Além disso, o Decorator nos possibilita ajustar a descrição e o preço de cada produto conforme os extras vão sendo adicionados no produto, garantindo que o cliente saiba exatamente o que está sendo adicionado e quanto custa cada personalização.

Esse método para adicionar ingredientes também mantém o nosso código flexível para extensões no futuro (caso exista a inclusão de novos ingredientes não é necessário modificar o código atual, apenas estender a classe AcaiDecorator e criar a classe do novo ingrediente).

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223731868873265204/12a17ced-1b79-4d0c-9dbc-6169fee15eba.jpg?ex=663f2d5d&is=663ddbdd&hm=abb4aa0c5cdd06ddc2f71ece9b27a9ef9da22b873dc79e8cd00d533a787f9eed&" alt="DiagramaDecorator"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223733652278743080/decorator.png?ex=663f2f06&is=663ddd86&hm=cabb8657dab40484a37bf2741c8877b2baee54f326e00bad434f00778f1b1a7f&" alt="TrechoCodigoDecorator" width="900" height="700"/>
</p>

## Fachada
Utilizamos a Fachada para evitar a repetição de código e tornar nosso processo mais eficiente, pois percebemos que todos os itens possuem etapas comuns, independente do tamanho. Sendo assim, criamos uma fachada que possui o método ReadyRequest que simula o pedido, e dentro dele está a chamada aos métodos de produzir, embalar e precificar os produtos.

Dessa forma, o pedido é feito de forma consistente e padronizada para todos os produtos, economizando tempo e recursos e fornece uma interface simplificada e unificada, ao encapsular grande parte da complexidade do sistema.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223734335459299440/fachada.JPG?ex=663f2fa9&is=663dde29&hm=5b2f857a25cddcaa76b7521510e3a439ff63554b5c6427ad9f5801398cd64b03&" alt="DiagramaFachada"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223734971219574915/facade.png?ex=663f3041&is=663ddec1&hm=3443db45247683db1bbdc3f810af14fb743ddfd8a0e8a0b3e0cc9c4f248f96f5&" alt="TrechoCodigoFachada" width="900" height="700"/>
</p>

## Observer
Quando acontecer algum evento comemorativo na loja de açaí, o padrão observer consegue emitir alerta para os observadores caso existam atualizações. 
Usamos o padrão de projeto Observer para lidar com eventos comemorativos que acontecem em nossa loja de açaí. Esse padrão possibilita ao sistema enviar alerta aos observadores sempre que o sujeito é alterado.

No nosso código, o sujeito é um evento Comemorativo (do tipo EventoComemorativo) e o observador é o Instagram, então sempre que alguma propriedade do evento Comemorativo (nome, data e desconto) é adicionada ou atualizada, o observador é notificado e cria um post com esses dados no Instagram.
Isso proporciona uma maneira eficiente de manter nossos clientes informados sobre eventos especiais e promoções que acontecerão em nossa loja. 


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223735840908513310/cec5b92a-7c0d-4cf6-b89e-817f8cc6545f.jpg?ex=663f3110&is=663ddf90&hm=0d0f2eaca3a9b36fd57f18cae2a11019b7715ffb53a6f9beaca52803a1be6543&" alt="DiagramaObserver"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223737051762131024/obsever.png?ex=663f3231&is=663de0b1&hm=f2eaccc477f5dba68e6a76269dab5655da4738ffb94e68429131a6a12aa32e52&" alt="TrechoCodigoObserver" width="900" height="700"/>
</p>
