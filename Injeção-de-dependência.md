A injeção de dependências é fundamental para manter o código organizado, pois permite que uma classe receba suas dependências de outra classe em vez de criá-las internamente.No nosso projeto, aplicamos a injeção de dependências ao utilizar o padrão Fachada. Isso serviu para lidar com processos comuns que se repetem, como a criação de pedidos, que seguem a mesma lógica independentemente do tamanho. Desenvolvemos uma Fachada que encapsula esses processos no método ReadyRequest, garantindo uma criação consistente e padronizada de pedidos para todos os produtos. Por meio da Fachada, simplificamos significativamente o processo de pedidos, realizando chamadas aos métodos de produção, embalagem e precificação de forma eficiente. Assim, oferecemos uma interface simplificada para os usuários, economizando tempo e recursos. 

<p align="center">
    <img src="https://cdn.discordapp.com/attachments/899694512002203670/1238580615465664542/5.PNG?ex=663fcd96&is=663e7c16&hm=f17cdf44c501306d73d3f958a72ccb3b7346e84c7160093a6d484993078537fe&" alt="Uso da Injeção de Dependências no padrão Fachada." />
</p>

