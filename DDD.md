´´´/omni-market-innovate
  /services
    /pos-service           # Microserviço para o sistema de Ponto de Venda (POS)
      /src
        /application        # Camada de aplicação
          commands          # Casos de uso (application services)
            registerSale.ts
          queries           # Consultas
            getSales.ts
        /domain             # Camada de domínio
          models            # Entidades do domínio
            Sale.ts
          repositories      # Interfaces para repositórios
            SaleRepository.ts
          services          # Regras de negócio específicas (Domain Services)
            SaleDomainService.ts
        /infrastructure     # Camada de infraestrutura
          db                # Configuração e implementação do banco de dados
            SaleRepositoryImpl.ts
          http              # Configuração e rotas HTTP
            posRoutes.ts
        /tests              # Testes automatizados
          application
          domain
          infrastructure
      server.ts             # Inicialização do microserviço
    /estoque-service        # Microserviço para Gestão de Estoque
    /erp-service            # Microserviço para ERP
  /gateway
    /src
      gateway.ts            # API Gateway para comunicação entre microserviços
    /tests
      gateway.test.ts
  /shared                   # Recursos compartilhados
    /config
      db.ts
      env.ts
    /services
      authService.ts
      emailService.ts
    /tests
      shared.test.ts
´´´