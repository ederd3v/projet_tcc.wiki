# Testes e qualidade

## Testes automáticos (Vitest)
- **186 testes** em 16 arquivos, ao lado do código (`*.test.ts` / `*.test.tsx`), todos passando.
- Banco **simulado**: os testes não precisam de PostgreSQL.
- Registro completo (cada teste + requisito + cobertura): `RELATORIO-DE-TESTES.md` no repositório.

```bash
npm test                 # roda todos
npm run test:cobertura   # cobertura + conferência da meta por camada
```

## Cobertura — meta da linha Web Apps (75% backend / 25% frontend)
Conta **todo o `src`** (site, painel e APIs). `scripts/cobertura-camadas.mjs` separa as camadas e **falha** se alguma ficar abaixo da meta — no CI isso deixa o pipeline vermelho.

| Camada | O que entra | Cobertura |
|---|---|---|
| Backend | `src/app/api`, `src/lib`, `src/middleware.ts` | **92,4%** |
| Frontend | páginas e componentes do site, painel (`src/painel`) | **58,6%** |

## O que os testes garantem (exemplos)
| Regra | Teste |
|---|---|
| Preço vem do banco, nunca do navegador | `src/app/api/pedido-do-site/route.test.ts` |
| Pedido sem cliente não pode ser confirmado (RF05), na tela e no servidor | `src/lib/regrasPedido.test.ts`, `src/app/api/crm/estado/route.test.ts` |
| CRM e API do CRM bloqueados sem login (RNF03) | `src/middleware.test.ts` |
| Senha só como hash bcrypt; e-mail com maiúscula aceito | `src/lib/auth.test.ts` |
| Tela do pedido: quantidade 1–50, total, link do WhatsApp, POST sem preço | `src/components/BotaoPedir.test.tsx` |
| Vitrine só com produtos ativos; selo "Mais pedido" | `src/components/vitrine.test.tsx` |
| Login: senha errada, proteção contra open redirect | `src/app/(site)/crm/login/page.test.tsx` |
| XSS: todo texto do usuário é escapado no painel | `src/painel/util.test.ts` |

## Análise estática e segurança — SonarCloud
- Painel: https://sonarcloud.io/project/overview?id=ederd3v_projet_tcc
- Roda a cada push e PR, pelo GitHub Actions (`sonar-project.properties`), com o relatório de cobertura.
- 1ª análise (29/11/2026): Segurança **A** (0 vulnerabilidades), Confiabilidade **A**, Manutenibilidade **A**, 0% de duplicação.

## Outras garantias
- TypeScript **estrito**, `tsc --noEmit` = 0 erros; ESLint = 0 avisos.
- Revisão por pares: PR #5 (2 bugs achados pelo colega, corrigidos com 8 testes).
