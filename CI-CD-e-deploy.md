# CI/CD e deploy

```mermaid
flowchart LR
  DEV[push / pull request] --> GA
  subgraph GA["CI — GitHub Actions (.github/workflows/ci.yml)"]
    A[npm ci] --> B[tsc --noEmit] --> C[ESLint] --> D[testes + meta de cobertura] --> E[SonarCloud]
  end
  MAIN[push na main] --> AM
  subgraph AM["CD — AWS Amplify (amplify.yml)"]
    F[npm ci] --> G[npm test] --> H[prisma migrate deploy no RDS] --> I[next build] --> J[publica no CloudFront]
  end
```

- **CI (GitHub Actions):** a cada push e pull request. Qualquer passo que falha deixa o pipeline vermelho e o PR mostra ❌.
- **CD (AWS Amplify):** a cada push na `main`. Se um teste falhar, o build para e **o site continua na versão anterior**.
- **Migrações:** `prisma migrate deploy` aplica no RDS só as que faltam; nada de SQL manual em produção.
- **Voltar uma versão:** no console do Amplify → branch `main` → redeploy de um build anterior; ou `git revert` do commit e push.
- **Rodar só na mão (sem automático):** no Actions há o botão **Run workflow** (`workflow_dispatch`); no Amplify, desligar "auto build" da branch e usar **Run job**.

## Variáveis de ambiente (produção)
Ficam nas variáveis do Amplify (nunca no Git): `DATABASE_URL` (RDS, com `sslmode=require`), `NEXTAUTH_SECRET`, `NEXTAUTH_URL`,
`OWNER_EMAIL`, `OWNER_PASSWORD_HASH`, `NEXT_PUBLIC_WHATSAPP_NUMBER`. O `amplify.yml` grava as do servidor no `.env.production` no build.

## Infra na AWS
- **Amplify Hosting** (us-east-1): build, CDN CloudFront e HTTPS.
- **RDS PostgreSQL 18** `maruim-db` (db.t4g.micro): SSL obrigatório, senha aleatória de 40 caracteres, backup automático.
