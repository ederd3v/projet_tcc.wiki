# Modelo de dados

Definido em `prisma/schema.prisma`; a estrutura é criada pelas migrações versionadas em `prisma/migrations/`
(`0_init`, `1_campos_do_crm`, `2_pedido_sem_cliente`, `3_status_padrao`), aplicadas no RDS pelo `prisma migrate deploy` a cada deploy.

```mermaid
erDiagram
  CLIENTE ||--o{ PEDIDO : faz
  PEDIDO ||--|{ ITEM_PEDIDO : contem
  PRODUTO ||--o{ ITEM_PEDIDO : aparece_em
  CLIENTE {
    string id PK
    string nome
    string telefone
    string email
    string bairro
    string notas
    datetime criadoEm
  }
  PRODUTO {
    string id PK
    string nome
    string descricao
    float preco
    string fotoUrl
    string categoria
    int volumeMl
    bool ativo
    int estoque
    bool destaque
  }
  PEDIDO {
    string id PK
    string clienteId FK "opcional (pedido do site)"
    datetime data
    string status
    string origem
    string pagamento
    float total
  }
  ITEM_PEDIDO {
    string id PK
    string pedidoId FK
    string produtoId FK
    int quantidade
    float precoUnit "preço da venda"
  }
```

- **`Pedido.clienteId` é opcional**: o pedido feito no site nasce sem cliente (o visitante é anônimo) e o dono associa antes de confirmar (RF05).
- **`ItemPedido.precoUnit`** guarda o preço do momento da venda: mudar o preço do catálogo não altera o histórico (RF06).
- **Status** (`src/lib/status.ts`): `novo → confirmado → rota → entregue` ou `cancelado`.
- **Origem**: `Site` (veio do botão) ou `WhatsApp direto` (lançado pelo dono).
- Excluir um pedido apaga os itens junto (`onDelete: Cascade`).
