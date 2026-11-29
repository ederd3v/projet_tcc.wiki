# Monitoramento e observabilidade

**Ferramentas:** CloudWatch (coleta, nativo da AWS) → **Grafana Cloud** (painel "Maruim — produção (Amplify + RDS)").
O Grafana usa um usuário da AWS **só de leitura** de métricas (não consegue alterar nada).

| Painel | Métrica (CloudWatch) | Para quê |
|---|---|---|
| Requisições por minuto | `AWS/AmplifyHosting` · `Requests` (soma/min) | volume de acesso ao site, painel e APIs |
| Tempo de resposta | `AWS/AmplifyHosting` · `Latency` (média e máximo) | tempo até o primeiro byte |
| Erros 4xx e 5xx | `AWS/AmplifyHosting` · `4xxErrors`, `5xxErrors` | erros do cliente e do servidor |
| Dados entregues | `AWS/AmplifyHosting` · `BytesDownloaded` | peso das páginas e fotos |
| Banco: CPU | `AWS/RDS` · `CPUUtilization` (`maruim-db`) | carga do PostgreSQL |
| Banco: conexões | `AWS/RDS` · `DatabaseConnections` | conexões abertas pelo Prisma |

**Onde ver um erro em produção:** o painel de erros 5xx mostra *quando*; o log do servidor (Amplify → Monitoramento → logs do SSR, via CloudWatch Logs) mostra *o quê*. As APIs registram o erro com `console.error` (ex.: `[api/pedido-do-site]`) e respondem 400 sem expor detalhes.
