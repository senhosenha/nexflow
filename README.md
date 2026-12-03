# NexFlow — SaaS Multi-Tenant de Gestão Empresarial

## Arquitetura

```
NexFlow/
├── NexFlow.Api/                 ← Backend ASP.NET Core 8
│   ├── Controllers/
│   │   ├── AuthController.cs        ← Login, Register (cria tenant), Me
│   │   ├── PlansController.cs       ← Planos (público para landing page)
│   │   ├── TenantsController.cs     ← Painel superadmin
│   │   ├── SubscriptionsController  ← Upgrade/downgrade de plano
│   │   ├── ClientsController.cs     ← CRUD isolado por tenant + limite de plano
│   │   ├── ProductsController.cs    ← CRUD isolado por tenant + limite de plano
│   │   ├── OrdersController.cs      ← CRUD isolado por tenant
│   │   └── DashboardController.cs   ← KPIs do tenant
│   ├── Services/
│   │   ├── ApplicationServices.cs   ← Serviços de aplicação e acesso a dados
│   │   └── TenantContext.cs         ← Injeta tenant em toda request autenticada
│   ├── DTOs/DTOs.cs                 ← Contratos de API e validação por DataAnnotations
│   ├── Middleware/
│   │   └── GlobalExceptionHandler.cs ← Erros padronizados em ProblemDetails
│   ├── Models/Models.cs             ← Plan, Tenant, Subscription, AppUser, ...
│   ├── Data/AppDbContext.cs          ← EF Core com isolamento por TenantId
│   ├── Data/DbSeeder.cs             ← 3 planos + superadmin + tenant demo
│   └── appsettings.json
│
└── frontend/                    ← React + Vite + Tailwind
    └── src/
        ├── pages/
        │   ├── Landing.jsx          ← Landing com planos dinâmicos da API
        │   ├── Login.jsx
        │   ├── Register.jsx         ← Cria conta + tenant automaticamente
        │   ├── Dashboard.jsx        ← KPIs do tenant
        │   ├── Clients.jsx          ← CRUD com aviso de limite de plano
        │   ├── Products.jsx         ← CRUD com aviso de limite de plano
        │   ├── Subscription.jsx     ← Upgrade/downgrade de plano
        │   └── AdminPanel.jsx       ← Painel exclusivo do superadmin
        ├── lib/AuthContext.jsx      ← Contexto com info de plano (canUse())
        └── api/client.js            ← Axios + todos os endpoints
```

---

## Como funciona o sistema de planos

### Planos padrão (configuráveis no banco)

| Plano    | Preço/mês | Usuários | Clientes | Produtos | Pedidos | Financeiro | Relatórios |
|----------|-----------|----------|----------|----------|---------|------------|------------|
| Free     | Grátis    | 1        | 20       | 30       | 50      | ✗          | ✗          |
| Pro      | R$97      | 5        | 500      | 500      | 1.000   | ✓          | ✓          |
| Business | R$247     | ∞        | ∞        | ∞        | ∞       | ✓          | ✓ + API    |

### Fluxo de um novo cliente
1. Acessa a landing page → vê os planos com preços dinâmicos da API
2. Clica "Criar conta" → preenche nome, empresa, e-mail, senha
3. Sistema cria automaticamente um **Tenant** + usuário admin
4. Começa com **1 mês de uso (trial)** no plano Free. No trial pode trocar de plano à vontade,
   sem mudar a data de término (o trial é controlado só pelo servidor)
5. Terminado o período, a conta entra mas só abre a tela **Acesso bloqueado**: cadastrar um novo
   cartão (liberação na hora) ou gerar boleto (liberação quando o superadmin confirma a compensação)

A **conta de demonstração** (`joao@empresa.com`) é a exceção: não expira e não tem cobrança.
Ela só existe com `Demo:Enabled = true` (ligado em Development, desligado em produção), porque a senha é pública.

