# CLAUDE.md: site da Optimus Aprendizado

Instruções para o Claude (Claude Code) trabalhar neste repositório. Leia antes de qualquer mudança.

## O que é

Site institucional da **Optimus Aprendizado**, marca da **ANIVOM TECNOLOGIA LTDA** (CNPJ 69.199.407/0001-96). Funciona como vitrine das ferramentas de estudo da empresa. A primeira ferramenta publicada é o **Marca-texto Web**, uma extensão do Chrome para grifar e organizar estudos. Outras virão, por exemplo o Gabarita PDF (gabaritapdf.com.br).

- No ar em **https://www.optimusaprendizado.com.br**. O endereço sem `www` redireciona para ele.
- Hospedagem: **Vercel**, time "Optimus Aprendizado", projeto `site-optimus`, ligado à branch `main` deste repositório. Todo push na `main` é publicado sozinho em 1 ou 2 minutos.
- Site 100% estático, sem framework e sem build na Vercel. Os arquivos da raiz são servidos como estão.

## Estrutura

```
index.html                         GERADO: site completo (página do Marca-texto e imagens pequenas embutidas; as 4 capturas grandes ficam em img/)
marca-texto-web.html               FONTE e página avulsa do Marca-texto Web (também é servida)
privacidade-marca-texto-web.html   GERADO: Política de Privacidade avulsa da EXTENSÃO (URL usada na Chrome Web Store)
privacidade-optimus.html           GERADO: Política de Privacidade do SITE (fontes do Google, hospedagem; sem cookies nem medição); link no rodapé do site
termos-marca-texto-web.html        GERADO: Termos de Uso avulsos
gabarita-pdf.html                  FONTE e página avulsa do gabaritaPDF (estática, não passa pelo build; check.py confere)
img/                               imagens .webp (galeria: sumário, busca e margens em 2560x1600, grifos ainda em 1280x800; prints dos post-its)
src/optimus-aprendizado.fonte.html FONTE da página principal
src/docs/                          FONTE dos textos: privacidade.html (extensão), privacidade-site.html (site), termos.html, ajuda.html
src/head.html                      FONTE do <head> do index.html (title, description, og, favicon)
src/capturas/                      FONTE das imagens da galeria: capturas originais (.png) + gerar.py (monta img/mtw-sumario|busca|margens.webp)
src/build.py                       monta tudo (só usa a biblioteca padrão do Python)
src/check.py                       conferência rápida (ids, âncoras, labels, imagens)
.vercelignore                      impede que src/, CLAUDE.md e README.md sejam publicados
robots.txt · sitemap.xml           para o Google: libera tudo e lista as páginas (atualize o sitemap.xml ao criar ou remover uma página)
vercel.json                        só cabeçalhos de segurança (HSTS, nosniff, Referrer-Policy, Permissions-Policy; dez/2026). Sem bloqueio de moldura (X-Frame-Options) e sem CSP: o site não tem login nem formulário, e uma CSP poderia derrubar as fontes
favicon.ico · apple-touch-icon.png ícone da Optimus para o Google, o Safari e a tela de início do celular
img/og-*.jpg                       imagens de compartilhamento (1200×630) da página principal, do Marca-texto e do gabaritaPDF
```

## Como fazer uma mudança

1. Edite **só as fontes**: `src/optimus-aprendizado.fonte.html`, `marca-texto-web.html`, `src/docs/*.html`, `src/head.html` ou `img/`.
   - **Nunca edite `index.html` à mão.** Ele é sobrescrito pelo build.
   - Em `marca-texto-web.html`, os trechos entre `<!--HELP-->…<!--/HELP-->`, `<!--DOCS-->…<!--/DOCS-->` e `/*DOCCSS*/…/*/DOCCSS*/` são gerados a partir de `src/docs/`. Edite os textos em `src/docs/`, não ali.
