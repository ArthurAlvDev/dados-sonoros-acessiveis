# Changelog — Dados Sonoros (dados.olacdev.com)

Formato: `## V X.XXX.YYY — Agente (IA, contexto, código) — data`, seguido do que mudou.
A versão publicada aparece no rodapé do site.

## V 1.007.001 — Claude (Sincronia Ortofluent, 001) — 2026-12-16

- Banner com as redes sociais do OlacDev, pedindo para seguir, salvar nos favoritos e voltar todo dia. Fica depois da ferramenta, acompanha os temas do site e tem botão de fechar (some por 30 dias).

## V 1.006.002 — Claude (Sincronia OlacDev, 002) — 2026-12-15

- Tabela editável: campos e botões com 44 px de área de toque.

## V 1.005.002 — Claude (Sincronia OlacDev, 002) — 2026-12-15

- Links de texto passam a usar a cor de destaque do tema. Antes ficavam no azul padrão do navegador, difícil de ler nos temas escuros.

## V 1.004.002 — Claude (Sincronia OlacDev, 002) — 2026-12-15

- Rodapé com a linha "Mais do OlacDev": links para OrtoFluent, Podcast Archive, Game Hub e Cognireflex. O teste de endereços externos passou a aceitar esses quatro, só em links `<a href>`.

## V 1.003.008 — Claude (Projeto Claude, 008) — 2026-12-13

- Tema visual com quatro opções: Automático (igual ao aparelho, padrão), Claro, Escuro (novo, com contraste AA) e Alto contraste.

## V 1.002.008 — Claude (Projeto Claude, 008) — 2026-12-08

- Botões de compartilhar antes do rodapé: só com ícones (WhatsApp, Telegram, X, Facebook, LinkedIn, Instagram, e-mail, copiar link e, no celular, "mais opções"), com o nome no `aria-label` e no `title`. O Instagram não tem link de compartilhar na web: o botão dele copia o link e abre o menu do celular ou o instagram.com. Ícones: Simple Icons (CC0) e Lucide (ISC). Rótulos em PT/EN/ES conforme o idioma da página. Arquivos `src/js/olac-share.js` e `src/styles/olac-share.css`, sem script de terceiros (CSP igual).
- Correção: a CSP (`style-src 'self'`) bloqueava 7 atributos `style` do próprio app. Os pontos e barras do gráfico perdiam o cursor de clique e os botões de exemplo da tela vazia não ficavam centralizados. Agora são classes no CSS (`chart-hit`, `actions-row--center`). Zero violações de CSP no console.
- SEO: imagem de compartilhamento 1200x630 (`og-image.jpg`) com `og:image`, `twitter:image` e cartão grande, para o link aparecer com imagem no WhatsApp, X, Facebook e LinkedIn.
- `AGENTES.md`: linhas dos códigos 007 e 008.

## V 1.001.002 — Claude (Sincronia OlacDev, 002) — 2026-12-07

SEO: og:url, linha Sitemap no robots.txt; sitemap.xml com lastmod 2026-12-07.

## V 1.000.002 — Claude (Sincronia OlacDev, 002) — 2026-12-02
- Início do controle de versão: versão no rodapé (`index.html` (elemento `versao-site` no rodapé)), `AGENTES.md` com a tabela de agentes, este CHANGELOG e a diretiva de versionamento no README.
