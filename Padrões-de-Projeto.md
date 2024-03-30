### Abaixo será apresentado os padrões de projetos usados

## Factory
Implementamos o padrão Factory para simplificar a criação dos quatro tipos de açaí de nossa loja, que variam conforme o tamanho (small, medium, large e extra large).Com esse padrão de projeto, centralizamos o processo de criação dos objetos em um único lugar e quando o cliente escolhe um determinado tamanho de açaí basta percorrer o código da fábrica e o açaí é criado. O uso do Factory é muito importante para garantir a eficiência, consistência e organização no processo de criar os açaís, pois organiza a lógica de criação de todos os tamanhos em um mesmo lugar em vez de espalhar o código por diversas partes do projeto. Isso simplifica o código deixando-o mais fácil de entender e manter, além de estar aberto a extensões no futuro caso a loja decida vender um novo tamanho basta adicioná-lo dentro da fábrica.


<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223692368889249943/a_resized.JPG?ex=661ac753&is=66085253&hm=54b4323b729d08f4e384ee19967912b4b9249035107202c16acefbbdf43d2beb&" alt="Diagrama Factory" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223693116645703813/factoryAcaiStore1_resized_1.png?ex=661ac806&is=66085306&hm=e259413adca28155f19114aa6db0e521d5bd95c583f505615a71b678a4c5feac&" alt="TrechoCodigoFactory" />
</p>

## Singleton
Como nossa loja possui 4 tamanhos de açaí, o padrão de projeto Singleton permite garantir que será criada apenas uma instância para cada tamanho disponível, ou seja, independente do tamanho escolhido pelo cliente, o sistema terá apenas uma instância que corresponde a esse tamanho de açaí. Isso garante a consistência no processo de produção, garantindo que cada tamanho oferecido aos clientes seja único e de alta qualidade.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223699454088187998/aaaaa_resized.png?ex=661acded&is=660858ed&hm=fd06802ee517c59024609bc9d136aacdeea54e6238e1bdc8393dfe2b9dfb7682&" alt="Diagrama Singleton" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223700059313410088/SingletonAcaiStore1_resized.png?ex=661ace7d&is=6608597d&hm=e7154d379bd642da723e8c52852e06abb8192f349d4845adcfcaecb57b7afcd8&" alt="TrechoCodigoSingleton" />
</p>

## Decorator
O padrão Decorator permite adicionar ingredientes extras nos produtos de nossa loja, como granola, frutas e cobertura. Isso significa que podemos criar diferentes combinações de açaí de acordo com o pedido de cada cliente.
Além disso, o Decorator nos possibilita ajustar a descrição e o preço de cada produto conforme os extras vão sendo adicionados no produto, garantindo que o cliente saiba exatamente o que está sendo adicionado e quanto custa cada personalização.
Esse método para adicionar ingredientes também mantém o nosso código flexível para extensões no futuro (caso exista a inclusão de novos ingredientes não é necessário modificar o código atual, apenas estender a classe AcaiDecorator e criar a classe do novo ingrediente).

<p align="center">
    <img src="" />
</p>

<p align="center">
    <img src="" alt="TrechoCodigoDecorator" />
</p>

## Fachada
Utilizamos a Fachada para evitar a repetição de código e tornar nosso processo mais eficiente, pois percebemos que todos os itens possuem etapas comuns, independente do tamanho. Sendo assim, criamos uma fachada que possui o método ReadyRequest que simula o pedido, e dentro dele está a chamada aos métodos de produzir, embalar e precificar os produtos.
Dessa forma, o pedido é feito de forma consistente e padronizada para todos os produtos, economizando tempo e recursos e fornece uma interface simplificada e unificada, ao encapsular grande parte da complexidade do sistema.

<p align="center">
    <img src="" alt="DiagramaFachada"/>
</p>

<p align="center">
    <img src="" alt="TrechoCodigoFachada" />
</p>