2. Rode `python3 src/build.py` e depois `python3 src/check.py`.
3. Se possível, abra `index.html` num navegador, por exemplo com Playwright, e confira no computador e no celular (390px). Teste também **com JavaScript desligado**.
4. Faça o commit **das fontes e dos arquivos gerados juntos** e dê push na `main`.

## Regras técnicas (aprendidas na prática, não quebrar)

- **Tudo que é essencial funciona sem JavaScript.** No navegador do dono do site, o JavaScript chegou a não rodar. Por isso:
  - O botão "Conhecer o Marca-texto Web" é um **link comum** para a página própria `marca-texto-web.html` (pedido do dono em out/2026, para ter um endereço só do Marca-texto, usado no Google Ads). O painel embutido no `index.html` (`#mtw-open`) continua sendo gerado pelo build, mas não tem mais botão que o abra; o endereço antigo `/#marca-texto` redireciona para `marca-texto-web.html`.
  - A galeria de 4 abas usa radios (`.m-gr`) e labels. O zoom das fotos dos post-its usa checkbox (`.zcb`), o da galeria de telas também (`#gzoom`, `.gzcb`: abre a captura em tamanho real, até 2048px de largura, com rolagem), e Ajuda e Termos também (`.dcb`). A **Política de Privacidade não abre em sobreposição**: o link do rodapé do Marca-texto Web abre em nova aba a página avulsa `privacidade-marca-texto-web.html`, que tem URL própria para o dono colar em formulários (Chrome Web Store etc.).
  - As animações (o topo "ruído → foco", "Uma hora de estudo, dois jeitos" e o marca-texto azul animado da missão) são **só CSS**.
  - **Não há faixa de frases (letreiro/ticker) entre o topo e a seção "Origem".** O letreiro rolante foi trocado por uma faixa de "sintonia" e, depois, a faixa inteira foi removida a pedido do dono. Não recolocar sem ele pedir.
  - O JavaScript existe apenas como melhoria: botões Ruído/Foco, tecla Esc, palavras da missão acendendo na rolagem, copiar e-mail.
- **Animações com `prefers-reduced-motion`:** as seções com classe `km` (hero, "Uma hora de estudo" e a frase da missão) continuam animando de propósito, porque são lentas e decorativas. O resto respeita a preferência.
- **Nunca deixe a sequência `</` dentro do `<script>`.** O build já escapa para `<\/`, mas não reintroduza na mão. Um `</body>` dentro de string chegou a cortar o script inteiro.
- A página do Marca-texto embutida no `index.html` tem o CSS escopado em `#marca-texto`, classes com prefixo `m-` e ids com prefixo `mtw-`. Quem faz isso é o build: escreva a fonte com nomes normais.
- **Imagens:** o build embute em base64 só as imagens pequenas. As capturas grandes (`SOLTAS` em `src/build.py`: grifos, sumário, busca, margens) ficam como arquivos em `img/`, com `loading="lazy"`; embuti-las levava o `index.html` a mais de 4 MB. Texto que aparece numa captura não vira nítido por CSS: a captura precisa ter resolução alta (hoje 2560 px de largura). O gerador (`src/capturas/gerar.py`) encaixa cada captura **inteira** na moldura do navegador, sem cortar (cortar deixa palavras pela metade); a moldura se ajusta ao tamanho da captura.
- Fontes (Google Fonts): Bricolage Grotesque (títulos), Instrument Sans (texto) e JetBrains Mono (rótulos). Só use pesos que estão no link das fontes (Bricolage 400/600/800, Instrument Sans 400/500/600, JetBrains Mono 400/500/600): peso que não é carregado vira negrito falso e embaça as letras.

## Google Ads (medição): tag removida em 18/12/2026

