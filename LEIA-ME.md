# Quiz Vick Memória — pronto para Cloudflare Pages

## Estrutura

```
site/
├── public/                 ← É ISTO que vai pro Cloudflare Pages
│   ├── quiz-memoria/       ← FUNIL A (quiz) — link: seudominio.com/quiz-memoria/
│   │   ├── index.html      ← o quiz (layout, lógica e CONFIGURAÇÃO no topo)
│   │   └── data/           ← etapas do quiz (quiz.json = versão no ar, quiz-a.json = versão A antiga)
│   ├── _redirects          ← raiz do domínio (/) redireciona para /quiz-memoria/
│   ├── 404.html            ← página de "não encontrado"
│   ├── back/index.html     ← página de BACK REDIRECT (link: seudominio.com/back/)
│   ├── up1/index.html      ← UPSELL 1 (link: seudominio.com/up1/)
│   ├── up2/index.html      ← UPSELL 2 (link: seudominio.com/up2/)
│   ├── _headers            ← cache e segurança do Cloudflare
│   ├── favicon.ico
│   └── assets/
│       ├── img/            ← imagens (avif + webp, vários tamanhos)
│       ├── fonts/          ← fonte Poppins
│       └── report-grid.svg
├── ETAPAS.md               ← mapa do quiz, etapa por etapa
├── wrangler.toml           ← config do Cloudflare (pasta de saída = public)
└── _original/              ← cópia baixada antes da organização (não sobe)
```

## Como publicar no Cloudflare Pages

**Jeito mais simples (arrastar):** Cloudflare → Workers & Pages → Create → Pages →
"Upload assets" → arraste a pasta **public** (não a pasta site inteira).

**Pelo Git:** suba a pasta `site` num repositório. No Cloudflare, deixe
"Build command" vazio e "Build output directory" = `public`.

## Onde mexer (topo do public/quiz-memoria/index.html, bloco "CONFIGURAÇÃO DO SEU QUIZ")

- `transicao` → VSL curta Etapa 1 (meio do quiz, etapas EU 22 / FAM 22) — já preenchido
- `venda` → VSL curta Etapa 2 (última página, VSL) — já preenchido
- `UTMIFY_PIXEL_ID` → seu pixel da Utmify (vazio = desligado)
- `BACK_REDIRECT_URL` → pra onde vai quem tenta sair da página de venda (vazio = desligado)

Os "preload" dos vídeos já estão nas etapas certas: o vídeo da Etapa 1 começa a
carregar na etapa 21 e o da Etapa 2 na etapa 27, pra abrir rápido.

O botão "Continuar Respondendo" da etapa 22 aparece depois de 55 segundos.

## Página de back redirect

Link para colocar no back redirect do checkout: **https://SEU-DOMINIO/back/**

Página de desconto (sem vídeo). Edite o topo de `public/back/index.html`:
- `checkoutUrl` → link do checkout COM o desconto (as UTMs são repassadas)
- `precoDe` / `precoPor` → preços; o valor do desconto é calculado sozinho
- `botao` → texto do botão
- `utmifyPixelId` → pixel da Utmify (opcional)

## IMPORTANTE — vturb
No painel do vturb, adicione o seu domínio do Cloudflare na lista de
domínios permitidos dos dois vídeos. Sem isso o player mostra
"Este domínio não está na lista de domínios permitidos".

## Páginas de upsell

- Upsell 1: **https://stronglifeusa.online/up1/**
- Upsell 2: **https://stronglifeusa.online/up2/**

Vídeo horizontal (16:9): no celular ocupa a largura toda da tela; com o celular
deitado, o vídeo cresce pra caber na tela. O player já começa a carregar no topo da página,
e o Upsell 1 já adianta o player do Upsell 2.

Edite o topo de cada `public/upX/index.html` (bloco "CONFIGURAÇÃO DA PÁGINA"):
- `codigoCheckout` → código do botão de compra 1-clique do seu checkout (aparece abaixo do vídeo)
- `atrasoCheckout` → segundos até esse botão aparecer (0 = na hora)
- `linkRecusar` → link do "Não, obrigado" (ex.: /up2/ no Upsell 1). Vazio = não aparece
- `utmifyPixelId` → pixel da Utmify (opcional)

A cor do aviso "Seu vídeo já começou / Clique para ouvir" (roxo no Upsell 1,
laranja no Upsell 2) é configurada no painel do vturb, em cada player.

## Página B — teste A/B (outra fonte de tráfego)

Link: **https://stronglifeusa.online/guia-memoria/** → checkout direto (sem quiz).
Versão "compliance": sem promessa de cura, sem depoimentos/casos, com aviso de saúde,
garantia de 7 dias, Política de Privacidade e Termos de Uso.

- `public/guia-memoria/index.html` → topo do arquivo: `checkoutUrl`, `preco`, `parcelas`
- Toda venda que sai daqui leva `utm_content=lp-b-guia-memoria` (se o anúncio não mandar outro)
- Preencha [NOME DA EMPRESA], CNPJ/CPF e e-mail em `privacidade/` e `termos/`
