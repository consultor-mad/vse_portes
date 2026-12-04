# Landing VSE Negócios e Imóveis × Método Portes

Página de Viabilidade Estratégica da VSE, usando o Método Portes Negócios e Construção.
Replica a estrutura, o quiz de 10 perguntas e a integração de leads da página da Portes.

## Rodar localmente

    node _server.js          # http://localhost:8000

Sem variáveis de ambiente a página abre, mas o envio do formulário responde 503.

## Variáveis de ambiente (servidor)

| Variável | Para quê |
|---|---|
| `CLICKUP_API_TOKEN` | Token pessoal/API do ClickUp. Só no servidor, nunca no código. |
| `CLICKUP_LIST_ID` | ID da lista (ou da view) onde os cards serão criados. |
| `LEAD_TASK_PREFIX` | Opcional. Prefixo do nome do card (padrão: `Lead LP VSE`). |
| `PORT` | Opcional (padrão 8000; o Dockerfile usa 3000). |

## Como o lead chega ao ClickUp

Direto pelo servidor, sem n8n: o quiz faz `POST /api/leads` -> `_server.js` valida,
limita a 5 envios/10 min por IP e cria a tarefa pela API v2 do ClickUp.
O mapeamento das respostas para campos personalizados fica em `clickup-fields.json`
e `clickup-lead.js`. **Esses IDs pertencem à lista da Portes**; para usar outra lista,
é preciso recriar os campos nela e atualizar o JSON.

## Pendências antes de publicar

- Informar o container GTM da VSE (marcado com comentário no `<head>` das duas páginas).
- Definir a lista de destino no ClickUp (a da Portes ou uma da VSE).
- Revisar textos de parceria (rodapé, mensagem final do quiz).

## Testes (sem acesso à API real)

    node tests/clickup-fields.cjs
    node tests/tracking-mvp.cjs
    node tests/simulate-lead.cjs
