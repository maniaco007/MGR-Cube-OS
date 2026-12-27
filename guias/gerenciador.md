# MGR Cube OS · Gerenciador

[English version](gerenciador.en.md)

Programa para Windows que prepara o cartão SD do GameCube para o MGR Cube OS, o nosso Swiss em PT-BR.

- **Jogos:** lê o cartão, reconhece cada jogo pelo ID do disco e acrescenta os seus: **Adicionar pasta…** pega todos os jogos de
  dentro dela e das subpastas (`.iso`, `.gcm`, `.tgc`, `.fdi`). `Ctrl`, `Shift` e `Ctrl+A` selecionam vários; `Delete` ou **Tirar da lista** tira todos de uma vez.
- **Conversor:** `.7z`, `.zip` e `.rar` (com um jogo dentro; `.rar` dividido também), `.rvz`, `.wia`, `.gcz` e `.ciso` de GameCube entram na lista como os outros e viram `.iso` direto no cartão, ao gravar.
  **Adicionar pasta…** pula pacotes com menos de 3 MB (ROMs de emulador); por **Arquivos…** eles entram. Não ocupa espaço no PC, e o arquivo original não muda. Jogos de Wii ficam de fora: o GameCube não os roda, nem convertidos.
- **Trocar um jogo do cartão:** adicione por **Arquivos…** uma cópia do mesmo jogo (traduzida ou corrigida, por exemplo) e o programa pergunta
  se quer pôr no lugar. A do cartão vai antes para o backup.
- **Lista:** clique no alto de uma coluna para ordenar e no ▾ (ou com o botão direito) para filtrar.
- **Espaço:** ao lado do cartão, o programa mostra o tamanho dele, quanto está livre, quanto a lista vai ocupar e quanto sobra. Avisa
  na hora em que os jogos deixam de caber. Ao adicionar uma pasta, diz quanto ela soma.
- **Prévia:** capa, caixa 3D, disco, vídeo e manual do jogo selecionado, dentro do programa.
- **Renomear…:** dá o título do banco a cada jogo (`Título`, `Título [ID]` ou `Título (Região)`), numa pasta por jogo, soltos em
  `games/` ou onde já estão. Mostra o antes e o depois, mantém os dois discos juntos, acerta recentes, favoritos e início
  automático, e dá para desfazer. Os jogos do PC aparecem em verde e já vão para o cartão
  com o nome escolhido ao gravar; o arquivo do PC não muda.
- **Capas:** frente da caixa, caixa 3D e disco, do banco de capas, nos dois tamanhos do Swiss (carrossel e lista). Vão sempre as
  três, e o direcional C alterna entre elas no carrossel. Dá para escolher outra, enviar uma imagem sua ou ficar sem capa.
