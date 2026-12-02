# Dados Sonoros (`dados-sonoros-acessiveis`)

Estúdio e explorador web no-code de gráficos SVG acessíveis, sonificação determinística via Web Audio API e tabelas semânticas sincronizadas, executado **100% no navegador** com custo zero.

## Funcionalidades

- **Entrada de Dados (`RF-01`):** Colagem de CSV/TSV (vírgula, ponto e vírgula ou tabulação), upload de arquivo `.csv` local (até 512 KB), tabela editável rápida e 3 datasets de exemplo em PT-BR.
- **Gráfico SVG Semântico (`RF-02`):** Modos Barras e Linhas com padrões visuais (`<pattern>`), marcadores geométricos distintos, `<title>`, `<desc>` e tema Alto Contraste (WCAG AAA >= 7:1).
- **Sonificação Determinística (`RF-03`):** Mapeamento Linear e Logarítmico (`220–880 Hz`, com fallback linear para valores `<= 0` e tom fixo `440 Hz` em amplitude zero), Web Audio API com envelope suave (`15ms` ataque / `40ms` decaimento), controles de Reproduzir, Pausar, Parar, Tom Mín/Máx, velocidade (`0.75x`–`2x`) e volume, com fallback seguro caso `AudioContext` não esteja disponível.
- **Exploração por Teclado e `aria-live` (`RF-04`):** Navegação ponto a ponto com `←`/`→`, `Home`/`End`, `Enter`/`Space` e sincronização bidirecional com a tabela semântica (`RF-05`).
- **Resumo Estatístico (`RF-06`):** Contagem, mínimo, máximo, média, mediana, variação e tendência calculados localmente.
- **Exportação Local (`RF-07`):** Download via `Blob` de pacote HTML+SVG autocontido (escapado contra XSS), JSON e CSV.
- **Persistência Local (`RF-08`):** Estado e preferências salvos em `localStorage` (`dados_sonoros_v1_state`) com fallback em memória.

> **Transparência WCAG:** A interface implementa boas práticas estruturais alinhadas à WCAG 2.2 AA, mas não declara conformidade certificada com leitores de tela (NVDA, VoiceOver, JAWS) sem testes reais em QA.

## Execução Local

Requer apenas **Node.js** (testado em `v24.13.1`), sem `npm install`.

```bash
# Rodar toda a suíte de testes
npm test
# ou:
node --test tests/*.test.js

# Iniciar servidor estático local em http://localhost:8080
npm run serve
```

## Versionamento (obrigatório para qualquer agente de IA)

Este site mostra a versão no rodapé, no formato `V X.XXX.YYY`:
- **X**: versão maior. Fixa em `1` até o dono decidir mudar.
- **XXX**: sequência deste site. Sobe 1 a cada publicação e nunca repete nem diminui.
- **YYY**: código do agente que fez a mudança. Tabela completa em [AGENTES.md](AGENTES.md).

Ao mexer neste repositório (Dados Sonoros, dados.olacdev.com), todo agente deve, no mesmo trabalho:
1. Subir a versão em `index.html` (elemento `versao-site` no rodapé): XXX + 1, com o seu YYY. A versão nova é sempre maior que a atual.
2. Registrar a mudança no topo do `CHANGELOG.md`: versão, agente (IA, contexto, código), data e o que mudou.
3. Fazer commit e push na branch principal: a Vercel publica sozinha. Conferir a versão no rodapé do site no ar.
4. Atualizar a própria memória com a versão publicada.
5. Se o seu YYY não estiver em `AGENTES.md`: procurar a sua IA e o seu contexto no `AGENTES.md`, no `CHANGELOG.md`
   e no `README.md` de **todos** os repositórios (lista no AGENTES.md). Se já houver um código para você, use esse.
   Se não houver, criar o próximo código livre e adicioná-lo ao `AGENTES.md` de todos os repositórios da lista.

Exemplo de registro no CHANGELOG:

```
## V 1.001.002 — Claude (Sincronia OlacDev, 002) — 2026-12-03
- Mudou tal coisa.
- Corrigiu tal outra.
```
