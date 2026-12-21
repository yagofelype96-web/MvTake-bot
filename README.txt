BOT MVCOMMUNITY - COM FILA DE CARGOS DO SITE

ARQUIVOS
  index.js     -> o bot
  package.json -> dependencias

VARIÁVEIS NO FADE (Environment)
  DISCORD_TOKEN   = token do bot
  GEMINI_API_KEY  = sua chave do Gemini
  BOT_API_KEY     = a MESMA chave que você pôs no Render
                    (sem ela, a fila de cargos do site fica desligada)

COMO O CICLO FECHA
  1. A pessoa entra no site e escolhe genero e 18+
  2. O site grava a escolha no banco
  3. O bot procura a cada 60 segundos quem escolheu
  4. O bot entrega os cargos no Discord
  5. O bot avisa o site, e o perfil mostra os cargos

COMANDOS DO BOT (por mensagem)
  !ajuda               -> lista tudo
  !chat pergunta       -> conversa com a IA
  !limpar              -> apaga a memoria de conversa
  !travar-canais       -> esconde tudo de quem nao se verificou
  !painel-verificacao  -> painel de verificacao no canal
  !painel-tickets      -> painel de tickets (denuncia, parceria, suporte)
  !renomear            -> simula a renomeacao
  !renomear agora      -> renomeia canais e categorias
  !listar              -> mostra os nomes atuais

REQUISITO
  MESSAGE CONTENT INTENT ligado no portal do Discord (aba Bot).

IMPORTANTE
  O cargo do bot precisa estar ACIMA dos cargos que ele entrega.
