# 🛍️ Alta Qualidade Fit — Sistema de Caixa

Sistema web de gestão de loja desenvolvido com **Next.js** e **React**, voltado para controle de vendas, inventário, balanço financeiro e gerenciamento de usuários.
Para uso desktop e mobile

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura de Telas](#estrutura-de-telas)
- [Controle de Acesso](#controle-de-acesso)
- [Instalação e Execução](#instalação-e-execução)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Endpoints da API](#endpoints-da-api)

---

## Visão Geral

O **Alta Qualidade Fit** é um sistema de ponto de venda (PDV) e gestão de loja que permite:

- Registrar vendas com múltiplos métodos de pagamento e cálculo automático de taxas (PagBank)
- Gerenciar estoque de produtos com suporte a variações, imagens e código de barras
- Visualizar balanço financeiro com entradas e saídas
- Acompanhar estatísticas e gráficos de desempenho (faturamento, custo, lucro)
- Administrar usuários e lojas com controle de permissões por papel (admin / funcionário)

---

## Funcionalidades

### 🛒 Vendas
- Seleção de produtos do estoque com controle de quantidade
- Confirmação de preços e quantidades antes de finalizar
- Aplicação de desconto em R$
- Métodos de pagamento: **Dinheiro**, **PIX**, **Débito** e **Crédito** (1 a 12 parcelas)
- Cálculo automático de taxas PagBank:
  - Crédito 1–2x: 3,15% (absorvido pela loja)
  - Crédito 3–6x: 2,09% (repassado ao cliente)
  - Crédito 7–12x: 2,49–2,99% (repassado ao cliente)
  - Débito: 1,09% (absorvido pela loja)
- Resumo mostrando valor cobrado do cliente e líquido recebido pela loja
- Dedução automática do estoque ao finalizar a venda

### 📦 Inventário
- Listagem de produtos com busca por nome e filtros por categoria
- Ordenação por estoque, nome ou preço
- Cadastro de produtos com:
  - Nome, quantidade, categoria, código de barras
  - Valor de custo (somente admin) e valor de venda
  - Upload de imagens via galeria ou câmera
  - Variações (ex: Cor, Tamanho) com múltiplas opções
- Edição rápida de quantidade diretamente na listagem
- Edição completa e exclusão de produtos
- Scanner de código de barras via câmera (usando `@undecaf/zbar-wasm`)
- Geração de catálogo em PDF com dados da empresa
- Indicador de margem de lucro em tempo real (somente admin)
- Aviso de estoque baixo (< 10 unidades)

### 📊 Balanço
- Visão de entradas (vendas) e saídas (despesas) por mês/ano
- Card de balanço com total de entradas, saídas e saldo
- Cadastro de despesas operacionais com categoria, valor, fornecedor e método de pagamento
- Exclusão de vendas e despesas
- Exportação de relatório em CSV
- Paginação da lista (10 itens por página)

### 📈 Estatísticas (Admin)
- Cards de faturamento, despesas e lucro real para Hoje e Mês atual
- Composição de despesas (custo de produtos + taxas bancárias + despesas operacionais)
- Gráficos de faturamento, custo e lucro — visão diária (últimos 30 dias) e mensal
- Produto mais vendido em destaque
- Ranking completo dos 5 mais e 5 menos vendidos (com barras de progresso)
- Botão de ocultar/exibir valores individualmente (olhinho)

### 👥 Usuários (Admin)
- Listagem de usuários com avatar, papel (admin / funcionário) e loja vinculada
- Edição de nome, e-mail, papel, loja e senha
- Exclusão de usuários (com proteção para não excluir a própria conta)
- Busca por nome ou e-mail
- Indicação visual do usuário logado ("você")

### 🏪 Lojas (Admin)
- Cadastro de novas lojas com nome, CNPJ, endereço, telefone, e-mail e Instagram
- Vinculação de usuários a lojas
- Edição dos dados da loja via página de Configurações

### 👤 Perfil
- Edição de nome e e-mail do próprio usuário
- Troca de senha com confirmação
- Edição dos dados da loja (somente admin)

---

## Tecnologias

| Camada | Tecnologia |
|--------|-----------|
| Framework | Next.js 14+ (App Router) |
| UI | React 18, Tailwind CSS |
| Ícones | Lucide React |
| Gráficos | Recharts |
| Scanner | @undecaf/zbar-wasm |
| Autenticação | JWT (localStorage) |
| HTTP | fetch nativo com wrapper `authFetch` |

---

## Estrutura de Telas

```
/login              → Tela de login
/home               → Dashboard com acesso rápido e estatísticas (admin)
/venda              → Fluxo de nova venda (3 etapas)
/inventario         → Listagem e edição de produtos
/inventario/registrar → Cadastro de novo produto
/balanco            → Balanço de entradas e saídas
/perfil             → Configurações da conta e da loja
/register           → Cadastro de usuários e lojas (admin)
/usuarios           → Gerenciamento de usuários (admin)
```

---

## Controle de Acesso

O sistema possui dois papéis:

| Permissão | Funcionário | Admin |
|-----------|:-----------:|:-----:|
| Registrar venda | ✅ | ✅ |
| Ver inventário | ✅ | ✅ |
| Editar/excluir produto | ❌ | ✅ |
| Cadastrar produto | ❌ | ✅ |
| Ver custo dos produtos | ❌ | ✅ |
| Ver balanço financeiro | ❌ | ✅ |
| Ver estatísticas | ❌ | ✅ |
| Gerenciar usuários | ❌ | ✅ |
| Gerenciar lojas | ❌ | ✅ |

A verificação de rota acontece no componente `ProtectedRoute`, que valida o token JWT e o papel do usuário. A revalidação no servidor ocorre no máximo a cada 10 minutos por sessão (usando `sessionStorage`).

---

## Instalação e Execução

```bash
# 1. Clone o repositório
git clone <url-do-repositorio>
cd <nome-do-projeto>

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
cp .env.example .env.local
# Edite .env.local com suas configurações

# 4. Execute em desenvolvimento
npm run dev

# 5. Build para produção
npm run build
npm start
```

---

## Variáveis de Ambiente

Crie um arquivo `.env.local` na raiz do projeto com as seguintes variáveis:

```env
# Banco de dados
DATABASE_URL=

# JWT
JWT_SECRET=

# (Opcional) URL base da API
NEXT_PUBLIC_API_URL=
```

---

## Endpoints da API

| Método | Rota | Descrição | Acesso |
|--------|------|-----------|--------|
| POST | `/api/auth/login` | Login | Público |
| GET | `/api/auth/me` | Valida token | Qualquer |
| POST | `/api/auth/register` | Cria usuário ou loja | Admin |
| GET | `/api/produtos` | Lista produtos | Qualquer |
| POST | `/api/produtos` | Cria produto | Admin |
| PUT | `/api/produtos` | Edita produto | Admin |
| DELETE | `/api/produtos` | Exclui produto | Admin |
| GET | `/api/vendas` | Lista vendas | Admin |
| POST | `/api/vendas` | Registra venda | Qualquer |
| DELETE | `/api/vendas` | Exclui venda | Admin |
| GET | `/api/despesas` | Lista despesas | Admin |
| POST | `/api/despesas` | Cria despesa | Admin |
| DELETE | `/api/despesas` | Exclui despesa | Admin |
| GET | `/api/balanco` | Balanço do período | Admin |
| GET | `/api/balanco/anos` | Anos disponíveis | Admin |
| GET | `/api/estatisticas` | Dados de estatísticas | Admin |
| GET | `/api/lojas` | Dados da loja | Qualquer |
| PUT | `/api/lojas` | Edita loja | Admin |
| GET | `/api/usuarios` | Lista usuários | Admin |
| PUT | `/api/usuarios` | Edita usuário | Admin |
| DELETE | `/api/usuarios` | Exclui usuário | Admin |
| PUT | `/api/usuarios/senha` | Troca senha | Qualquer |
| POST | `/api/gerar-catalogo-pdf` | Gera PDF do catálogo | Qualquer |

---

## 📁 Componentes Principais

| Componente | Descrição |
|-----------|-----------|
| `Navbar` | Barra superior com logo, dark mode, menu do usuário e navegação |
| `NavBottom` | Barra de navegação inferior (Home / Balanço / Inventário) |
| `ProtectedRoute` | Wrapper de autenticação e controle de acesso por rota |
| `ImageUpload` | Upload de imagens via galeria ou câmera com compressão |
| `BarcodeScanner` | Scanner de código de barras via câmera usando WASM |
| `LogoutLoading` | Tela de transição ao fazer logout |

---

## 🎨 Tema

O sistema suporta **modo claro e escuro**, controlado pelo hook `useDarkMode` e persistido no `localStorage`. A preferência é aplicada globalmente em todas as telas.
