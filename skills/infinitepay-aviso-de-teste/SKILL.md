---
name: infinitepay-aviso-de-teste
description: Use ao lidar com aviso/webhook da InfinitePay.
version: 1.0.0
author: webtecnica
license: MIT
metadata:
  hermes:
    tags: [infinitepay, webhook, pagamentos, deskcommcrm, pr-3590]
    related_skills: [deskcomm-crm-contribuicao, revisao-de-pr-de-terceiros]
---

# Aviso real da InfinitePay (PR #3590 / issue #3509)

## When to Use

- O PR `melgarafael/DeskcommCRM#3590` precisa da prova de webhook real que o mantenedor exigiu.
- Alguém pediu para "validar a InfinitePay", "capturar o aviso do pagamento", ou destravar o PR
  de link de pagamento.
- Antes de mexer em `lib/pagamentos/assinatura.ts` para escolher entre `hmac` e `token`: essa
  escolha depende da captura, não de suposição.
- Rodando no PC do dono, com navegador logado na conta InfinitePay (o único lugar que alcança
  `app.infinitepay.io`).

Colher **um aviso (webhook) real de pagamento** da InfinitePay e publicá-lo no PR
`melgarafael/DeskcommCRM#3590` — no formato que o mantenedor aceita: corpo, cabeçalho
e identificador, **sem nenhum segredo**.

## Por que isso existe

O mantenedor **bloqueou o PR de propósito** até ver um aviso real:

> "o link de pagamento só entra depois que alguém com conta InfinitePay capturar um aviso real
> de teste. É o que mostra o formato, o cabeçalho e o identificador que o provedor manda de
> verdade. Se você tiver conta, um aviso de teste resolve; mostre só a forma, sem colar segredo."

O código (`lib/pagamentos/assinatura.ts`) nasceu com dois modos e **sem saber qual é o real**:

- `hmac` — `X-Assinatura: t=<unix>,v1=<hex64>` (padrão Stripe; o provedor assinaria)
- `token` — `X-Webhook-Token: <segredo>` (token estático)

**A captura já foi feita e a resposta está na seção "Resposta medida" abaixo** — não reabra a
dúvida `hmac` × `token` por suposição nem reproduza a captura só para confirmar o que já está
medido. Re-capture apenas se o provedor mudar de comportamento (ex.: passar a assinar) ou se
aparecer um campo novo no corpo.

## ✅ Resposta medida (aviso real de R$ 1,00 por Pix)

O aviso real **não vem assinado**: nenhum cabeçalho nem campo do corpo traz assinatura, HMAC ou
token (`x-webhook-timestamp` é só uma data). Forma observada no corpo: `event_type`,
`invoice_slug`, `invoice_type`, `amount`, `items[]` (`price`/`quantity`/`description`/
`image_url`/`product_reference`), `order_nsu`.

Três consequências medidas, cada uma derrubou uma suposição do desenho:

1. **Sem assinatura nem token de cabeçalho** ⇒ prova de origem possível é só o segredo na URL
   que nós configuramos ao criar o link (`?t=<segredo>`). É o que o modo `url_token` faz.
2. **O `order_nsu` que mandamos não volta** — o provedor manda um UUID dele, diferente do
   enviado. Usar `order_nsu`/`id` como chave de idempotência dava "id desconhecido": o efeito era
   nenhum e o pagamento não confirmava. A chave é o **`invoice_slug`** (único campo estável entre
   `created`, `settled` e `paid`), com `transaction_nsu` só como reserva — ele **só existe no
   `paid`**.
3. **`settled` pode chegar ANTES de `paid`** ⇒ `settled` conta como pago e o efeito único é do
   compare-and-set da confirmação, não da ordem de chegada. Só o `paid` traz `transaction_nsu`,
   `paid_amount`, `installments`, `capture_method` e `receipt_url` — um schema que exige esses
   campos recusa o `created`/`settled` legítimos.

