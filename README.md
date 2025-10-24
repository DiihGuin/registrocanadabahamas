# REGISTRO CANADA BAHAMAS

Sistema completo para registro de compras e vendas de itens, desenvolvido com interface simples e intuitiva.

## 🎯 Sobre o Sistema

O **REGISTRO CANADA BAHAMAS** é uma aplicação web desenvolvida para facilitar o controle de transações comerciais. O sistema permite registrar compras e vendas, visualizar relatórios e manter um histórico completo de todas as operações.

### ✨ Características Principais

- **Interface Simples**: Design limpo e fácil de usar
- **Sistema de Autenticação**: Senhas específicas para diferentes funcionalidades
- **Lista de Produtos Completa**: Armas, munições, equipamentos e recursos
- **Relatórios em Tempo Real**: Estatísticas visíveis para todos
- **Histórico Completo**: Registro de todas as transações com filtros
- **Design Responsivo**: Funciona perfeitamente em desktop e mobile

## 🚀 Como Usar

### Autenticação

**Senha para Registro (canada100):**
- Usada para registrar compras e vendas
- Antes de inserir a senha, deve-se digitar o nome do responsável

**Senha para Histórico (canada200):**
- Usada para visualizar e editar o histórico de transações
- Permite excluir e modificar registros existentes

**Relatórios Públicos:**
- Visíveis na tela principal sem necessidade de login
- Mostram estatísticas gerais de vendas e compras

### Funcionalidades

1. **Registrar Venda**: Seleciona produto da lista, define quantidade
2. **Registrar Compra**: Seleciona produto, define quantidade e valor total
3. **Ver Histórico**: Lista completa de transações com filtros
4. **Ver Relatórios**: Estatísticas e totais em tempo real

## 📋 Lista de Produtos

### 🔫 Armas de Fogo
- FAL: R$ 525.000
- G36: R$ 420.000
- RAM 7: R$ 280.000
- M4: R$ 175.000
- SCARH: R$ 140.000
- MTAR-21: R$ 122.500
- MP9: R$ 105.000
- TEC-9: R$ 87.500
- GLOCK: R$ 70.000
- FIVE: R$ 52.500

### 🔪 Armas Brancas
- Knuckle: R$ 87.500
- Nightstick: R$ 87.500
- Bottle: R$ 87.500
- Knife: R$ 87.500
- Bat: R$ 87.500
- Hatchet: R$ 87.500

### 🍬 Munições
- FAL: R$ 2.590
- G36: R$ 2.100
- RAM 7: R$ 1.680
- M4: R$ 1.050
- SCARH: R$ 840
- MTAR-21: R$ 735
- MP9: R$ 630
- TEC-9: R$ 525
- GLOCK: R$ 420
- FIVE: R$ 315

### 🎒 Equipamentos e Itens
- C4: R$ 35.000
- Capuz: R$ 35.000
- Algema: R$ 35.000
- Lockpick: R$ 35.000
- Mochila: R$ 35.000
- Mochila X: R$ 70.000
- Colete: R$ 43.400
- Colete Prem.: R$ 70.000
- Kit Sequestro: R$ 70.000
- Baú (500/1000/1500): R$ 5.600.000
- BL: R$ 350.000

### 🌿 Recursos e Serviços
- Erva: R$ 3.500
- Farinha: R$ 3.500
- Cristal: R$ 3.500

## 🛠️ Instalação e Desenvolvimento

### Pré-requisitos

- Node.js (versão 18 ou superior)
- pnpm (recomendado) ou npm
- Conta no Supabase (para banco de dados)

### Comandos

```bash
# Instalar dependências
pnpm install

# Executar em desenvolvimento
pnpm dev

# Build para produção
pnpm build

# Preview do build
pnpm preview

# Lint do código
pnpm lint
```

### Configuração do Supabase

1. Crie uma conta no [Supabase](https://supabase.com)
2. Crie um novo projeto
3. Configure as variáveis de ambiente:
   ```env
   VITE_SUPABASE_URL=sua_url_do_supabase
   VITE_SUPABASE_ANON_KEY=sua_chave_anonima
   ```
4. Execute as migrações SQL disponíveis na pasta `supabase/`

### Estrutura do Projeto

```
src/
├── components/          # Componentes React
│   ├── CompraForm.tsx   # Formulário de compra
│   ├── VendaForm.tsx    # Formulário de venda
│   ├── Historico.tsx    # Tela de histórico
│   └── Relatorios.tsx   # Tela de relatórios
├── lib/                 # Utilitários e configurações
│   ├── supabase.ts      # Cliente Supabase
│   ├── products.ts      # Lista de produtos
│   └── utils.ts         # Funções utilitárias
├── types/               # Definições TypeScript
└── hooks/               # Hooks personalizados
```

## 🗄️ Estrutura do Banco de Dados

### Tabela: transactions
```sql
- id: UUID (primary key)
- user_name: TEXT
- product_name: TEXT
- quantity: INTEGER
- unit_price: DECIMAL
- total_value: DECIMAL
- transaction_type: TEXT (compra/venda)
- created_at: TIMESTAMP
```

## 🚀 Deploy

O projeto está configurado para deploy fácil em diversas plataformas:

### Opções de Deploy

1. **Vercel** (Recomendado)
   ```bash
   npm i -g vercel
   vercel
   ```

2. **Netlify**
   ```bash
   npm run build
   # Upload da pasta dist/ no Netlify
   ```

3. **Railway**
   ```bash
   railway login
   railway init
   railway deploy
   ```

## 🔒 Segurança

- Senhas de acesso definidas no código (para desenvolvimento)
- Para produção, implementar sistema de autenticação mais robusto
- Validação de dados no frontend e backend
- Conexão segura com Supabase

## 🤝 Contribuição

Para contribuir com o projeto:

1. Fork o repositório
2. Crie uma branch para sua feature
3. Commit suas mudanças
4. Push para a branch
5. Abra um Pull Request

## 📝 Licença

Este projeto é privado e desenvolvido por **Bruninho Kavinsk**.

## 📞 Suporte

Para suporte técnico ou dúvidas sobre o sistema, entre em contato com o desenvolvedor.

---

**Desenvolvido por Bruninho Kavinsk**
