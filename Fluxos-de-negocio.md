# Fluxos de negócio completos

## 1. Pedido pelo site → CRM
1. O visitante abre um produto e clica em **Pedir no WhatsApp**; escolhe a quantidade (1 a 50) e vê o total.
2. Ao confirmar: abre o WhatsApp do Jaisson com a mensagem pronta **e** o site chama `POST /api/pedido-do-site` (só produto e quantidade).
3. A API lê o preço **do banco** e grava o pedido `novo`, origem `Site`, sem cliente.
4. No painel (F5), o pedido aparece na coluna **Novo** como "Ainda não identificado".
5. O dono associa o cliente e avança: **confirmado → rota → entregue**. Sem cliente, o sistema não deixa confirmar (RF05).

## 2. Gestão de clientes e histórico
1. Painel → Clientes → **Novo cliente** (nome, telefone, e-mail, bairro, notas).
2. Editar ou **excluir** (RF04).
3. Abrir a ficha: todos os pedidos do cliente, do mais recente ao mais antigo, com total (RF06).

## 3. Gestão do catálogo
1. Painel → Produtos → **desligar** um produto → recarregar o site: ele some da vitrine (RF01/RF07).
2. Alterar **preço** ou **estoque**: o site mostra o preço novo na hora (`revalidate = 0`); os pedidos antigos mantêm o preço da venda.
3. O selo **★ Mais pedido** aparece sozinho no produto mais vendido (a partir de 3 unidades).
