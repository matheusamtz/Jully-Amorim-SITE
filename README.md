# Jully Amorim · Psicologia

Site da psicóloga Jullyannie (Jully) Amorim, CRP 01/18359, Brasília.

Uma página única em formato de storytelling, em tons de terra (terracota, areia, ocre e eucalipto): abertura com retrato, o encontro, a abordagem, "o peso", citação de Nise da Silveira, arteterapia, para quem é este espaço e como começa, até o contato pelo WhatsApp e o mapa do consultório.

## Arquivos

- `index.html` — o site completo em um único arquivo (estilos, scripts, foto, ilustrações e logo embutidos).
- `logo/` — a assinatura "Jully Amorim" em SVG vetorial, nas cores lavanda, ameixa e branco.
- `assets/fotos/` — retratos da Jully: `jully-retrato-abertura.jpg` (abertura), `jully-banquinho.jpg` (o encontro) e os retratos antigos.
- `assets/ilustracoes/` — o beija-flor em aquarela da citação (`beija-flor-aquarela.jpg`) e as ilustrações da versão anterior (consultório, adolescentes, adultos, grupos, arteterapia).
- `assets/elementos/` — ramos de eucalipto em aquarela com fundo transparente: `ramo-eucalipto-a.png` e `ramo-eucalipto-b.png` (1000 px, nas cores da paleta, usados no fundo do site) e a folhagem antiga.
- `brandbook/` — brandbook da marca (`brandbook.md`), diagnóstico das peças originais (`diagnostico.md`), tokens de cor, tipografia e espaçamento (`tokens.json`) e as peças de referência.

## Publicar no GitHub Pages

1. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
2. O site fica disponível em `https://matheusamtz.github.io/Jully-Amorim-SITE/`.
3. Para usar o domínio `jullypsicologia.com.br`, adicione-o em **Custom domain** e aponte o DNS para o GitHub Pages.

## Prévia de link e Google

- `assets/og-jully.jpg` é a imagem que aparece quando o link é colado no WhatsApp, Instagram ou Facebook.
- Ícones (beija-flor em aquarela): `favicon.ico` (16, 32 e 48 px) e `favicon-96.png` para a aba, `apple-touch-icon.png` (tela inicial do iPhone), `icon-192.png` e `icon-512.png` com `site.webmanifest` (Android).
- `robots.txt` e `sitemap.xml` avisam o Google sobre o site; envie o sitemap no Google Search Console.
- O endereço usado nas tags é `https://jully-amorim.vercel.app/`. Ao trocar para um domínio próprio, substitua esse endereço no `index.html`, no `robots.txt` e no `sitemap.xml` (busque por `vercel.app`).

## Mapa do consultório

No domínio próprio (ou no GitHub Pages) o mapa do Google aparece embutido na seção de contato. Em pré-visualizações que bloqueiam iframes externos, fica no lugar um cartão com o link para o Google Maps.

## Dependências externas

Carregadas por CDN: GSAP 3.12.5 + ScrollTrigger (cdnjs) e as fontes Cormorant Garamond e Jost (Google Fonts). Sem elas o conteúdo aparece completo, porém sem animações.
