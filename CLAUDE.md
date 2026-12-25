# Frei Miguel Lucero: landing (freimiguellucero.com.br)

Responda em português, passo a passo e sem jargão.

Trabalho no PC: ver bicalho743/meu-enxoval-em-dia/docs/CLAUDE-NO-PC.md

## O que é
- **Tipo:** site estático (`index.html`, `privacidade.html`, `termos.html` e fotos). Publicado pelo GitHub Pages a partir
  da `main`, domínio `freimiguellucero.com.br` (arquivo `CNAME`).
- Vendas pela Kiwify (o checkout identifica o produtor). Não é app: Expo, Codemagic, RevenueCat e lojas não se aplicam.
- Contato público: **`freimiguellucero@gmail.com`**, o e-mail da conta do Frei (corrigido em 14/12; de 20/11 a 14/12 a página
  mostrava `freimiguel@gmail.com`, que não é a caixa do Frei; antes disso era corujalabs.dev@gmail.com).

## Onde paramos (24/12/2026)
- **Produto novo no ar (24/12): "A Bíblia contada pelo Frei"**, R$ 19,90, 30 histórias em vídeo, uma por dia, 12 meses.
  Página: `freimiguellucero.com.br/biblia/` (pasta `biblia/`; a história do filho pródigo é a amostra grátis). Checkout Kiwify
  `krzdIkn` (conta da Tâmara), área de membros com o link do app e perguntas comuns. Sem Pixel (venda orgânica) e sem order bump.
  O **app** fica no repositório **privado** `app-biblia-do-frei` (pasta ao lado desta), publicado pelo Render a cada push.
  O endereço completo do app é conteúdo pago: **não escrever aqui** (repositório público); está no README do repositório privado.
  Decisão do Solano: nenhum aviso de IA no produto (só na bio do perfil).
  **Falta (Solano):** ouvir os 30 vídeos e conferir a doutrina (atenção ao 26 e ao 30), testar no Android e no iPhone.
  **Lembrete das 7h desligado:** precisa da chave da OneSignal nos segredos do repositório do app (passos no README dele).
  **Checkout da Bíblia com artes (24/12):** banner com o Frei, 7 dias de garantia, fala do Frei, depoimentos e foto dele, no computador e no
  celular (versões separadas no editor da Kiwify). Artes e fonte em `../biblia-kiwify/`. A página ganhou o bloco da garantia.
  Os depoimentos são 3 dos 4 reais da Jornada com Deus, com o nome do material que cada pessoa leu. O texto para
  pedir os da Bíblia está em `../biblia-kiwify/PEDIDO-DE-DEPOIMENTO.md`.
  **Quiz rápido da Bíblia (24/12):** `/biblia/` abre com 3 perguntas e um resultado que leva à história grátis. Pular: `?direto=1`
  ou link com `#`; não repete na mesma aba. A página do Frei leva à Bíblia pela abertura do quiz, por um bloco no fim e pelo rodapé.
  **App com página inicial (25/12):** Hoje, Histórias, Orações e Meu cantinho; a pessoa escolhe por onde começar (detalhes no README do app). Visual claro no estilo do Oremus. Orações na voz do Frei, mais lentas que os vídeos; vídeos do app e a história grátis a 95% da velocidade.
  O Solano instalou no celular dele. **Falta para o lembrete:** ele entrar na OneSignal e pôr a chave no segredo do repositório do app.
- **ManyChat (24/12):** automação BÍBLIA/biblia LIVE, presa ao vídeo "Seu pai carrega tudo calado", leva a `/biblia/`.
  A legenda desse vídeo já pede "Comenta BÍBLIA" (trocada em 24/12), mas a fala e o texto na tela ainda dizem "Comente Amém".
  **DIÁRIO, FAMÍLIA e PROSPERIDADE: 0 disparos** desde 15/12. Motivos: estão presas a um post antigo e as legendas dos
  últimos vídeos pedem "Comente Amém"; nenhuma pede a palavra. "Diga 'Oi'" tem 307 disparos e 8,9% de clique, e está
  **parada** (não se sabe quem parou). Próximo passo: trocar o final dos vídeos (`CTA-videos-Frei.md`) e prender o gatilho ao vídeo novo.
- **Esteira de produtos (14/12), venda orgânica:** principal "Diário do Despertar" (Kiwify, checkout `CmDZNfS`; renomeado em 14/12 para
  "Diário do Despertar — 21 dias com Deus", com descrição e capa novas) a **R$ 19,90** (Diário + certificado). No checkout, **5 order bumps (o
  máximo)**: 21 Dias pela Prosperidade R$ 9,90, Orações pela Família R$ 9,90, Jornada de Cura com Deus R$ 9,90,
  365 Perguntas de Deus R$ 9,90 e Orações de Batalha R$ 6,90. Cada extra é um produto separado com área de membros própria.
  A página mostra os 5 extras ("adicione no pagamento") e um quadro "Tudo junto" (R$ 66,40); termos.html atualizado.
  Os módulos Jornada de Cura e 365 **foram tirados** da área do principal (a compradora antiga era teste).
