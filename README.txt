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

PRIMEIRA VEZ - TRES COMANDOS, NESTA ORDEM
  1. No canal de regras/avisos:  !travar-canais
     -> esconde tudo de quem nao se verificou. So o canal onde voce
        rodou o comando e o canal de regras/avisos ficam visiveis.
  2. No canal de verificacao:   !painel-verificacao
     -> manda o painel com os dois menus e o botao.
  3. No canal de atendimento:   !painel-tickets
     -> manda o painel com Denuncia, Parceria e Suporte.

IMPORTANTE: rode !travar-canais NO canal de verificacao, para que ele
fique visivel para quem ainda nao se verificou.

VERIFICACAO (como a pessoa ve)
  1. Escolhe o genero no primeiro menu (Homem, Mulher, Nao binario,
     Prefiro nao dizer)
  2. Informa se tem 18+ no segundo menu
  3. Clica em "Verificar e entrar"
  Resultado: recebe o cargo ✅・Verificado, perde o ❌・Não verificado,
  e o servidor inteiro aparece.

CARGOS (ajuste no topo do index.js)
  CARGO_VERIFICADO      = "✅・Verificado"
  CARGO_NAO_VERIFICADO  = "❌・Não verificado"
  CARGOS_GENERO         = { homem, mulher, nb, prefiro }
  CARGO_ADULTO          = "🔞・18+"
  CATEGORIA_TICKETS     = "🎫・TICKETS"
  LINK_DO_SITE          = "https://mvdeveloepr232.onrender.com/"

TODOS OS COMANDOS
  !ajuda               -> lista tudo
  !chat pergunta       -> conversa com a IA
  !limpar              -> apaga sua memoria de conversa
  !travar-canais       -> esconde tudo de quem nao se verificou
  !painel-verificacao  -> manda o painel de verificacao
  !painel-tickets      -> manda o painel de tickets
  !renomear            -> simula a renomeacao de canais e categorias
  !renomear agora      -> renomeia de verdade
  !listar              -> mostra os nomes atuais

IMPORTANTE
- O bot precisa do proprio cargo ACIMA dos cargos que ele entrega.
  Se der erro ao dar cargo, suba o cargo do bot na lista do servidor.
- Os cargos e a categoria sao criados sozinhos na primeira vez.
- Rode !renomear (sem "agora") primeiro para conferir o relatorio.
