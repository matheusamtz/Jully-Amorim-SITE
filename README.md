# Jully Amorim · Psicologia

Site da psicóloga Jullyannie (Jully) Amorim, CRP 01/18359, Brasília.

Uma página única em formato de storytelling, em tons de terra (terracota, areia, ocre e eucalipto): abertura com retrato, o encontro, a abordagem, "o peso", citação de Nise da Silveira, arteterapia, para quem é este espaço e como começa, até o formulário de agendamento, que abre o WhatsApp com a mensagem pronta, e o mapa do consultório.

## Arquivos

- `index.html` — o site completo em um único arquivo (estilos, scripts, foto, ilustrações e logo embutidos).
- `logo/` — a assinatura "Jully Amorim" em SVG vetorial, nas cores lavanda, ameixa e branco.
- `assets/fotos/` — retratos da Jully: `jully-retrato-abertura.jpg` (abertura), `jully-banquinho.jpg` (o encontro) e os retratos antigos.
- `assets/ilustracoes/` — o beija-flor em aquarela da citação (`beija-flor-aquarela.jpg`) e as ilustrações da versão anterior (consultório, adolescentes, adultos, grupos, arteterapia).
- `assets/elementos/` — ramo de eucalipto em aquarela com fundo transparente.
- `brandbook/` — brandbook da marca (`brandbook.md`), diagnóstico das peças originais (`diagnostico.md`), tokens de cor, tipografia e espaçamento (`tokens.json`) e as peças de referência.

## Publicar no GitHub Pages

1. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
2. O site fica disponível em `https://matheusamtz.github.io/Jully-Amorim-SITE/`.
3. Para usar o domínio `jullypsicologia.com.br`, adicione-o em **Custom domain** e aponte o DNS para o GitHub Pages.

## Mapa do consultório

No domínio próprio (ou no GitHub Pages) o mapa do Google aparece embutido na seção de contato. Em pré-visualizações que bloqueiam iframes externos, fica no lugar um cartão com o link para o Google Maps.

## Guardar os contatos em uma planilha

Hoje o formulário envia tudo pelo WhatsApp. Para também salvar cada contato, crie um endpoint (Formspree ou Google Apps Script ligado a uma planilha) e preencha a variável no `index.html`:

```js
var LEAD_ENDPOINT = 'https://...';
```

## Dependências externas

Carregadas por CDN: GSAP 3.12.5 + ScrollTrigger (cdnjs), Lenis 1.1.13 (jsDelivr) e as fontes Cormorant Garamond e Jost (Google Fonts). Sem elas o conteúdo aparece completo, porém sem animações.
