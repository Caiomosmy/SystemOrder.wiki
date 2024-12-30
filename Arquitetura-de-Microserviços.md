# * Estrutura de Diretórios (Arquitetura de Microserviços):
 *
 * /routes
 * - Função: Contém as definições das rotas que conectam os endpoints aos controladores.
 * - Exemplos de arquivos:
 *   - pos.ts: Rotas para o sistema de Ponto de Venda (POS).
 *   - estoque.ts: Rotas para a Gestão de Estoque.
 *   - erp.ts: Rotas para o ERP.
 *
 * /public
 * - Função: Armazena arquivos estáticos (HTML, CSS, JS).
 * - Exemplos de arquivos:
 *   - index.html: Página inicial do sistema.
 *   - styles.css: Estilos globais.
 *   - app.js: Scripts do front-end.
 *
 * /controllers
 * - Função: Contém a lógica de negócios para cada módulo.
 * - Exemplos de arquivos:
 *   - posController.ts: Lida com registro de vendas, pagamentos e recibos.
 *   - estoqueController.ts: Gerencia produtos e rastreamento.
 *   - erpController.ts: Coordena processos como finanças e RH.
 *
 * /models
 * - Função: Define os esquemas e modelos para o banco de dados.
 * - Exemplos de arquivos:
 *   - productModel.ts: Esquema de produtos.
 *   - userModel.ts: Esquema de usuários (funcionários, clientes, etc.).
 *   - orderModel.ts: Esquema de pedidos e vendas.
 *
 * /config
 * - Função: Centraliza as configurações globais do sistema.
 * - Exemplos de arquivos:
 *   - db.ts: Configuração e inicialização do banco de dados.
 *   - env.ts: Gerencia variáveis de ambiente.
 *
 * /services
 * - Função: Implementa serviços reutilizáveis (ex.: autenticação, notificações).
 * - Exemplos de arquivos:
 *   - authService.ts: Gerencia autenticação e autorização.
 *   - emailService.ts: Envia notificações por e-mail.
 *
 * /tests
 * - Função: Contém testes automatizados para o sistema.
 * - Exemplos de arquivos:
 *   - pos.test.ts: Testes para o módulo de POS.
 *   - estoque.test.ts: Testes para o módulo de estoque.