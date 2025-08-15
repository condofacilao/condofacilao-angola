# CondoFácil — Bundle de Landing (PT‑AO, PT‑PT, PT‑BR, EN)

Este pacote contém 4 versões estáticas da landing (uma por idioma) e está pronto para publicar na **Vercel** ou **Netlify**.

## Estrutura
- `index.html` — seletor de idioma
- `pt-AO/index.html`, `pt-PT/index.html`, `pt-BR/index.html`, `en/index.html` — landings
- `vercel.json` — configuração simples para Vercel
- `netlify.toml` — configuração simples para Netlify

## Publicar na Vercel (rápido)
1. Instale a CLI: `npm i -g vercel` (ou use o painel web).
2. Na pasta do bundle: `vercel`  → faça login → aceite as opções padrão.
3. A Vercel gera um URL (ex.: `https://condofacil-landing.vercel.app`).

## Publicar na Netlify
1. No painel Netlify, clique em **Add new site** → **Deploy manually**.
2. Faça upload da pasta inteira `condofacil_landing_bundle_v1/` (ou do ZIP).
3. O site ficará disponível num subdomínio Netlify (pode personalizar depois).

## Alterar o link do WhatsApp
Nos ficheiros `*/index.html`, procure `https://chat.whatsapp.com/` e substitua pelo link real quando necessário.

— CondoFácil / EasyCondo
