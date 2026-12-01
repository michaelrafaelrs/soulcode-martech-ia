# Aula 16 — Agente n8n e banco de dados

Projeto do Bootcamp Martech e IA da SoulCode, por Michael Rafael. O agente usa linguagem natural para consultar e gerenciar um catálogo de demonstração no Supabase.

**[Abrir o chat público](https://n8n.orionbytech.com.br/webhook/d096af5e-7195-469f-94e8-dfb96ae052eb/chat)** · **[Baixar o workflow](workflow.json)**

## Como foi feito

1. O Chat Trigger recebe a mensagem do visitante e inicia a sessão.
2. O AI Agent usa Gemini para interpretar pedidos e uma memória por sessão para manter o contexto entre mensagens.
3. Ferramentas Supabase consultam e cadastram produtos, alteram preço e estoque separadamente e excluem registros pelo ID. O agente consulta a tabela `produtos` antes de alterar um registro. Se encontrar homônimos, apresenta os candidatos e pede que o usuário escolha o ID.
4. O estoque é armazenado na coluna `estoque` (`int4`). As instruções do agente solicitam confirmação explícita antes de excluir. Quem importar o fluxo deve restringir as credenciais à base de demonstração. A confirmação no prompt orienta o modelo e não substitui controle de acesso no banco.

## Reproduzir

1. Importe `workflow.json` em uma instância n8n com os nós Gemini, AI Agent e Supabase disponíveis.
2. Configure as credenciais do Gemini e do Supabase em cada nó correspondente. A exportação foi baseada na versão publicada e omite referências às credenciais e o identificador original do webhook.
3. Prepare uma tabela `produtos` com os campos usados pelos nós: `id`, `nome`, `ean`, `preco` e `estoque`. Use dados fictícios e crie dois registros com o mesmo nome para testar a seleção por ID.
4. Publique o fluxo na sua instância e use a URL gerada pelo Chat Trigger.

## Roteiro de demonstração

- Pergunte “Qual é o preço e o estoque do Teclado Mecânico?”.
- Solicite a alteração de um produto fictício com nome duplicado e confira se o agente pede o ID.
- Solicite uma exclusão de teste e interrompa antes de confirmar para verificar o pedido de confirmação.

Referência da aula: [projeto de Karoline Prestes](https://github.com/karolineprestesmkt-commits/agent-ia-supabase-n8n).
