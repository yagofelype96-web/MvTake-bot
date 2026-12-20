BOT MVCOMMUNITY - FADEHOST

ARQUIVOS
  index.js     -> o bot
  package.json -> dependencias

VARIÁVEIS DE AMBIENTE (no painel do Fade, nunca no codigo)
  DISCORD_TOKEN   = token do bot no Discord Developer Portal
  GEMINI_API_KEY  = sua chave do Gemini

REQUISITO OBRIGATORIO
  discord.com/developers/applications > seu bot > Bot >
  Privileged Gateway Intents > ligue MESSAGE CONTENT INTENT > Save Changes.

COMANDOS
  !ajuda               -> lista tudo
  !chat pergunta       -> conversa com a IA
  !limpar              -> apaga sua memoria de conversa
  !painel-verificacao  -> manda o painel de verificacao no canal
  !painel-tickets      -> manda o painel de tickets no canal
  !renomear            -> simula a renomeacao de canais e categorias
  !renomear agora      -> renomeia de verdade
  !listar              -> mostra os nomes atuais

BOTAO DO SITE
  O painel de verificacao tem o botao "Abrir o site", que agora aponta para:
    https://mvdeveloepr232.onrender.com/
  Para trocar depois, mude a linha LINK_DO_SITE no topo do index.js.

VERIFICACAO
  "Verificar e entrar" -> entrega o cargo ✅・Verificado
  O cargo e criado sozinho se nao existir.

TICKETS
  Botoes: Denuncia, Parceria e Suporte.
  Cria um canal privado na categoria 🎫・TICKETS.
  Quem ve: quem abriu + o cargo Staff.
  Botao "Fechar ticket" apaga o canal em 5 segundos.

AJUSTES NO TOPO DO index.js
  CARGO_VERIFICADO  = "✅・Verificado"
  CARGO_STAFF       = "Staff"
  CATEGORIA_TICKETS = "🎫・TICKETS"
  LINK_DO_SITE      = "https://mvdeveloepr232.onrender.com/"

IMPORTANTE
- O bot precisa do proprio cargo ACIMA dos cargos que ele entrega.
- Os nomes de canais/categorias ficam na lista NOMES, dentro do index.js.
- Rode !renomear (sem "agora") primeiro para conferir o relatorio.
