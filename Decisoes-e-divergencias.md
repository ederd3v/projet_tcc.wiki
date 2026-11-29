# Decisões técnicas e divergências do RFC

| O que mudou | Por quê | Como seria o "100% RFC" |
|---|---|---|
| Next.js 15.5 em vez de 14 | a linha 14 tinha falha crítica de segurança e parou de receber correções | — (atualizar é a decisão certa) |
| Login próprio (NextAuth + bcrypt + JWT em cookie HttpOnly) em vez de Cognito | cumpre o RF03/RNF03 sem custo extra; o código troca para o Cognito preenchendo 3 variáveis | criar o User Pool e preencher `COGNITO_*` no Amplify |
| Fotos no CDN do Amplify em vez do S3 | catálogo fixo hoje; o Amplify já entrega pelo CloudFront | bucket S3 + upload no painel (RF07) |
| RDS público (com SSL obrigatório) | o Amplify Hosting (SSR) não acessa recursos dentro de VPC privada | RDS em VPC com outro tipo de hospedagem (ECS/Fargate, evolução prevista no RFC) |
| Pedido nasce pelo site, sem cliente | **além do RFC**: o clique já vira pedido "novo"; o dono só associa o cliente | — (melhoria) |
| Domínio próprio adiado | custo; roteiro pronto (Registro.br → Route 53 → Amplify) | registrar `bebidasmaruim.com.br` |
| Painel em TypeScript sem framework | leve (≈20 KB) e rápido no celular; o Next empacota e protege | — |

## Segurança
- Senha do dono só como **hash bcrypt**; sessão em **JWT criptografado** num cookie `HttpOnly; Secure; SameSite=Lax`.
- `middleware.ts` bloqueia `/painel`, `/crm/*` e `/api/crm/*` sem login.
- Toda entrada das APIs validada com **Zod**; preço do pedido do site sempre do banco; regras do RF05 conferidas no servidor.
- `esc()` contra XSS no painel; segredos só nas variáveis do Amplify.

## Limitações conhecidas
- Dois aparelhos editando o painel ao mesmo tempo: vale o último que salvar (pedidos do site protegidos). Evolução: responder 409.
- Sem limite de requisições no `POST /api/pedido-do-site`.