- **Decisão do dono (18/12/2026): "Não estamos usando google ads".** A tag do Google (gtag.js, conta `AW-18473282453`) e a conversão "Clique em Testar grátis" foram tiradas de `src/head.html`, `marca-texto-web.html` e `gabarita-pdf.html`. O site **não grava cookies e não usa nenhuma ferramenta de medição**; a Política de Privacidade do site (`src/docs/privacidade-site.html`) diz isso.
- **Não recolocar a tag sem o dono pedir.** Se um dia voltar: (1) banner de cookies com aceitar e recusar, carregando a tag só depois do aceite; (2) atualizar a Política do site **antes**; (3) o bloco vai entre `<!--GTAG-->` e `<!--/GTAG-->` (o `build.py` ainda tira esse bloco das páginas legais); (4) nunca instalar o evento "Compra" em carregamento de página (o site não vende; o pagamento é na Stone). O código antigo está no histórico do Git (antes do PR de 18/12/2026).

## Compartilhamento e Google (item 19 da auditoria, dez/2026)

- Cada página tem `canonical`, `og:url`, `og:image` (1200×630, JPG, endereço completo com `www`) e `twitter:card`: `src/head.html` (página principal, `img/og-optimus.jpg`), `marca-texto-web.html` (`img/og-marca-texto.jpg`) e `gabarita-pdf.html` (`img/og-gabarita.jpg`). As imagens foram desenhadas em HTML com as cores e fontes de cada marca (não são capturas de tela).
- As páginas legais herdam o `<head>` do Marca-texto: o build tira delas o `canonical` e o `og:url`, e a política do site troca a imagem e o ícone pelos da Optimus.
- Ícones: `favicon.ico` (16/32/48, para o Google) e `apple-touch-icon.png` (180) da Optimus; `img/mtw-icon-180.png` e `img/gab-icon-180.png` para as páginas do Marca-texto e do gabaritaPDF. O favicon em SVG embutido continua em cada página.
- `robots.txt` e `sitemap.xml` na raiz. Os endereços do sitemap levam `.html` (a Vercel não tem `cleanUrls` neste projeto).
- **A Política de Privacidade do site não cita nem vincula o gabaritaPDF** (decisão do dono, 06/12/2026).

## Identidade visual

- **Site da Optimus:** azul `#2B5BD7`, cinza `#626A7A`, off-white `#F4F5F7`, texto `#15192B`, azul-claro de grifo `#C4D6FF`. Tem modo escuro (tokens em `:root`). O visual deve ser sóbrio e tecnológico, nunca infantil, e sem cores demais.
- **Logo:** um "O" em traço com um ponto azul no alto à direita, seguido de "Optimus" e "Aprendizado".
- **Logo do Marca-texto Web (nov/2026):** “O” azul-marinho em traço grosso, ponto amarelo `#F2C230` no alto à direita e uma faixa amarela clara `#F7DC74` levemente inclinada atrás da parte de baixo. Arquivo `img/mtw-logo.svg`; o mesmo desenho está inline (classe `mtw-logo`, o “O” usa `currentColor` para virar claro no modo escuro) no título da página do Marca-texto, no card da página principal, no favicon de `marca-texto-web.html` e no canto das imagens da galeria (`compor.js` e `pdf.js`). A captura antiga `img/mtw-grifos.webp` e os prints da própria extensão ainda mostram o ícone antigo.
- **Amarelo é exclusivo do Marca-texto Web**: `#F2C230` e `#F7D04A`, com azul-marinho `#1E3A6E`. Não usar amarelo no restante do site.
- Post-it do **STF em azul** e do **STJ em verde**, como na extensão.

## Decisões de conteúdo já tomadas pelo dono