- **Produtos novos (14/12):** "Orações pela Família" (30 orações) e "21 Dias pela Prosperidade" (21 dias com "atitude do
  dia"; não promete dinheiro), escritos do zero tomando como modelo os ebooks do "frei da paz" que o Solano mandou
  (não copiados). O texto-fonte e o gerador de PDF ficam fora deste repositório, em
  `Landingpage_freimiguel_jornada/Produtos/Frei Miguel Lucero/fonte/` (`familia.py`, `prosperidade.py`, `gerar.py`,
  `imagens.py` para capas/banner/logo). Os PDFs pagos não entram aqui (repositório público).
  Ideia futura de produto: "Mulher de Fé — 30 dias" (também estava entre os ebooks de referência).
- **Áreas de membros bonitas (14/12):** as 6 áreas (Diário, Família, Prosperidade, 365, Cura, Batalha) estão no tipo
  "Completa", com cor marrom, logo "Frei Miguel Lucero" com o tau, banner do Frei ("Bem-vindo à sua jornada"), capa própria
  em cada módulo e menu com Instagram (@freimiguellucero) e Suporte (freimiguellucero@gmail.com). A seção "Continuar
  assistindo" (mostrava o exemplo "Minha primeira aula") foi tirada das 6 áreas; o PDF da Batalha virou "Orações de Batalha — PDF". No Diário, o curso virou
  "Diário do Despertar — 21 dias" e o certificado ganhou capa. Cada área mostra só o produto comprado (não juntar cursos
  na área do Diário: quem compra só o Diário receberia os extras de graça).
- **Quiz no ar (14/12):** a `index.html` abre com um quiz de 4 passos (dor, tempo, decisão, oferta), depois os depoimentos,
  "Preparando a sua jornada" e a página de venda com uma faixa personalizada pela resposta 1. Modelo: jornadacomdeus.pages.dev
  (produto "Jornada com Deus", do Solano). Pular o quiz: `?direto=1` ou link com `#`; quem já fez não vê de novo na mesma aba.
- **Depoimentos (14/12):** 4 depoimentos reais de leitores do Jornada com Deus (Márcio, Verônica, Carlos, Ana), no quiz e na
  seção `#depoimentos`, cada um com o nome do material que leu (lista `DEPOIMENTOS` no fim da `index.html`).
  **Fotos (15/12):** a dona decidiu "Sem rosto só o vendedor. Depoimento sempre com rosto" e confirmou que a página Jornada com
  Deus é dela. As 4 fotos vieram de lá (`img/depo-*.webp`, campo `foto` de cada depoimento); se a foto falhar, volta a inicial.
  Pedido e retorno em `OpenBot/Shared/direcao-geral/*frei-diario-rostos-depoimentos-2026-12-15.md`.
- **Diário versão 2 (15/12):** o PDF do Diário ganhou o guia "O seu momento a sós com Deus" (2 páginas), uma **atitude do
  dia** (com "☐ Fiz hoje") e um espaço **"Hoje eu agradeço por"** em cada um dos 21 dias, mais linhas para escrever (74 páginas).
  O texto original dos 21 dias foi mantido. Fonte: `Landingpage_freimiguel_jornada/Produtos/Frei Miguel Lucero/fonte/`
  (`diario_dias.py` com os 21 dias, `diario.py` com o resto, gerar com `python gerar.py diario`). Na área de membros do Diário,
  o PDF antigo (`Sinais_De_Deus_Diario_Do_Despertar_21_Dias.pdf`, guardado na pasta Produtos) foi trocado pelo novo. A página de
  venda conta as novidades. (As orações pela família já são o extra "Orações pela Família".)
- **Pixel da Meta (16/12):** até 16/12 a página **não tinha nenhum Pixel**. A dona criou o "Pixel Frei Diario do Despertar"
  (ID `29484206947895800`, portfólio tamaraorganiza, conta de anúncios Low Ticket), já ligado no produto da Kiwify com a API de
  Conversões. Na `index.html` (fim do `<head>`): PageView e ViewContent (R$ 19,90, BRL) ao abrir, e InitiateCheckout no clique de
  qualquer link `pay.kiwify.com.br` (a página espera 0,3 s para o evento sair). A compra (Purchase) é enviada pela Kiwify; não há
  página de obrigado própria (o obrigado é da Kiwify). Conferido no ar em 16/12 no Chrome: os 3 eventos chegam (200).
  Obs.: a Meta descarta o `content_name`; e o Chromium automático (Playwright) é bloqueado como robô, então testar no Chrome normal.
- **Order bump da Batalha (15/12):** a descrição deixou de ser "Adicionar a compra" e passou a dizer o que são as 12 orações.
- Pedido antigo "cadastrar no perfil da Tâmara": esclarecer com o Solano.
- **Histórico limpo (14/12):** os PDFs pagos foram apagados de todo o histórico (git filter-repo + push forçado).
  Cópia do histórico antigo ficou em `scratchpad/backup-landing.git` (temporária). O GitHub ainda serve um PDF antigo
  para quem tiver o código exato de um commit velho; para sumir de vez, pedir ao Suporte do GitHub ("remove cached views")
  ou recriar o repositório. Nunca mais pôr PDF pago neste repositório.
- **Decidido (30/11):** o nome oficial é **"Diário do Despertar"**. A landing, a Kiwify (conta da
  Tâmara, no "Browser 2" do Chrome) e o checkout já usam esse nome (14/12); o aviso do nome antigo saiu da página e dos termos.
- **App do Frei (em estudo, 04/12):** o Solano quer transformar o **Agenda MEI** (`com.agendamei.app`, já na Play, sem vendas)
  no app do Frei. Nada foi alterado no Agenda MEI ainda. Referência de oferta: devocionalmariano.com.br.
- **Regras do Frei afrouxadas (04/12)** na pasta `Frei Miguel Bot` (só commit local, sem repositório no GitHub): venda, emoção e
  temas de graça liberados; ficam fora garantir cura/dinheiro e as proteções para quem está em crise.
- **ManyChat (07/12):** a conta antiga com ~15 mil contatos foi **excluída** (o rascunho de 04/12 sumiu com ela).
  O @freimiguellucero agora está na conta **FreiMiguellucero** (plano grátis, logada no "Browser 1" do Chrome).
  A automação LIVE "Diga 'Oi' para seus novos seguidores" (montada pelo Solano) rodou 221 vezes: 16% abriram, 5 clicaram
  "Sim, quero rezar", 2 clicaram no link de presentes (`meli.la/1Y78rJp`, afiliado Mercado Livre).
  **Editada em 07/12:** o gatilho agora vai direto à mensagem com saudação + oração ("Responder de forma privada"),
  sem o botão "Vamos rezar?". A mensagem antiga "#4" ficou solta no fluxo. Comparar o funil em ~14/12. O link de afiliado
  em DM pode ferir a regra de canais públicos do Mercado Livre; **o Solano decidiu manter (07/12)**.
  **Comparação (14/12, 294 execuções):** a mensagem antiga com botão "Vamos rezar?" teve 27,6% de abertura e 6,2% de clique;
  a mensagem nova com a oração direto tem 33,7% de abertura e 8,6% de clique. Dos 25 que clicaram "Sim, lembrei", 96% abriram
  a mensagem de Natal e 36% (9 pessoas) clicaram no link de presentes (eram 2). A mudança funcionou. O ManyChat está logado
  no **"Browser 3"** do Chrome (o Browser 1 e o 2 estão deslogados).
  **Duas automações rodando (14/12):** (1) **afiliado**: "Diga 'Oi' para seus novos seguidores" (novo seguidor → oração →
  "Sim, lembrei" → link `meli.la/1Y78rJp`) e "LIVRO no Story" (mesmo caminho, quando respondem "livro" num Story);
  (2) **produtos do Frei**: "Produtos do Frei — comentário → Diário do Despertar" (era o rascunho "NÃO LIGAR"; ligada em
  14/12). Quem comenta **DIÁRIO** (ou "diario") no post escolhido recebe no direct o convite com botão para
  `freimiguellucero.com.br/?utm_source=instagram&utm_medium=dm&utm_campaign=diario&utm_content=comentario` e uma resposta
  pública no comentário. O link do botão estava quebrado ("ttps://"), foi corrigido.
  **Plano grátis:** o gatilho de comentário só vale para **um post específico** ("todos os posts" é pago). Para cada vídeo
  novo: abrir a automação → "+ Novo Gatilho" → escolher o post e uma palavra própria (ex.: DIÁRIO, PAZ, FAMÍLIA). Os números
  por gatilho mostram qual vídeo trouxe mais gente. Analisar ~21/12.
  **15/12:** "amém", "deus", "fé" e "oração" saíram das palavras-chave (quase todo mundo comenta amém). Todo vídeo do Frei
  tem que terminar pedindo "comenta DIÁRIO" (fala, legenda e texto na tela). Finais prontos em
  `13-FREI MIGUEL/CTA-videos-Frei.md` (fora deste repositório).
  **Mais duas automações (15/12), LIVE:** "Produtos do Frei — comentário FAMÍLIA → Diário do Despertar" (família/familia) e
  "... PROSPERIDADE → Diário do Despertar" (prosperidade). Decidido pelo Solano: **todas levam à página do Diário**
  (não ao checkout avulso do extra); o direct fala do tema e oferece o extra como complemento; o link muda só a etiqueta
  `utm_campaign=familia`/`prosperidade`. Por enquanto as três estão presas ao mesmo post (o mais recente); a cada vídeo novo,
  pôr o gatilho na automação da palavra que o vídeo pede. Checkouts avulsos (não usar no ManyChat): Família `mSp5JZp`,
  Prosperidade `DzuV6Hc`. Ao digitar no ManyChat, a 1ª letra às vezes some: conferir.
- **Afiliado Mercado Livre (05/12):** 4 Stories de Natal escritos para o "Meu Diário de Oração 2027 + terço" (R$ 139,
  ~16% de comissão). Não mandar link de afiliado por DM (regra de canais públicos).

## Regras
- Repositório público: nunca colocar chaves, senhas ou dados de compradores.
- Publicar na `main` vai ao ar em 1 a 2 minutos.