### Isolamento de dados
- Cada tenant tem seus próprios clientes, produtos, pedidos
- Todas as queries filtram por `TenantId` via `ITenantContext`
- Um tenant nunca vê dados de outro
- Controllers recebem e retornam DTOs; consultas, regras de negócio e mapeamentos ficam nos serviços
- DataAnnotations valida os requests, e exceções da aplicação são convertidas globalmente em ProblemDetails

### Painel do superadmin
- Login com `admin@nexflow.com`
- Acesso a `/admin` com métricas: total, ativos, MRR, por plano
- Pode alterar status e plano de qualquer tenant (o status "trial" é só automático)
- Confirma o pagamento de boletos (simula a compensação bancária)

---

## Início rápido

| Sistema | Como iniciar |
|---|---|
| Windows | duplo clique em **`iniciar.bat`** (ou `NexFlow.vbs`, sem janelas) |
| Linux / macOS | `./iniciar.sh` no terminal (Ctrl+C encerra) |
| Qualquer um, com Docker | crie `.env` com `JWT_KEY=<32+ caracteres>` e rode `docker compose up --build` → http://localhost:8080 |

Os scripts instalam as dependências, criam o banco, sobem a API e o site e abrem o navegador em
http://localhost:5173. Nada precisa ser configurado: na primeira execução a API gera uma chave JWT
própria deste computador e a senha do superadmin (veja *Contas de acesso*).

---

## Banco de dados (SQLite ou SQL Server)

O provedor é escolhido em `NexFlow.Api/appsettings.json`, chave `Database:Provider`:

| Valor       | Quando usar                                   | Como o banco é criado                    |
|-------------|-----------------------------------------------|------------------------------------------|
| `Sqlite`    | Padrão. Roda sem instalar nada (desenvolvimento) | `EnsureCreated` ao iniciar a API         |
| `SqlServer` | Produção e entrega com procedures/triggers    | Migrations do EF Core (`Migrations/`)    |

Para usar SQL Server local, troque `"Provider": "Sqlite"` por `"Provider": "SqlServer"` e ajuste a
`ConnectionStrings:DefaultConnection` (o padrão usa o LocalDB do Windows). Em produção
(`appsettings.Production.json`) o provedor já é `SqlServer`.

Para recriar o banco SQLite do zero, feche a API e apague o arquivo `NexFlow.Api/nexflow.db`.

## Atalhos (Windows)

- `iniciar.bat` — sobe API e site mostrando as janelas (útil para ver erros).
- `NexFlow.vbs` — sobe tudo sem mostrar janelas e abre o navegador.
- `parar.bat` — encerra a API (porta 5000) e o site (porta 5173).

---

## Desenvolvimento local

### Pré-requisitos
- .NET 8 SDK → https://dotnet.microsoft.com/download
- Node.js 20+ → https://nodejs.org (o React Router 7 e o Vitest exigem 20 ou mais novo)
- Nenhum banco para instalar: por padrão o projeto usa **SQLite** (arquivo `nexflow.db`, criado sozinho). Para usar SQL Server, veja a seção *Banco de dados*.

### Backend

```bash
cd NexFlow.Api
dotnet restore
dotnet run
# API em: http://localhost:5000 (o banco é criado sozinho na primeira execução;
# as migrations do SQL Server já vêm no projeto, não é preciso rodar "dotnet ef")
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# App em: http://localhost:5173
```

O `vite.config.js` redireciona `/api/*` para o backend automaticamente.

### Contas de acesso (seed)

| Tipo        | E-mail                  | Senha       | Acesso              |
|-------------|-------------------------|-------------|---------------------|
| Superadmin  | admin@nexflow.com       | gerada na 1ª execução, no arquivo `NexFlow.Api/superadmin-senha.txt` (ou a de `Seed__AdminPassword`) | Painel admin (/admin) |
| Demonstração (sem prazo) | joao@empresa.com | Teste@123 | Dashboard tenant |

A senha antiga do superadmin (`Admin@123`) era pública: em bancos antigos ela é trocada
automaticamente na próxima execução e a nova vai para o mesmo arquivo. Apague o arquivo depois de anotar.

