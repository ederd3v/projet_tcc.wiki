# Requisitos e casos de uso

Legenda: ✅ atende · ⚠️ atende com diferença (ver [[Decisões e divergências|Decisoes-e-divergencias]])

## Requisitos funcionais
| ID | Requisito | Status | Onde está no código |
|---|---|---|---|
| RF01 | Catálogo com nome, descrição, foto e preço (só produtos ativos) | ✅ | `src/components/CategoryPage.tsx`, `ProductCard.tsx` |
| RF02 | Botão por produto abre o WhatsApp com a mensagem pronta | ✅ | `src/components/BotaoPedir.tsx`, `src/lib/whatsapp.ts` |
| RF03 | CRM exige login do dono | ⚠️ | `src/lib/auth.ts` (NextAuth + bcrypt), `src/middleware.ts` |
| RF04 | Cadastrar, editar e remover clientes | ✅ | `src/painel/telas.ts` (formCliente, detalheCliente) |
| RF05 | Pedido vinculado a cliente, com ao menos 1 item | ✅ | `src/lib/regrasPedido.ts` (painel **e** API) |
| RF06 | Histórico de pedidos de cada cliente | ✅ | `src/painel/telas.ts` (detalheCliente) |
| RF07 | Gerenciar produtos | ⚠️ | painel → Produtos (ligar/desligar, preço, estoque) |
| RF08 | Responsivo | ✅ | Tailwind no site; media queries em `src/painel/painel.css` |

## Requisitos não funcionais
| ID | Requisito | Status | Evidência |
|---|---|---|---|
| RNF01 | Funciona no celular | ✅ | testado em 360–375 px |
| RNF02 | Landing < 2 s no 4G | ⚠️ | Lighthouse celular 87 (meta > 80); LCP ~2,8 s no 4G lento simulado |
| RNF03 | CRM só com autenticação | ✅ | `middleware.ts` protege `/painel`, `/crm/*` e `/api/crm/*` |
| RNF04 | Código em TypeScript | ✅ | 100% TS, modo estrito, `tsc` = 0 erros |

## Casos de uso
| UC | Ator | Caso | Fluxo resumido |
|---|---|---|---|
| UC01 | Visitante | Visualizar catálogo | abre `/`, `/licores`, `/kombuchas` ou `/ice` e vê só os produtos ativos |
| UC02 | Visitante | Pedir pelo WhatsApp | escolhe a quantidade → confirma → abre o WhatsApp com a mensagem e o pedido é registrado no CRM |
| UC03 | Dono | Autenticar-se | `/crm/login` → e-mail e senha → painel |
| UC04 | Dono | Gerenciar produtos | painel → Produtos → liga/desliga, preço, estoque (some do site na hora) |
| UC05 | Dono | Gerenciar clientes | painel → Clientes → cadastrar, editar, excluir |
| UC06 | Dono | Registrar/acompanhar pedido | painel → Pedidos → novo pedido ou arrastar no quadro (exige cliente para confirmar) |
| UC07 | Dono | Consultar histórico | painel → Clientes → ficha com os pedidos (mais recente primeiro, com total) |
