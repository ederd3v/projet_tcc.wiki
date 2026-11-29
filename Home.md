# 🍾 Bebidas Maruim — landing page + CRM

Sistema web da **Bebidas Maruim** (licores, kombuchas e ice artesanais de Joinville), do empreendedor **Jaisson Potrich dos Reis**.
TCC de Engenharia de Software — Católica SC · linha **Web Apps**.

| | |
|---|---|
| **Site no ar** | https://main.d16jiora0fzatk.amplifyapp.com |
| **Painel (CRM)** | https://main.d16jiora0fzatk.amplifyapp.com/crm/login (login do dono) |
| **Código** | https://github.com/ederd3v/projet_tcc (`main` = o que está no ar) |
| **Análise estática** | https://sonarcloud.io/project/overview?id=ederd3v_projet_tcc |
| **CI** | https://github.com/ederd3v/projet_tcc/actions |

## O problema
A Maruim vendia só pelo WhatsApp: sem site, sem catálogo atualizado e sem histórico de clientes e pedidos.

## A solução
Um sistema único, publicado na AWS, com duas partes que usam **o mesmo banco PostgreSQL**:
- **Vitrine pública**: catálogo com os produtos ativos; o cliente escolhe a quantidade e o pedido vai pronto para o WhatsApp **e** fica registrado no CRM.
- **CRM do dono** (com login): pedidos em quadro (novo → confirmado → rota → entregue), clientes com histórico, catálogo (liga/desliga, preço, estoque) e gráficos de vendas.

## Páginas
- [[Arquitetura (C4)|Arquitetura-C4]]
- [[Requisitos e casos de uso|Requisitos-e-casos-de-uso]]
- [[Modelo de dados|Modelo-de-dados]]
- [[Fluxos de negócio|Fluxos-de-negocio]]
- [[Testes e qualidade|Testes-e-qualidade]]
- [[CI/CD e deploy|CI-CD-e-deploy]]
- [[Monitoramento|Monitoramento]]
- [[Rodar localmente|Rodar-localmente]]
- [[Decisões e divergências do RFC|Decisoes-e-divergencias]]
