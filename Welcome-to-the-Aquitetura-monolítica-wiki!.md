**1 INTRODUÇÃO**

Nos últimos tempos, no desenvolvimento de software, há uma discussão sobre qual arquitetura é melhor para se utilizar: monolítica ou de microserviços. Este artigo tem como objetivo contextualizar os pontos positivos e negativos especificamente da arquitetura monolítica. 

**2 ARQUITETURA MONOLÍTICA**

A arquitetura monolítica é uma aplicação onde se encontra todo o codigo fonte em um unico modulo, nao importando o tamanho do codigo ou a complexidade do software, e esta aplicação pode ser considerada autônoma e independe de outra aplicação, pois toda a suas funcionalidades esta em um unico modulo. O padrão arquitetural monolítico é baseado na centralização da estrutura do código fonte em um único local. Uma aplicação é desenvolvida e construída com base em apenas uma estrutura, independente do tamanho do código ou mesmo da complexidade, tudo está alocado em uma unidade. Algumas características provenientes da arquitetura monolítica são a baixa compressão do código fonte, requisitos funcionais que diferem entre si e atualizações na aplicação possuem um impacto geral na disponibilidade.

**3 PONTOS POSITIVOS**

A arquitetura monolítica é muito interessante para pessoas que estão começando com a programação, pois é de fácil entendimento e possui poucas regras para se preocupar, além de ser uma boa escolha para pequenos projetos (AMAZON, Processo de desenvolvimento). Para grandes empresas, também é interessante iniciar aplicações como monolíticas, pois essa arquitetura favorece o desenvolvimento rápido e crescente, acelerando a monetização do negócio, e integração de novas funcionalidades. Isso também se aplica à implantação, conforme discutido em Arquitetura Limpa (2019, p. 178), A arquitetura monolítica permite uma visão unificada do sistema, facilitando a comunicação e o entendimento entre as equipes de desenvolvimento.  

**4 PONTOS NEGATIVOS**

Os pontos negativos dessa arquitetura incluem problemas que surgem com o crescimento do projeto, como a forte acoplação. "Uma pequena alteração em uma parte de uma aplicação monolítica afeta várias funções do software devido à codificação fortemente acoplada" (AMAZON, Modificações). Outros desafios incluem a escalabilidade, já que a aplicação monolítica enfrenta dificuldades em dividir recursos. Como tudo roda em um único dispositivo, o sistema acaba exigindo maior capacidade de processamento com o crescimento da aplicação. Em relação à confiabilidade, como a aplicação opera em um único serviço, falhas em uma parte podem impactar outras áreas do sistema, podendo comprometer a operação geral.

**5 CONCLUSÃO**

Em conclusão, a arquitetura monolítica é uma escolha prática para iniciantes e para projetos menores devido à sua simplicidade e facilidade de entendimento. Além de viabilizar o desenvolvimento rápido, é vantajosa para grandes empresas em fases iniciais, permitindo a construção e monetização ágeis. Contudo, à medida que os projetos crescem, surgem limitações, como dificuldades de escalabilidade, confiabilidade e acoplamento, que impactam a flexibilidade e a manutenção da aplicação. Dessa forma, a escolha dessa arquitetura deve considerar o tamanho e os objetivos do projeto para equilibrar vantagens e desafios.

**7 REFERÊNCIAS BIBLIOGRÁFICAS**
AMAZON: Disponível em: https://aws.amazon.com/pt/compare/the-difference-between-monolithic-and-microservices-architecture/

Arquitetura limpa: o guia do artesão para estrutura e
design de software . Robert C. Martin (2019);
