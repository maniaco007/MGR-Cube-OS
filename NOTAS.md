# O que mudou em cada versão

🇧🇷 **Português** · 🇺🇸 [English](NOTAS.en.md)

## MGR Cube OS 0.3.35 (sistema 1.4)

Agora também para **CUBE ODE**, com a tela do jogo e a de cheats refeitas.

![A tela do jogo](imagens/pt/jogo.png)

### Aparelhos

- **CUBE ODE**: o Gerenciador monta o `boot.iso` na hora, já com o seu tema. Testado em um console. O **GC Loader** e outros que ligam pelo `boot.iso` devem funcionar com o mesmo arquivo, sem teste nosso. Em **Sistema**, escolha **GC Loader, CUBE ODE e compatíveis (boot.iso)**.

### No console

- **Tela do jogo refeita**: capa, ficha, classificação de idade, acessórios que o jogo aceita, tempo jogado, cheats ligados e quantos saves você tem, com a data do último. START põe nos favoritos e Z faz o jogo abrir ao ligar, na hora.
- **Tela de cheats refeita**: a lista inteira na tela, com LIGADO e DESLIGADO em cada linha. O X mostra só os ligados.
- **Cheats por revisão do jogo**: um arquivo próprio para cada versão do disco, quando os códigos mudam entre elas.
- **Modo de vídeo sem susto**: se a TV não mostrar o modo escolhido, o menu volta sozinho ao de antes em 10 segundos.

Parte dessas ideias veio do [Indigo](https://github.com/spencernorton/indigo), outro projeto baseado no Swiss.

### Como atualizar

Abra o Gerenciador: ele avisa que há versão nova e se atualiza. Depois, em **Sistema**, marque **Gravar o MGR Cube OS no cartão** e grave. Jogos, saves e configurações ficam. Para a idade e os acessórios aparecerem, as fichas também precisam ser gravadas de novo, o que o programa já faz no mesmo plano.

### Arquivos da release

| Arquivo | Para quê |
|---|---|
| `MGR-Cube-OS-Gerenciador-0.3.35.exe` | O programa que prepara o cartão. É o que a maioria precisa |
| `MGR-Cube-OS-0.3.35-cartao.zip` | Só o sistema, para copiar à mão |
| `MGR-Cube-OS-0.3.35-cartao-ode.zip` | Só o sistema, para CUBE ODE e GC Loader |
| `MGR-Cube-OS-PicoBoot-1.1.uf2` | Firmware do Pico, o mesmo da 0.3.32. Só se o seu cartão não liga |
| `SHA256.txt` | Para conferir os arquivos |

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)

---

## MGR Cube OS 0.3.32 (sistema 1.4)

O Swiss PT-BR agora se chama **MGR Cube OS**. É a maior mudança do projeto: menu novo, e um programa para Windows que prepara o cartão inteiro.

![O vídeo do jogo no menu](imagens/pt/gif-video.gif)

### No console

- **Vídeo dos jogos** no menu, com som, e o **manual do jogo** no botão L.
- **Quatro visuais de carrossel** (Vitrine, Leque, Estante e Clássico) e capa em três tipos: frente, caixa 3D e disco.
- **Recentes e Favoritos** redesenhados, com o **tempo de jogo** de cada um.
- **Temas**: cores, fundo, ícones, música e sons. Trocar o tema traz junto o fundo e a música dele.
- **Configurações** em duas colunas, com ajuda em cada opção e editores próprios para data, endereço de rede e números. Acertar a data também acerta a do próprio GameCube.
- **Informação** nova, com o GameCube girando, e **Teste de Controle** desenhado, nas quatro portas.
- **Cartão de memória físico** também abre em Dispositivo. Cartões virtuais podem ser renomeados, e cada jogo pode usar os seus dois.
- **Sair do jogo com A + Z + Start** volta ao menu também em modchips que ligam pelo `ipl.dol`, como o PicoBoot. Antes, o console caía na tela original.
- **Tela de carregamento** nova, com a capa e o progresso.
- **Leitura do cartão conferida durante o jogo**: um bloco que chega com erro é lido de novo, em vez de ir errado para o jogo.
- Trazidas as correções do Swiss oficial v0.7.0 e v0.7.1 que servem para este projeto.

### No PC

