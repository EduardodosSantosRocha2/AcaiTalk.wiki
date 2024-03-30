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

