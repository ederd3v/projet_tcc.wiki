# Arquitetura (modelo C4)

## Nível 1 — Contexto
```mermaid
flowchart LR
  V([Visitante / cliente]) -- "navega no catálogo (HTTPS)" --> S[Sistema Maruim<br/>site + CRM]
  S -- "abre a conversa com a mensagem pronta (wa.me)" --> W[[WhatsApp do Jaisson]]
  D([Dono — Jaisson]) -- "gerencia pedidos, clientes e catálogo (login)" --> S
  D -- "fecha a venda no chat" --> W
```

## Nível 2 — Containers (AWS, us-east-1)
```mermaid
flowchart LR
  subgraph AWS
    subgraph Amplify["AWS Amplify Hosting (CloudFront + HTTPS)"]
      APP["Aplicação Next.js 15 + TypeScript<br/>site (SSR) · painel · APIs"]
    end
    RDS[("Amazon RDS PostgreSQL 18<br/>maruim-db")]
    CW["CloudWatch<br/>métricas"]
  end
  NAV([Navegador]) -->|HTTPS| APP
  APP -->|Prisma ORM, SSL| RDS
  APP -.métricas.-> CW
  RDS -.métricas.-> CW
  CW --> GF["Grafana Cloud<br/>painel de monitoramento"]
  GH["GitHub<br/>ederd3v/projet_tcc"] -->|push na main| Amplify
  GH -->|push / PR| GA["GitHub Actions<br/>CI + SonarCloud"]
```

| Container | Tecnologia | Responsabilidade |
|---|---|---|
| Aplicação web | Next.js 15.5, React 19, TypeScript estrito, Tailwind | vitrine (SSR), painel do CRM e as APIs, num projeto só |
| Banco | Amazon RDS PostgreSQL 18 via Prisma 5 | clientes, produtos, pedidos e itens (4 tabelas, 4 migrações) |
| WhatsApp | link `wa.me` | canal de venda: o site só abre a conversa com a mensagem pronta |
| Monitoramento | CloudWatch → Grafana Cloud | requisições, tempo de resposta, erros, CPU e conexões do banco |

## Nível 3 — Componentes da aplicação
```mermaid
flowchart TB
  subgraph Site["Site público — src/app/(site), src/components"]
    CP[CategoryPage<br/>lê produtos ativos] --> PC[ProductCard] --> BP[BotaoPedir<br/>confirma quantidade]
  end
  subgraph APIs["APIs — src/app/api"]
    PS["POST /api/pedido-do-site<br/>Zod + preço do banco"]
    CE["GET/PUT /api/crm/estado<br/>Zod + regras + transação"]
    AU["/api/auth/* (NextAuth)"]
  end
  subgraph Painel["Painel — src/painel (TypeScript, sem framework)"]
    NU[nucleo.ts<br/>menu e visão geral] --> DA[dados.ts<br/>carregar/salvar]
    TE[telas.ts<br/>pedidos, clientes, produtos]
  end
  MW{{middleware.ts<br/>porteiro: exige login}}
  RP[[lib/regrasPedido.ts<br/>RF05 — usada no painel E na API]]
  BP -->|wa.me| WA[[WhatsApp]]
  BP --> PS
  DA --> CE
  MW --> CE
  MW --> Painel
  TE --> RP
  CE --> RP
  PS --> DB[(PostgreSQL)]
  CE --> DB
  CP --> DB
```

### Caminho de um pedido (do clique ao painel)
1. `BotaoPedir.tsx` → o cliente confirma a quantidade; abre o WhatsApp **e** chama `POST /api/pedido-do-site` com **só** `produtoId` e `quantidade`.
2. `api/pedido-do-site/route.ts` → valida com Zod, lê o **preço do banco**, grava o pedido `novo`, origem `Site`, sem cliente.
3. O dono abre `/painel` → `middleware.ts` confere o login → `dados.ts` faz `GET /api/crm/estado` → o pedido aparece em **Novo**.
4. Para confirmar, `regrasPedido.ts` exige um cliente (RF05) — na tela e de novo no servidor (`PUT /api/crm/estado`, em transação).