- **Ficha:** gênero, ano, jogadores e produtora de cada jogo, que o Swiss mostra na tela.
- **Vídeos:** **Buscar vídeos** baixa do [ScreenScraper](https://www.screenscraper.fr/) o vídeo de cada jogo e converte num clipe
  de 12 segundos com o som do jogo (uns 7 MB) para o Swiss. O som vai num `.mp3` ao lado e se desliga no console,
  em Configurações > **Som dos Vídeos**. Um clipe gravado antes disso é mudo: busque de novo para ter som. **Vídeo do PC…** usa um arquivo seu. O conversor já vem no `.exe`.
- **Manuais:** na aba **Manual** da prévia, **Buscar manual** baixa o do banco (mais de 360 jogos) ou procura no
  [archive.org](https://archive.org/), e **Manual do PC (PDF)…** converte um arquivo seu. Folhas com duas páginas são separadas:
  uma página por imagem, larga o bastante para ler sem ampliar. No Swiss, o botão **L** abre o manual. Um manual gravado antes disso melhora se você o buscar de novo.
- **Cheats:** os do banco vão sempre junto para os jogos que não têm. **Editar cheats…** liga e desliga, muda nome e
  códigos, cria, exclui, importa `.txt` (Gecko) ou `.ini` do Dolphin e procura na internet. Mostra quanto cabe (5.448 bytes ligados)
  e avisa quando o código ainda tem `XX` no lugar do valor. O que estava no cartão vai para o backup antes da troca.
  Códigos iguais entram uma vez só, e a fase vai para o nome quando ele se repete ("Episode IV: Chapter 1 - Story Unlocked"). Os de
  teste e os com `XX` ficam em **Mostrar avançados**: só vão para o cartão se você ligar. Se o cartão foi gravado antes disso, a
  página Jogos mostra **✓ limpar**: os cheats ligados continuam ligados.
- **Aplicativos:** emuladores e ferramentas do console. Escolha na lista e clique em **Baixar os selecionados**: FCE Ultra GX (NES),
  Snes9x GX (SNES), Visual Boy Advance GX (GB, GBC e GBA), Genesis Plus GX (Mega Drive, Sega CD, Master System e Game Gear), CubeSX
  (PS1), Not64 (N64), GCMM (saves do cartão de memória) e CleanRip (copiar discos). Cada um vem da página do autor no GitHub, na versão
  mais nova, e é conferido pelo SHA-256; não vai dentro do programa. **Adicionar do PC…** aceita outro `.dol`, solto ou em
  `.zip`, `.7z` e `.rar`. Nome, autor, descrição, banner e capa já vêm prontos, e você pode trocar tudo. **Adicionar ROMs…** copia os
  seus jogos para a pasta que o emulador lê. No cartão, cada um fica em `apps/<pasta>`, com `default.dol` e `opening.bnr`: aparece
  com banner no Swiss e no cubeboot. Os que já estavam no cartão também podem ser editados.
- **Sistema:** instala ou atualiza o Swiss com o nome que o seu console procura (`ipl.dol`, `KUNAIGC/ipl.dol`, `AUTOEXEC.DOL` ou `boot.dol`).
  Para CUBE ODE e GC Loader, monta o `boot.iso` na hora, com o seu tema dentro.
  Nos outros, vai junto o arquivo que o atalho de sair do jogo (A+Z+Start) usa para voltar ao Swiss. A página avisa
  quando falta no cartão o arquivo que liga o console.
- **Tema do Swiss:** seis prontos, oito inspirados em jogos e até 48 seus no cartão. A tela do console aparece ao lado, com os seus jogos: clique numa parte dela para
  mudar a cor. Dá para trocar o texto do alto, o fundo, os desenhos, a música e os sons. O `.dol` com o tema é montado sozinho na hora de gravar;
  com **Levar todos os meus temas**, você troca entre eles em Configurações > Tema, no console. O tema
  inteiro fica também no cartão e continua quando o Swiss for atualizado.
  - **Temas de jogos:** Mar de Vento, Ilha do Sol, Casa Assombrada, Visor, Jardim Secreto, Corrida Zero, Vila Feliz e Vila Sombria,
    com a imagem e a música originais do jogo. Os 18 ícones, as cores e os sons dos botões são deste projeto, no estilo de cada jogo.
  - **Música e imagem originais:** o programa busca sozinho, ao abrir a página de temas e de novo ao gravar. A imagem oficial vem do
    LaunchBox; a música sai do disco do jogo, se ele estiver na sua lista ou no cartão. Se faltar algum, a página diz qual, e
    **Mostrar a pasta dos jogos…** procura nela sem pôr os jogos na lista. As outras músicas do disco aparecem na aba **Som**. A de Animal
    Crossing vem do vídeo do jogo, porque não existe gravada no disco. O material não vem no programa: fica só no seu PC e no seu
    cartão. Enquanto não chega, o tema usa a imagem e a música feitas para este projeto.
  - **Ícones:** 16 estilos coloridos, aplicados de uma vez. Dá para trocar um só por uma imagem sua ou voltar todos ao original.
  - **Som:** escolha a música e os sons dos botões do tema. **Escolher do PC…** usa uma música sua. No console, a música e os sons se
    desligam em Configurações > Aparência. Ao escolher outro tema, o fundo e a música vão com ele; depois você pode trocar cada um à parte.
- **Fundos e músicas:** o que você escolhe aparece e toca na hora, no volume do console, e vai para o cartão já ligado. Também muda o
  tipo de lista, o visual do carrossel (Vitrine, Leque, Estante ou Clássico), a capa dele e o tamanho da interface. Música em outro formato ou com mais de 4 MB é convertida.
  **✎ Renomear** troca o nome de um fundo ou de uma música, e a configuração e os temas que o usam acompanham.
- **Abertura do console:** cor do cubo e letreiro com o [cubeboot](https://github.com/OffBroadway/cubeboot), com tabela de cores e
  prévia. O letreiro pode ser um texto na cor que você quiser ou uma imagem, que mantém as cores dela. O console dá a ele uma faixa de
  328 × 40 pontos: a margem em volta do desenho é cortada, e imagens largas e baixas ficam maiores. **Instalar** põe o cubeboot em `ipl.dol` e o Swiss em `boot.dol`; **Só a cor e o letreiro** grava apenas o `cubeboot.ini`
  (FlippyDrive ou cubeboot já instalado). Os atalhos de botão que você tiver nele ficam.
- **Atualização:** procura versão nova ao abrir (dá para desligar em Ajuda), confere o SHA-256 e guarda o programa anterior.
  Capas, manuais e cheats novos do banco aparecem ao abrir o programa, sem atualizar nada.

Fora renomear algo que já está no cartão (jogos, fundos e músicas), que age na hora depois de você confirmar, nada vai para o cartão sem passar pela página **Gravar no cartão**, que mostra o plano. Cada arquivo é relido do próprio cartão e conferido depois
de gravado, e o rodapé mostra a porcentagem, a velocidade e o tempo que falta. O que for trocado fica guardado em `%LOCALAPPDATA%\Swiss PT-BR\backups`, e o programa não apaga jogos do cartão.
**Arquivo > Apagar backups antigos…** libera o espaço no PC e deixa os 3 mais novos.

Se a gravação ou a renomeação parar no meio (queda de energia, cartão puxado), leia o cartão de novo: o programa oferece voltar os
nomes de antes e apagar os arquivos incompletos. Se o cartão no leitor não for o que foi lido, ele não grava. Quando algo falha,
os detalhes ficam em **Ajuda > Abrir o registro de erros**.

O cartão precisa estar em FAT32 ou exFAT. No FAT32, o Windows não formata cartões grandes pelo Explorador.

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)
