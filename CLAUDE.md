# Frei Miguel Lucero: landing (freimiguellucero.com.br)

Responda em português, passo a passo e sem jargão.

Trabalho no PC: ver bicalho743/meu-enxoval-em-dia/docs/CLAUDE-NO-PC.md

## O que é
- **Tipo:** site estático (`index.html`, `privacidade.html`, `termos.html` e fotos). Publicado pelo GitHub Pages a partir
  da `main`, domínio `freimiguellucero.com.br` (arquivo `CNAME`).
- Vendas pela Kiwify (o checkout identifica o produtor). Não é app: Expo, Codemagic, RevenueCat e lojas não se aplicam.
- Contato público: `freimiguel@gmail.com` (desde 20/11/2026; antes era corujalabs.dev@gmail.com).

## Onde paramos (14/12/2026)
- **Esteira de produtos (14/12), venda orgânica:** principal "Diário do Despertar" (Kiwify, ainda com o nome "Caminhando com
  Deus — Uma Jornada de Cura", checkout `CmDZNfS`) a **R$ 19,90** (Diário + certificado). No checkout, **5 order bumps (o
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
  em cada módulo e menu com Instagram (@freimiguellucero) e Suporte (freimiguel@gmail.com). No Diário, o curso virou
  "Diário do Despertar — 21 dias" e o certificado ganhou capa. Cada área mostra só o produto comprado (não juntar cursos
  na área do Diário: quem compra só o Diário receberia os extras de graça).
- **Quiz no ar (14/12):** a `index.html` abre com um quiz de 4 passos (dor, tempo, decisão, oferta), depois os depoimentos,
  "Preparando a sua jornada" e a página de venda com uma faixa personalizada pela resposta 1. Modelo: jornadacomdeus.pages.dev
  (produto "Jornada com Deus", do Solano). Pular o quiz: `?direto=1` ou link com `#`; quem já fez não vê de novo na mesma aba.
- **Depoimentos (14/12):** 4 depoimentos reais de leitores do Jornada com Deus (Márcio, Verônica, Carlos, Ana), no quiz e na
  seção `#depoimentos`, cada um com o nome do material que leu (lista `DEPOIMENTOS` no fim da `index.html`). Círculo com a
  inicial no lugar de foto: não usar rosto gerado por IA para pessoa real.
- **Próximo:** levar ao Diário do Despertar o que o Jornada com Deus tem e o Frei não (atitude prática por dia, orações pela
  família, diário de gratidão, guia "momento a sós"). A área de membros do Jornada pede login no Chrome.
  Pedido "cadastrar no perfil da Tâmara": esclarecer com o Solano.
- **Confirmar** que `freimiguel@gmail.com` é uma caixa do Solano (mandar um e-mail de teste): ele aparece no pedido de reembolso dos termos.
- **Pendente (do Portfólio do Hub):** os PDFs pagos continuam no histórico deste repositório público; tornar o
  repositório privado (o GitHub Pages grátis exige repositório público: avaliar outra hospedagem) ou limpar o histórico.
- **Decidido (30/11):** o nome oficial é **"Diário do Despertar"**. A landing já usa esse nome.
  **Falta o Solano** renomear o produto na Kiwify (hoje "Caminhando com Deus — Uma Jornada de Cura"). Depois disso, apagar
  o aviso sobre o nome do checkout em `index.html` (classe `checkout-note`) e em `termos.html` (seção 1).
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
- **Afiliado Mercado Livre (05/12):** 4 Stories de Natal escritos para o "Meu Diário de Oração 2027 + terço" (R$ 139,
  ~16% de comissão). Não mandar link de afiliado por DM (regra de canais públicos).

## Regras
- Repositório público: nunca colocar chaves, senhas ou dados de compradores.
- Publicar na `main` vai ao ar em 1 a 2 minutos.
