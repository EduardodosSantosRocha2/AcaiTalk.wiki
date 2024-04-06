## Princípio da Segregação de Interfaces:
Esse princípio da segregação de interfaces é muito importante, pois preza que as interfaces devem ser separadas para que os clientes dependam apenas dos métodos que precisem, promovendo coesão e fazendo com que as classes não dependam de funcionalidades que não são úteis para elas.

No nosso projeto de sistema da loja que gerencia a loja de açaí, aplicamos esse princípio visando garantir que cada parte do sistema tenha acesso apenas ao que é necessário a ela. Temos as interfaces IAcai (que possui os métodos relacionados ao açaí) e IAcaiMaker (para ser acessado apenas pelo Singleton e pela Factory, que em conjunto fazem a produção do açaí).

<p align="center">
    <img src="https://media.discordapp.net/attachments/1225940923079458910/1225991146564620399/Iacai.png?ex=6623243b&is=6610af3b&hm=ff49695d492cdd68005be14bb78f0ffa7c26cc55aeb93af8fd096ac9bc4c3171&=&format=webp&quality=lossless&width=600&height=469" alt="Classe IAcai"/>
</p>

<p align="center">
    <img src="https://media.discordapp.net/attachments/1225940923079458910/1225991146862284821/IacaiMaker.png?ex=6623243b&is=6610af3b&hm=59f2602e3064718e92c76b9d5a648fbc0a0045a5a9ca5d70a1e1791ab8c754d3&=&format=webp&quality=lossless&width=600&height=273" alt="TrechoCodigoFactory" />
</p>

## Princípio da Responsabilidade Única: 
O Princípio da Responsabilidade Única também é muito importante no desenvolvimento de um software, pois garante que cada classe terá apenas uma responsabilidade, tornando o código mais organizado, de fácil compreensão e manutenção, pois se estiver dividido em partes basta atualizar aquela parte específica.

Dividimos o nosso projeto em várias classes com métodos específicos para cada uma delas, para garantir a melhor compreensão do código e fácil manutenção caso necessário. Por exemplo, temos classes separadas para implementar os padrões de projeto Decorator, Observer, Singleton e Template, como é possível perceber na classe Factory(AcaiStore1) e Observer(Instagram).

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223735454927421611/factory.png?ex=661aef74&is=66087a74&hm=10c3f29720419e6da76a0cdf55bc7b679b9b925b15ef5c9651f87404131cf837&" alt="TrechoCodigoFactory" width="600" height="467"/>
</p>

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1223744634967035965/instagram1.png?ex=661af801&is=66088301&hm=b6cf213a0f5220167dd5641722279faa00c6af1dea65116ef0e11960d7fc69e0&" alt="TrechoCodigoInstagram" width="600" height="467"/>
</p>



## Demeter 
O Princípio de Demeter diz que um objeto deve ter conhecimento limitado sobre os outros objetos, ou seja, deve desempenhar a sua função e evitar ao máximo passar por intermediários.
Em nosso projeto, as classes se preocupam apenas com as suas próprias responsabilidades e não ficam acessando os atributos e métodos das outras classes, quebrando o encapsulamento.


## Aberto e fechado
O Princípio Aberto/Fechado diz que uma classe deve estar aberta para extensão e fechada para modificação, ou seja, é possível estender uma classe para adicionar novas funcionalidades sem precisar alterar seu código original, garantindo que o sistema seja flexível a mudanças.

Em nosso projeto esse princípio está sendo utilizado em dois casos:
* A lógica de criação dos tamanhos de açaí está centralizada na Factory, então caso no futuro a loja decida vender um novo tamanho de açaí, basta criar uma classe que estende o padrão de projeto fábrica e implementá-la.
* Caso exista a inclusão de novos ingredientes como coberturas adicionais nos açaís, não é necessário modificar o código atual. Basta estender AcaiDecorator e implementar a classe do novo ingrediente.

<p align="center">
    <img src="https://media.discordapp.net/attachments/1225940923079458910/1225993042960453744/AcaiDecorator.png?ex=662325ff&is=6610b0ff&hm=f34e9ebe443ef4148e5b670f5baddfc6a1ebea1dcb19f8b5f22c8d6cf0c86c60&=&format=webp&quality=lossless&width=600&height=725" alt="Princípio aberto/fechado na classe decorator."/>
</p>

