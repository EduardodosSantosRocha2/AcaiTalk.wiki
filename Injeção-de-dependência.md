A injeção de dependências é fundamental para manter o código organizado, pois permite que uma classe receba suas dependências de outra classe em vez de criá-las internamente. 

<p align="center">
    <img src="https://media.discordapp.net/attachments/1225940923079458910/1225982980485550181/facadeGit.png?ex=66231ca0&is=6610a7a0&hm=41a0fc07e936fb67069ea61fc1e170fe32cfe1e4e47326815aa4ceb7a2e2c7ab&=&format=webp&quality=lossless&width=260&height=389" alt="Uso da Injeção de Dependências no padrão Fachada." />
</p>
No nosso projeto, aplicamos a injeção de dependências ao utilizar o padrão Fachada. Isso serviu para lidar com processos comuns que se repetem, como a criação de pedidos, que seguem a mesma lógica independentemente do tamanho. Desenvolvemos uma Fachada que encapsula esses processos no método ReadyRequest, garantindo uma criação consistente e padronizada de pedidos para todos os produtos. Por meio da Fachada, simplificamos significativamente o processo de pedidos, realizando chamadas aos métodos de produção, embalagem e precificação de forma eficiente. Assim, oferecemos uma interface simplificada para os usuários, economizando tempo e recursos.
