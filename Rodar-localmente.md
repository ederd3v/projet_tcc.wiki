# Rodar localmente

Pré-requisitos: **Node.js 22** e um PostgreSQL de teste (o projeto usa um PostgreSQL portátil na porta **5433**; Docker também serve).

```bash
git clone https://github.com/ederd3v/projet_tcc.git && cd projet_tcc
npm ci
cp .env.example .env          # DATABASE_URL apontando para o banco de TESTE (localhost:5433)
npx prisma migrate deploy     # cria as 4 tabelas
npx prisma db seed            # cadastra os 22 produtos (só no banco de teste!)
npm run dev                   # http://localhost:3000  ·  painel em /crm/login
npm test                      # 186 testes
```

Senha do dono em desenvolvimento: gerar o hash com
`node -e "console.log(require('bcryptjs').hashSync('SUA_SENHA', 10))"` e colocar em `OWNER_PASSWORD_HASH`, escapando cada `$` como `\$`.

| Banco | Onde | Dados |
|---|---|---|
| Produção | Amazon RDS (`maruim-db`) | reais — nunca rodar seed ou SQL manual |
| Teste | PostgreSQL local, porta 5433 | inventados ("Embaralhar dados" no painel) |