**Ao publicar o modo mais fraco, declare o limite no texto do PR:** com o segredo na URL, quem
souber a URL pode forjar um `paid`. O que contém o dano é o conjunto — segredo de 16+
caracteres, unicidade de `(org, provedor, external_id)`, compare-and-set na confirmação e
auditoria de quem confirmou — e `hmac` continua preferido, assumindo sozinho se o provedor passar
a assinar. FAIL CLOSED segue valendo: HMAC presente e errado NÃO cai para o token, e ausência de
prova é recusa, nunca aceite.

## O aviso tem DUAS formas: link da API × link do PAINEL

Medido em 31/10/2026 em dois links de R$ 1,00 de cada caminho (o do painel é o campo "URL do Webhook"):

| | link da API (`POST /links`) | link do painel |
|---|---|---|
| notifica | sim | sim |
| `event_type` / `invoice_type` | sempre presentes | **ausentes** |
| `?t=` da URL volta | sim | sim |
| ordem dos parâmetros | muda | muda |
| eventos observados | `created`, `settled`, `paid` | só `paid` |

Consequências para quem consome o aviso — cada uma custou código:

1. **Nunca resolver o evento só pelo campo declarado.** Sem `event_type`, um handler que lê apenas esse campo responde 200 e não marca nada: pagamento recebido, efeito nenhum, e o provedor **não reentrega porque recebeu 200** — falha silenciosa dos dois lados. Infira `paid` apenas por marcador que SÓ existe no `paid` (`transaction_nsu` ou `receipt_url`; `created`/`settled` trazem somente `amount`), registre a inferência no log e mantenha ignorado o corpo sem evento e sem esses marcadores: ausência de informação nunca é prova de pagamento.
2. **Leia parâmetro da URL por NOME, nunca por posição** — a ordem muda entre os dois caminhos.
3. **`invoice_slug` é o código da página do Pix, não o código do link**, e só aparece quando o cliente chega na página: não serve para amarrar o aviso a um recebimento. O vínculo tem de vir da URL que nós geramos (segredo + id do recebimento) — é isso que sustenta o modo `url_token`. Corolário de produto: no link do painel o operador cola a URL à mão, então a tela precisa **mostrar a URL pronta** (com segredo e id), senão o aviso chega sem como saber de quem é.
4. **`paid_amount` pode ser MAIOR que `amount`** (cartão: 1000 pedido / 1010 pago). Conferir valor exige `paid_amount >= amount`; igualdade recusa pagamento legítimo — e quando não se compara valor nenhum, declare isso no PR em vez de deixar implícito.
5. **`created` chega durante o checkout**, não na criação do link, e não traz dado do cliente: não é prova de nada.
6. **Releitura (`payment_check`), se um dia entrar:** funcionou **sem** `X-Api-Key` (embora a doc mande enviar), exige `transaction_nsu` (só o `paid` traz) e `success: true` **não** significa pago — o campo que decide é `paid`.
7. **Código de resposta é contrato de reentrega:** a doc do painel diz que 400 faz o provedor reenviar; reenvio em 5xx não foi medido (`x-webhook-attempt` veio sempre 1). Não troque 5xx por 400 nem o contrário sem medir o reenvio de verdade.

## Pitfalls medidos (não redescubra)

1. **`external_checkout_not_enabled`** — a API responde 404 com esse erro enquanto o checkout
externo não estiver ligado na conta. É o passo zero, e é o que mais trava:
`https://app.infinitepay.io/external-checkout#configuracoes?enabled=true`
2. **Não existe sandbox** documentado. O teste é uma venda real (R$ 1,00) na conta do dono —
o dinheiro volta para ele, menos a taxa.
3. **`price` é em CENTAVOS**: R$ 1,00 = `100`.
4. **`handle` sem o `$`**: a InfiniteTag aparece como `$joaosilva`, use `joaosilva`.
5. **`app.infinitepay.io` é área logada** — `web_extract` cai na tela de login (QR Code).
Só o navegador do dono alcança. Peça print ou use computer-use.
6. **Nomes parecidos**: é **InfinitePay** (com E), não "Infinity Pay". Buscar errado no
GitHub não retorna nada e dá a impressão de que o pedido não existe.