- Missão: "Facilitar o processo de **aprendizagem**, para que **seu tempo de estudo renda mais**…" O marca-texto azul animado cobre de "para que" até "renda mais." (decisão do dono).
- Público ("Para"): estudantes · quem aprende ao longo da vida · concurseiros · vestibulandos · professores.
- Lista do topo: Objetivo claro, Fonte confiável, Prática ativa, Métodos que funcionam, Progresso visível.
- Removidos a pedido do dono: seção "Como pensamos o aprendizado", selo "NOVO" e Instagram no rodapé do site principal (ele fica só no Marca-texto).
- E-mails: **educa@optimusaprendizado.com** (site) e **marcatextoweb@optimusaprendizado.com** (suporte do Marca-texto). Atenção: os e-mails são `.com`, e o site é `.com.br`.
- Termos de Uso **sem** seção de direito de arrependimento, por escolha do dono (confirmado em 18/12/2026: "Arrependimento de 7 dias só no inglês"; vale para o Marca-texto Web e o gabaritaPDF). A Política de Privacidade **não** nomeia encarregado (DPO).
- Preços do Marca-texto Web (extensão 5.17.0, 20/out/2026): teste de **7 dias** (desde a 5.20, nov/2026: **só com o e-mail + código de 6 números, um teste por e-mail, sem cartão**; depois do teste há uma **versão gratuita** sem prazo: marca-texto em **5 cores (laranja, amarelo, azul, verde e rosa)** e sublinhado preto nos sites (a assinatura libera as outras 10 cores), remover marcações, exportar para pastas, imprimir em A4 e backup; PDFs abrem para leitura); a Política de Privacidade cita o e-mail do teste e o fornecedor **Resend** (envio do código e do e-mail de pagamento confirmado); R$ 9,90 por 30 dias; **anual R$ 49,90 por 12 meses (R$ 4,16 por mês), desde 11/dez/2026**; a antiga “oferta do teste” (anual a R$ 59,90) e o anual de R$ 89,90 **saíram do site e dos Termos**. Cupons de parceiros existem, mas **não divulgar valor de cupom no site** (decisão do dono: é por fora e pode ser temporário); nos Termos só a frase genérica sobre promoções e cupons. Desde a versão 5.9.0 (out/2026) o pagamento é pela **Stone** (links de pagamento, Pix ou cartão), **pré-pago e sem renovação automática**. ExtensionPay e Stripe foram desativados: não citar mais. O plano fica ligado ao e-mail; quem paga por link libera no computador em “já paguei” (até 3 computadores por e-mail). As marcações ficam só no navegador do usuário.
- **Backup das marcações (out/2026):** a extensão baixa um arquivo com marcações, post-its e pastas (guardado onde o usuário quiser) e restaura somando ao que já existe, sem apagar nem duplicar. O arquivo é gerado no computador e **nunca passa pelos nossos servidores**: o texto do site, da Política de Privacidade, dos Termos e da Ajuda diz isso. As marcações também acompanham a lei quando o site é atualizado e aparecem mesmo que a lei seja aberta por outro endereço; sumário, margem e impressão funcionam também em outros sites de legislação (a busca e o resto do painel seguem descritos só para planalto.gov.br).
- **PDF (extensão 5.16.0, out/2026):** a extensão abre e grifa PDFs (ícone → “Abrir PDF no Marca-texto” e escolher o arquivo no computador ou arrastá-lo; PDF de site: baixar e abrir por aqui. **Não citar “Abrir ESTE PDF” nem o botão direito**, decisão do dono). A página tem o destaque “Agora também em PDF” no topo e a seção `#pdf` “Grife seus PDFs”; a Política de Privacidade da extensão tem o item “Arquivos PDF” (processados só no navegador; PDF de site é baixado direto da origem; nada vai aos nossos servidores). A seção mostra `img/mtw-pdfuso.webp` (PDF grifado, gerado por `gerar.py` a partir de `pdfuso.png`) e `img/mtw-pdf.webp` (como abrir), montada por `src/capturas/pdf.js` a partir de `pdf-popup.png` e `pdf-pagina.png`; a janela “Abrir” com arquivos é desenhada (genérica), **nunca usar print das pastas do dono**. Sumário, busca e margens valem para planalto.gov.br **e outros sites cujo conteúdo seja ato normativo** (leis, decretos, resoluções, portarias, provimentos).
- **Texto da página do Marca-texto (out/2026):** segue a transcrição do dono: bloco “Novidades” no topo (teste de 7 dias, PDF, backup, grifos que acompanham a lei), “Como funciona”, PDFs, leis e atos normativos (margem em **4 opções**, sumário com largura ajustável), pastas, privacidade com backup, preço e o parágrafo sobre os dados guardados no teste e na assinatura. A captura `img/mtw-margens.webp` mostra as 4 margens (Estreita, Normal, Larga, Extra larga; Lei 11.079).
- **Organização da página do Marca-texto (out/2026, pedido do dono: "muita informação"):** topo enxuto (título, botões e uma linha de “Novidades” com links para as seções), índice fixo logo abaixo do topo (`.toc`: Como funciona, PDF, Julgados, Leis e sumário, Pastas e A4, Privacidade e backup, Preço), privacidade e backup numa seção só (`#backup`) e, no preço, os textos em 3 quadros (Pagamento, Preços e renovação, Seus dados). O build troca toda âncora `#x` por `#mtw-x` no painel embutido.
- **gabaritaPDF (nov/2026):** página `gabarita-pdf.html` com as cores da marca (bordô `#6E1A2B`, creme `#F8F5EE`, títulos em Lora, como em gabaritapdf.com.br) e o card na página principal. Os textos, planos e preços vêm do próprio gabaritapdf.com.br (desde 23/11/2026: Concurseiro Básico R$ 21,90 / 250 Certo ou Errado ou 125 Múltipla Escolha; Focado R$ 31,90 / 400, ou 200 ME, ou 133 discursivas curtas; Avançado R$ 46,90 / 650, ou 325 ME, ou 216 discursivas curtas, com questõesPDF+; **o Avançado 1.200 (R$ 75,90) e o upgrade 650 → 1.200 (R$ 29,00) estão fora de venda e não devem aparecer no site até o dono avisar que os links da Stone foram renomeados**; tudo pré-pago por 30 dias, Stone, sem renovação automática). **Se os preços mudarem lá, atualize aqui.** A imagem `img/gab-questao.webp` é um exemplo desenhado em HTML (`src/capturas/gabarita.js`), não captura da tela. Suporte: gabaritapdf@optimusaprendizado.com. **Não existe mais o revisãoPDF (resumos): o dono retirou a opção; não citar.**
- **Seção "Nossas ferramentas" da página principal (nov/2026, opção B escolhida pelo dono):** título "Uma ferramenta para cada etapa do estudo.", faixa de passos (1. Leia e grife: Marca-texto Web → 2. Treine com questões: gabaritaPDF) e um card largo por ferramenta, com a imagem alternando de lado, logo, frase, 3 pontos, botão e preço inicial. O símbolo do gabaritaPDF é o "O" da Optimus com o ponto em **bordô `#6E1A2B`** (igual ao `logo-optimus.svg` do gabaritapdf.com.br).
- **Optimus Inglês (dez/2026; nome trocado de "Inglês com Música" em 13/12/2026, decisão do dono):** na seção "Nossas ferramentas", depois do gabaritaPDF, há um **card largo** (como os outros dois) com borda **violeta `#7A4DF2`** (cor do app; violeta só nesse card), o selo **"Em desenvolvimento · testes finais"**, os passos Desenvolvimento ✓ → **Testes finais** (atual) → Lançamento, 3 pontos, o botão "Entrar na lista de espera" (`https://optimusingles.com.br/conheca#lista`; a lista fica no app, repositório `app-ingles-musica`) e a nota "Ainda não está aberto ao público… Grátis para começar · planos em breve" (sem preço até o dono definir com o Andrei). A ilustração é um desenho em HTML/CSS de um player com letra **inventada** (não usar letra de música real, por direitos autorais), marcada "Exemplo ilustrativo". Desde 18/12/2026 (decisão do dono: falar do que o app é hoje), o card fala das **Trilhas Optimus** (músicas criadas com IA para o aprendizado progressivo) e dos **clássicos do inglês em domínio público**; **não citar fornecedora de letras nem "as músicas que você ama"**. O app será lançado no iPhone e no Android (a versão web fica só para os testes). Quando o app abrir: trocar o selo e os passos, pôr print real e incluir o app na faixa de passos.
- **Optimus Inglês no ar no site (18/12/2026, decisão do dono: "vamos por enquanto lançar só no site, quero abrir para o público hoje"):** o card troca o selo para **"Já disponível · no navegador"**, os passos para Desenvolvimento ✓ → No ar no site ✓ → **Apps nas lojas** (atual), o botão para **"Começar grátis"** (`https://optimusingles.com.br/conheca`) e a nota para os preços aprovados (Mensal R$ 39,90, Semestral R$ 179,90 = R$ 29,98/mês). O que vem acima sobre selo, passos, lista de espera e "sem preço" é histórico. Quando os apps chegarem às lojas: trocar o passo atual e a nota.
- **Google Play ainda não (20/12/2026, pedido do dono):** o card voltou a "Já disponível · no navegador", sem link para a Play, porque o app Android só vai para a Produção com a compra pela Play funcionando (a página da Play dava 404). Quando o app estiver publicado: selo "navegador e Android", passos com Android (Google Play) ✓ e o link de texto para a página do app (texto do PR #20 no histórico do Git).
- **iPhone na App Store (23/12/2026):** o card diz "Já disponível · site e iPhone", passos Desenvolvimento ✓ → No ar no site ✓ → iPhone (App Store) ✓ → **Android** (atual), e a nota tem o link de texto da App Store (`https://apps.apple.com/br/app/optimus-ingl%C3%AAs-com-m%C3%BAsica/id6850384107`). Quando o Android for publicado: selo "navegador, iPhone e Android", passo Android ✓ e o link da Play na nota.
- **Android no Google Play (26/12/2026, versão 1.6 aprovada):** o card diz "Já disponível · navegador, iPhone e Android", passos Desenvolvimento ✓ → No ar no site ✓ → iPhone (App Store) ✓ → Android (Google Play) ✓, e a nota tem os links de texto da App Store e do Google Play (`https://play.google.com/store/apps/details?id=br.com.optimusaprendizado.inglesmusica`). O que vem acima sobre o passo atual do Android é histórico.
- **Optimus Inglês em primeiro (31/12/2026, pedido do dono: "Gostaríamos que ele fosse o primeiro que aparecesse na página inicial"):** em "Nossas ferramentas", o card do Optimus Inglês (`#ingles`) vem antes do Marca-texto Web (`#marca-texto-web`, agora com a imagem à direita, `flip`) e do gabaritaPDF (`#gabarita`, imagem à esquerda). A faixa do topo mostra primeiro "Aprenda inglês · Optimus Inglês" (bolinha violeta com nota musical), uma divisória e depois "1. Leia e grife → 2. Treine com questões"; cada item é um link para o seu card (funciona sem JavaScript). O texto diz "Três já estão disponíveis". O violeta `#7A4DF2` vale só para o Optimus Inglês (card e bolinha da faixa).
- **Tutorial em vídeo (dez/2026):** https://youtu.be/4Eof73THPuI . Aparece na página do Marca-texto como **link** (botão "Ver o tutorial" no topo, quadro em "Como funciona") e na Ajuda. **Não incorporar o vídeo (iframe do YouTube)** sem atualizar a Política de Privacidade do site: o player grava cookies e envia dados ao Google/YouTube.
- **Revogados (5.20):** não existe mais "dispositivos revogados escondidos". O certo é: **sumário limpo, sem os revogados** e **a busca também encontra os revogados**.
- **Descrição da loja (5.20, 26/nov/2026):** a página do Marca-texto segue a descrição nova do Chrome: 5 cores favoritas na barrinha, sublinhado/tachado em 5 cores, **Nº** (numera requisitos de 1) a 9)), Revisar também no PDF, busca no PDF, **artigo citado na hora** nas leis, seção `#gratis` (versão gratuita × assinatura; restaurar o backup é só para assinantes). Não usar a frase “vendido pela Anivom, não pelo Google” (o dono pediu para tirar do site).
- **Post-its de julgados (5.20):** o cabeçalho é **"O STF decidiu:" / "O STJ decidiu:"** (sem "que"). A foto `img/mtw-postit-stf.webp` foi ajustada para "O STF decidiu:".
- **15 cores de marca-texto (5.20):** o site fala em **15 cores** (não mais 8); a amostra na página usa os 15 tons da extensão, sem nomes.
- **Fotos da 5.20 (nov/2026):** `img/mtw-grifos.webp` (artigo num site qualquer), `mtw-sumario.webp` (CPC com busca e artigo citado), `mtw-pdfuso.webp`, `mtw-postit-stj.webp` (arts. 49-A e 50 do CC, Tema 1210; o texto da lei é redesenhado em `src/capturas/stj.js` e só o post-it vem do print, para a lei aparecer inteira e na mesma escala da foto do STF) e `mtw-pastas.webp` (nova, na seção de pastas) vieram prontas do dono (2000×1250, já com título e moldura); não são geradas por `gerar.py`.
- **Perda de dados (decisão do dono, out/2026):** **limpar os dados de navegação NÃO apaga as marcações** (não repetir essa frase). O aviso correto é: “desinstalar a extensão apaga as marcações deste navegador — faça o backup antes”.
- Os botões “Assinar o mensal/anual” da seção de preço apontam para os links de pagamento da Stone (os mesmos de LINK_MENSAL e LINK_ANUAL do servidor da extensão).
- **Firefox (out/2026):** a extensão está disponível também no Firefox: https://addons.mozilla.org/pt-BR/firefox/addon/marca-texto-web/ . A página do Marca-texto tem um botão do Firefox ao lado de cada botão do Chrome, e o texto fala em "Chrome e Firefox". Se a extensão for para outro navegador, repita o mesmo padrão.
- Tom: direto, prático, sem jargão, em português do Brasil.