---

## Deploy em produção

```bash
cd frontend && npm install && npm run build      # gera frontend/dist
cd ../NexFlow.Api
# defina Jwt__Key (mín. 32 caracteres) e a ConnectionStrings__DefaultConnection
# --no-launch-profile é obrigatório: sem ele o dotnet run usa o Properties/launchSettings.json,
# que força ASPNETCORE_ENVIRONMENT=Development (SQLite, Swagger aberto e o site NÃO é servido).
export ASPNETCORE_ENVIRONMENT=Production         # Windows (cmd): set ASPNETCORE_ENVIRONMENT=Production
export ASPNETCORE_URLS=http://0.0.0.0:5000
dotnet run -c Release --no-launch-profile
```

Em produção a API serve o front compilado (`frontend/dist`).

### Com Docker

O jeito mais simples é o `docker-compose.yml` (SQLite num volume, container sem root):

```bash
echo "JWT_KEY=$(openssl rand -base64 48)" > .env     # ou escreva 32+ caracteres aleatórios
docker compose up --build                           # http://localhost:8080
docker compose exec nexflow cat /data/superadmin-senha.txt   # senha inicial do superadmin
```

Variáveis opcionais no `.env`: `ADMIN_PASSWORD` (senha do superadmin, 10+ caracteres com
maiúscula, minúscula e número) e `DEMO_ENABLED=true` (liga a conta de demonstração).
Para SQL Server, troque `Database__Provider` e informe `ConnectionStrings__DefaultConnection`.

### Segurança em produção

- `Jwt__Key` obrigatória (a API não sobe sem ela); `Seed__AdminPassword` recomendada.
- Atrás de proxy reverso (Nginx, IIS, nuvem), ligue `ForwardedHeaders__Enabled=true` e informe o IP do
  proxy em `ForwardedHeaders__KnownProxies__0`, para o limite de tentativas usar o IP real do cliente.
- Fuso do negócio para vencimentos: `App__TimeZone` (padrão `America/Sao_Paulo`).
No app mobile, informe então `http://IP_DO_SERVIDOR:8080/api` (ou `https://...` se houver HTTPS:
fora de Development a API redireciona HTTP para HTTPS quando a porta HTTPS está configurada).

---

## Endpoints principais

### Públicos
- `GET /api/plans` — lista planos (landing page)

### Auth
- `POST /api/auth/login` · `POST /api/auth/refresh` (limites de tentativas por IP)
- `POST /api/auth/register` — cria tenant + usuário admin (1 mês de uso)
- `GET /api/auth/me`
- `POST /api/auth/logout` — invalida os tokens do usuário em todos os aparelhos

### Tenant (autenticado)
- `GET/POST/PUT/DELETE /api/clients`
- `GET/POST/PUT/DELETE /api/products`
- `GET/POST/PUT/DELETE /api/orders`
- `GET /api/dashboard`
- `GET /api/subscription`
- `POST /api/subscription/upgrade` — troca de plano só no trial (ou na demonstração)
- `GET /api/billing/status` · `POST /api/billing/card` · `POST /api/billing/boleto` — pagamento
- Com o período vencido, tudo fora de auth/planos/pagamento responde **402**

### Superadmin
- `GET /api/admin/tenants`
- `GET /api/admin/tenants/metrics`
- `PUT /api/admin/tenants/{id}/plan`
- `PUT /api/admin/tenants/{id}/status`
- `GET /api/admin/boletos` · `POST /api/admin/boletos/{id}/confirm`

---

## Próximos passos sugeridos

- [ ] Trocar o gateway simulado (`CardRules`/`BoletoGenerator`) por um real (Asaas, Stripe, PagSeguro)
- [ ] Webhook do banco para confirmar boletos sem o superadmin
- [ ] Tela de troca de senha
- [ ] E-mail de boas-vindas e aviso de trial expirando
- [ ] Multi-usuário por tenant (convidar membros da equipe)
- [ ] Logs de auditoria por tenant