- **Gerenciador do SD** para Windows, em português e inglês, sem instalar: jogos, capas, fichas, cheats, vídeos, manuais, aplicativos, temas, abertura do console e o próprio sistema. [Conheça](MANUAL.md#28-gerenciador-do-sd-para-windows)

### PicoBoot

- **Firmware `MGR-Cube-OS-PicoBoot-1.1.uf2`**, para cartões SD que caíam na tela original. Leia o [guia](MANUAL.md#29-picoboot-cartões-que-não-ligavam) antes: só para o Pico RP2040 com GP6 e GP7 unidos, e testado em um console só.
- **Em desenvolvimento:** o **RP2040-Zero com a ligação antiga** (GP6 e GP7 unidos) e, para as duas placas, Pico e RP2040-Zero, a **ligação nova** (sem a ponte, a dos firmwares v0.4 em diante). Até lá, não grave este arquivo nessas instalações.

### Bom saber

- O sistema foi testado em um GameCube com PicoBoot e SD2SP2. Na teoria já serve também em KunaiGC, FlippyDrive, Action Replay com SDLoad e chips com o gekkoboot.
- **Em desenvolvimento:** os arquivos para os outros aparelhos que usam o Swiss, como GC Loader, Wiikey Fusion, WODE e Wii. Veja [a lista completa](MANUAL.md#em-quais-aparelhos-funciona).
- **MGR Online**, que vai baixar capas e atualizações pelo cabo de rede, está [em desenvolvimento](MANUAL.md#30-mgr-online-em-desenvolvimento) e não faz parte desta versão.

### Arquivos da release

| Arquivo | Para quê |
|---|---|
| `MGR-Cube-OS-Gerenciador-0.3.32.exe` | O programa que prepara o cartão. É o que a maioria precisa |
| `MGR-Cube-OS-0.3.32-cartao.zip` | Só o sistema, para copiar à mão |
| `MGR-Cube-OS-PicoBoot-1.1.uf2` | Firmware do Pico. Só se o seu cartão não liga |
| `SHA256.txt` | Para conferir os arquivos |

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/)

---

## Swiss PT-BR v1.2

> [!IMPORTANT]
> 📺 **Tamanho da Interface: os menus cabem inteiros na TV de tubo**
> As TVs de tubo escondem as bordas da imagem (*overscan*), e os menus do Swiss vão de ponta a ponta da tela — a barra de título, a barra de botões e os nomes dos botões ficavam cortados. Agora dá para encolher a interface de 100% até 80% em **Configurações → Aparência → Tamanho da Interface**. Testado numa TV de tubo (GameCube + SD2SP2).

- ✅ **Fácil de ajustar:** com a opção selecionada, aparecem marcas brancas nos quatro cantos da tela — é só diminuir até ver as quatro. A mudança aparece na hora e fica salva.
- ✅ **Sem bordas pretas:** só os menus encolhem; o fundo de tela continua cobrindo a tela toda.
- ✅ **Nada muda para quem não usar:** o padrão é 100%, idêntico à v1.1, e os jogos não são afetados.
- 🇺🇸 **Projeto também em inglês:** README, wiki, manual do Gerenciador de Cartão de Memória, guia do `tpl-maker` e notas de desenvolvimento agora têm versão em inglês, com links para alternar entre os idiomas.

## Swiss PT-BR v1.1

> [!IMPORTANT]
> 💾🎧 **Cartão de Memória Virtual e Transmissão de Áudio funcionando JUNTOS**
> No Swiss original, quem joga por adaptador SD (SD2SP1/SP2, SD Gecko) ou IDE-EXI tinha que escolher: nos cerca de 200 jogos que tocam música direto do disco — como **Crazy Taxi**, **Mario Kart: Double Dash!!**, **Pikmin** e **Star Fox Adventures** — o jogo ficava **sem música** ou ficava **sem o Cartão Virtual** (ou seja, sem salvar). Agora os dois funcionam ao mesmo tempo, sem configurar nada. É um problema conhecido do Swiss desde 2021 ([emukidid/swiss-gc#493](https://github.com/emukidid/swiss-gc/issues/493)), resolvido neste fork e testado em hardware real (GameCube + SD2SP2).

- ✅ **Como funciona:** o *hypervisor* que o Swiss injeta no jogo precisa caber em 9 KB de memória, e a versão com cartão + áudio passava desse limite. Agora ela é dividida em duas partes: a de sempre e um pedaço de ~1,5 KB no topo da RAM, numa área que o jogo já é instruído a não usar.
- ✅ **Nada para configurar:** basta deixar "Emular Cartão de Memória" ligado e "Emular Transmissão de Áudio" em "Auto" (o padrão).
- ✅ **Crazy Taxi com música de novo:** o paliativo da v1.0, que desligava o áudio do Crazy Taxi para o save funcionar, foi removido — agora ele tem música **e** save.
- 🎵 **Música de Fundo nos menus:** escolha um `.mp3` da pasta `swiss/music/` e ele toca em loop enquanto você navega, com volume ajustável. A música para sozinha ao iniciar um jogo.
- 📚 **Wiki atualizada:** capítulo novo sobre a Música de Fundo e a explicação do novo modo de cartão + áudio.
