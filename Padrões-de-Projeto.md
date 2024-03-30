### Abaixo será apresentado os padrões de projetos usados

## Factory
Implementamos o padrão de design Factory para simplificar a criação dos quatro tipos de açaí, os quais variam de acordo com o tamanho. Com a Factory, centralizamos esse processo de criação em um único lugar. Isso significa que, em vez de espalhar a lógica de criação em diferentes partes do código, podemos reunir tudo em uma fábrica dedicada. Assim, quando um cliente solicita um determinado tamanho de açaí, nossa Factory entra em ação, produzindo o tipo correspondente de açaí de forma eficiente e consistente. Isso não apenas simplifica nosso código, tornando-o mais fácil de entender e manter, mas também nos permite escalar facilmente, caso queiramos adicionar novos tipos de açaí no futuro. Em resumo, o padrão Factory é a chave para garantir uma produção eficiente e organizada dos diferentes tipos de açaí em nossa loja.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223692368889249943/a_resized.JPG?ex=661ac753&is=66085253&hm=54b4323b729d08f4e384ee19967912b4b9249035107202c16acefbbdf43d2beb&" alt="Diagrama Factory" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223693116645703813/factoryAcaiStore1_resized_1.png?ex=661ac806&is=66085306&hm=e259413adca28155f19114aa6db0e521d5bd95c583f505615a71b678a4c5feac&" alt="TrechoCodigoFactory" />
</p>

## Singleton
O padrão de design Singleton é uma ferramenta vital em nossa loja de açaí, especialmente quando se trata de gerenciar diferentes tamanhos. Ele nos permite garantir que tenhamos apenas uma instância de cada tipo de açaí para cada tamanho disponível. Isso significa que, independentemente do tamanho escolhido pelo cliente, teremos apenas uma instância desse tipo de açaí em nosso sistema. Essa abordagem nos ajuda a manter a consistência em nosso estoque e processos de produção, garantindo que cada tamanho oferecido aos nossos clientes seja único e de alta qualidade. Em suma, o padrão Singleton 
nos permite gerenciar eficientemente a relação entre tipos e tamanhos de açaí em nossa loja, garantindo uma experiência consistente para nossos clientes.

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223699454088187998/aaaaa_resized.png?ex=661acded&is=660858ed&hm=fd06802ee517c59024609bc9d136aacdeea54e6238e1bdc8393dfe2b9dfb7682&" alt="Diagrama Singleton" />
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223700059313410088/SingletonAcaiStore1_resized.png?ex=661ace7d&is=6608597d&hm=e7154d379bd642da723e8c52852e06abb8192f349d4845adcfcaecb57b7afcd8&" alt="TrechoCodigoSingleton" />
</p>

## Decorator
O padrão de design Decorator é como uma ferramenta mágica que usamos em nossa loja de açaí. Ele nos permite adicionar ingredientes extras, como cobertura, frutas e granola, aos nossos produtos de forma fácil e flexível. Isso significa que podemos criar diferentes combinações de açaí com sabores únicos para nossos clientes. Além disso, o Decorator nos permite ajustar o preço e a descrição de cada produto conforme adicionamos esses extras. É como se estivéssemos montando um quebra-cabeça de sabores, onde cada peça adicional torna a experiência do cliente ainda mais deliciosa e personalizada.

<p align="center">
    <img src="" />
</p>

<p align="center">
    <img src="" alt="TrechoCodigoDecorator" />
</p>