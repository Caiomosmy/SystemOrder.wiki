# DDD (Domain-Driven Design)
O que é: Um paradigma de design que organiza o sistema em torno de domínios de negócio, focando na colaboração entre desenvolvedores e especialistas do domínio.

Vantagens:
Alinha o software às necessidades do negócio.
Promove alta modularidade e separação de responsabilidades.
Ideal para sistemas complexos.

Desvantagens:
Curva de aprendizado acentuada.
Requer mais tempo no início para modelar corretamente os domínios.

Quando usar:
Sistemas complexos com lógica de negócio robusta.
Projetos onde a colaboração entre especialistas do domínio e desenvolvedores é essencial.

1. /services
Cada microserviço segue o padrão de camadas do DDD:

/application: Camada que lida com casos de uso e orquestra as operações do domínio.
- Commands: Operações que alteram o estado do sistema, como "registrar venda".
- Queries: Operações de consulta que apenas leem dados, como "buscar vendas".

/domain: Camada que encapsula a lógica de negócio, incluindo entidades, agregados, objetos de valor, e serviços de domínio.

- Models: Entidades e agregados principais (ex.: Sale).
- Repositories: Interfaces para persistência de dados.
- Services: Regras de negócio que não pertencem diretamente a uma entidade.

/infrastructure: Camada que implementa detalhes técnicos, como banco de dados, rotas HTTP, etc.
- DB: Implementações dos repositórios definidos no domínio.
- HTTP: Rotas e configuração do servidor Express.

/tests: Testes unitários e de integração, separados por camadas.

2. /gateway
Atua como um API Gateway para intermediar requisições entre o cliente e os microserviços.
- Roteia as requisições para os serviços apropriados.
- Implementa autenticação, autorização e monitoramento centralizado.

3. /shared
Armazena recursos reutilizáveis, como configurações, serviços globais (autenticação, envio de e-mails), e testes compartilhados.