## Pendências

- [x] Links "Testar grátis" e "Começar o teste grátis" apontam para a página da extensão: https://chromewebstore.google.com/detail/marca-texto-web/fdcjcaonndmhomapbncnaeglaoingboj
- [x] Captura de **Grifos** (`img/mtw-grifos.webp`, 1280×800): o dono decidiu manter como está (out/2026). Se um dia mudar, siga o fluxo de `src/capturas/` (incluir `grifos` em `gerar.py` e `compor.js`).
- [ ] Revisão jurídica da Política de Privacidade e dos Termos de Uso.
- [x] Google Ads: tag e conversão removidas do site em 18/12/2026 (o dono não usa Google Ads). Sem banner de cookies, porque o site não grava cookies.
- [x] gabaritaPDF: página `gabarita-pdf.html` e card na seção "Uma ferramenta para cada área de estudo" (nov/2026).
- [ ] Opcional: limpar CSS sem uso na fonte (blocos `/* MÉTODO */` e `/* FUNDADOR */`, de seções que foram removidas).

## Domínio e DNS (Registro.br): não mexer sem necessidade

DNS do Registro.br, em modo avançado:

- `A` `optimusaprendizado.com.br` → `216.198.79.1`
- `A` `www.optimusaprendizado.com.br` → `216.198.79.1`
- `TXT` `www.optimusaprendizado.com.br` → `anthropic-domain-verification-…` **NUNCA APAGAR**. Por causa dele, o `www` usa registro A em vez de CNAME.