## Procedimento

### 0. Habilitar o checkout externo

Abrir `https://app.infinitepay.io/external-checkout#configuracoes?enabled=true` e ligar.
Sem isso todo `POST /links` falha com `external_checkout_not_enabled`.

### 1. Handle (InfiniteTag)

App InfinitePay → perfil/conta, ou `app.infinitepay.io` → perfil, ou um comprovante de
recebimento ("para `$handle`"). Guardar **sem o `$`**.

### 2. URL de captura

Abrir `https://webhook.site` — gera sozinho uma URL única (`https://webhook.site/<uuid>`).
Não precisa de conta; dura 7 dias. **Deixar a aba aberta**: é onde o aviso aparece.

### 3. Gerar o link apontando o aviso para a captura

```bash
scripts/criar-link-infinitepay.sh <handle> <url-do-webhook.site> [centavos]
```

O script monta `POST https://api.checkout.infinitepay.io/links` com `webhook_url`, `order_nsu`
único (`teste-aviso-3509-<timestamp>`) e valor de R$ 1,00 por padrão. Ele imprime o `url` do
checkout — é o que se abre para pagar.

### 4. Pagar

Abrir o `url` retornado, pagar (Pix é mais rápido) e **clicar em Continuar** para o redirect.

### 5. Colher a prova

No webhook.site, copiar:

- o **corpo** inteiro (JSON)
- **todos os cabeçalhos** da requisição
- o **identificador** que veio (`order_nsu`, `transaction_nsu`, `invoice_slug`)

Campos esperados no corpo (pela doc): `invoice_slug`, `amount`, `paid_amount`,
`installments`, `capture_method`, `transaction_nsu`, `order_nsu`, `receipt_url`, `items`.

Contraste a registrar explicitamente: **quais cabeçalhos vieram** e se algum é assinatura.
É isso que decide entre `hmac` e `token` no `assinatura.ts`.

### 6. Publicar no PR sem segredo

Comentar em `melgarafael/DeskcommCRM#3590` com:

- o corpo em bloco de código, valores sensíveis trocados por `[REDACTED]`
- a lista de cabeçalhos com o **nome** de todos e o valor apenas dos inofensivos
(`content-type`, `user-agent`); qualquer token/assinatura → `[REDACTED]`
- a conclusão: o provedor assina? manda token? não manda nada?
- qual modo do `assinatura.ts` isso confirma

**Nunca** colar: token de webhook, segredo HMAC, chave de API, dado de cliente.
Se o aviso vier com dado pessoal, tarjar antes.

## Onde está o código (para o comentário do PR)

```
lib/pagamentos/assinatura.ts      modos hmac x token x url_token (?t=…), fail closed
lib/pagamentos/confirmar.ts       o que o aviso faz (fecha negócio pelo caminho do Ganhar)
app/api/v1/webhooks/pagamento/[provedor]/route.ts   a rota pública
```

O bloqueio do mantenedor era a prova, não o diff — **não confie em sha de head escrito em prosa**
(esta skill já envelheceu assim): leia o estado real com
`gh pr view <PR> --json state,mergeable,headRefOid`.

## Uso pelo Hermes com navegador

Quando rodando no PC do dono, dá para fazer tudo por computer-use: abrir a página de
configurações, ligar o checkout externo, abrir `webhook.site`, copiar a URL do DOM, rodar o
script no terminal, e ler o corpo/cabeçalhos direto da tela do webhook.site.
O único ponto que **exige o dono** é o pagamento (Pix/cartão).
