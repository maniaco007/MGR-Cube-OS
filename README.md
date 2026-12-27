<h1 align="center"><img src="imagens/pt/banner.jpg" alt="MGR Cube OS: Swiss em português com visual renovado para o Nintendo GameCube"></h1>

<p align="center">O Swiss do GameCube com vídeos dos jogos, capas, manuais, temas e um programa que prepara o cartão SD</p>

<p align="center">
  🇧🇷 <b>Português</b> · 🇺🇸 <a href="README.en.md">English</a>
</p>

<p align="center">
  Um projeto <a href="https://www.maniacogameroom.com.br/"><b>Maniaco Game Room</b></a> 🎮
</p>

<p align="center">
  <b>Versão atual: 0.3.35</b> (sistema 1.4) · <a href="../../releases/latest">Baixar</a> · <a href="MANUAL.md">Wiki</a> · <a href="NOTAS.md">O que mudou</a>
</p>

<p align="center">
  <img src="imagens/pt/gif-video.gif" width="640" alt="O menu do MGR Cube OS tocando o vídeo de um jogo">
</p>

## O que é

Um fork do [Swiss](https://github.com/emukidid/swiss-gc), o programa que abre jogos do cartão SD no GameCube. Tudo que o Swiss faz continua aqui. O que somamos: um menu novo, os menus em português, o cartão virtual junto com a música do disco e o **Gerenciador**, um programa para Windows que monta o cartão inteiro.

## 📥 Instalar

1. Baixe o `MGR-Cube-OS-Gerenciador-0.3.35.exe` na [release mais recente](../../releases/latest) e abra. Não precisa instalar.
2. Ponha o cartão SD (FAT32 ou exFAT) no PC e escolha-o no alto da janela.
3. Em **Jogos**, adicione a sua pasta. Em **Sistema**, escolha como o seu console liga e marque **Gravar o MGR Cube OS no cartão**.
4. Em **Gravar no cartão**, confira o plano e grave.

Prefere copiar à mão, ou já usa uma versão anterior? Veja [Instalar e atualizar](MANUAL.md#27-instalar-e-atualizar).

## 🔌 Aparelhos

| Situação | Aparelhos |
|---|---|
| ✅ Testado | PicoBoot (Pico RP2040) com SD2SP2 e **CUBE ODE** |
| 🟡 Na teoria já serve, sem teste nosso | GC Loader, PicoBoot em outras placas, KunaiGC, FlippyDrive, Action Replay com SDLoad e chips com gekkoboot (PicoLoader, Qoob, ViperGC) |
| 🚧 Em desenvolvimento | Wiikey Fusion, WASP, WODE, DVD gravado, `boot.gci` para cartão de memória e Wii |

O objetivo é atender todos os aparelhos que usam o Swiss. Veja [o arquivo de cada um](MANUAL.md#em-quais-aparelhos-funciona).

## ✨ No console

| ![Vitrine](imagens/pt/vitrine.png) | ![Leque](imagens/pt/leque.png) |
|---|---|
| ![Estante](imagens/pt/estante.png) | ![Lista](imagens/pt/lista-video.png) |

- 🎬 **Vídeo de cada jogo no menu**, com som.
- 🖼️ **Quatro visuais de carrossel e duas listas**, com frente da caixa, caixa 3D ou disco.
- 📖 **O manual do jogo na tela**, no botão L.
- ⭐ **Recentes, favoritos e tempo de jogo**, no START.
- 🎨 **Temas completos**: cores, fundo, ícones, música e sons. Seis prontos, oito inspirados em jogos e até 48 seus.
- 💾 **Cartões de memória** físicos e virtuais: copiar, exportar, importar, renomear e escolher um cartão virtual para cada jogo.
- 🎧 **Cartão virtual e música do disco ao mesmo tempo.** No Swiss original, cerca de 200 jogos (*Crazy Taxi*, *Mario Kart: Double Dash!!*, *Pikmin*…) perdem um dos dois quando rodam de um adaptador SD.
- 🔄 **Sair do jogo com A + Z + Start** volta ao menu, também em modchips que ligam pelo `ipl.dol`, como o PicoBoot.
- 🎮 **Teste de Controle** que desenha o controle e se mexe com ele, nas quatro portas.
- ⚙️ **Configurações em duas colunas**, com ajuda em cada opção.
- 📺 **Tamanho da Interface**, para TVs de tubo que cortam as bordas.
- 🕒 **Data e hora do console** acertadas pelo menu, e gravadas no próprio GameCube.
- 🌐 **Português e inglês**, trocados na hora.

<p align="center">
  <img src="imagens/pt/gif-visuais.gif" width="410" alt="Trocando o visual do carrossel">
  <img src="imagens/pt/gif-temas.gif" width="410" alt="Os temas">
</p>

## 🖥️ No PC: o Gerenciador

![Gerenciador](imagens/pt/gerenciador-jogos-video.png)

- **Jogos:** reconhece cada um, põe capa, ficha e cheats, e busca vídeo e manual. Lê também `.7z`, `.zip`, `.rar`, `.rvz`, `.wia`, `.gcz` e `.ciso`.
- **Aplicativos:** emuladores e ferramentas, baixados da página de cada autor.
- **Temas, fundos e músicas**, com a tela do console ao lado mostrando o resultado.
- **Abertura do console:** a cor do cubo e o nome que aparece quando ele liga.
- **Seguro:** mostra o plano antes, guarda o que trocar e confere cada arquivo depois de gravar.

Veja [todas as telas](MANUAL.md#28-gerenciador-do-sd-para-windows).

## 🔧 PicoBoot: cartões SD que não ligavam

Alguns cartões caem na tela original do GameCube pelo PicoBoot, mas funcionam bem dentro do Swiss. O motivo que achamos: o carregador do Pico desiste na primeira tentativa quando o cartão demora a responder. **Fizemos um que insiste, como o Swiss faz**, e publicamos o firmware pronto: `MGR-Cube-OS-PicoBoot-1.1.uf2`.

> [!WARNING]
> Testado em **um console só**. Apenas para o Raspberry Pi Pico **RP2040** com a ligação antiga (GP6 e GP7 unidos). Não serve para o Pico 2. Leia o [guia completo](MANUAL.md#29-picoboot-cartões-que-não-ligavam) antes: muitas vezes nem é preciso mexer no Pico.

🚧 **Em desenvolvimento:** o **RP2040-Zero com a ligação antiga** (GP6 e GP7 unidos) e, para as duas placas, Pico e RP2040-Zero, a **ligação nova** (sem a ponte, a dos firmwares v0.4 em diante).

## 🚧 Em desenvolvimento: MGR Online

O próximo passo é o GameCube baixar sozinho capas, cheats, vídeos e atualizações pelo cabo de rede, sem PC. Já funciona no PC e no emulador, mas ainda não rodou em um console e **não faz parte desta versão**. [Em que pé está](MANUAL.md#30-mgr-online-em-desenvolvimento).

## 📚 Documentação

| Documento | 🇧🇷 Português | 🇺🇸 English |
|---|---|---|
| Wiki: todas as telas, opções e botões | [MANUAL.md](MANUAL.md) | [MANUAL.en.md](MANUAL.en.md) |
| O que mudou em cada versão | [NOTAS.md](NOTAS.md) | [NOTAS.en.md](NOTAS.en.md) |
| Gerenciador do SD para Windows | [guias/gerenciador.md](guias/gerenciador.md) | [guias/gerenciador.en.md](guias/gerenciador.en.md) |
| Gerenciador de Cartão de Memória | [guias/cartao-de-memoria.md](guias/cartao-de-memoria.md) | [guias/cartao-de-memoria.en.md](guias/cartao-de-memoria.en.md) |
| Firmware do PicoBoot | [guias/picoboot.md](guias/picoboot.md) | [guias/picoboot.md](guias/picoboot.md#in-english) |

## 🏆 Créditos

- [Swiss](https://github.com/emukidid/swiss-gc), de **emukidid**, **Extrems** e colaboradores: a base de tudo.
- **CodeFly**: o Gerenciador de Cartão de Memória.
- [cubeboot](https://github.com/OffBroadway/cubeboot), de **OffBroadway**: a abertura do console.
- [PicoBoot](https://github.com/webhdx/PicoBoot), de **webhdx**, e [gekkoboot](https://github.com/redolution/gekkoboot), de **redolution**: o firmware do Pico.
- [ScreenScraper](https://www.screenscraper.fr/), [LaunchBox](https://gamesdb.launchbox-app.com/) e [archive.org](https://archive.org/): vídeos, capas e manuais.

Licença: o sistema segue a [GPL-2.0](GPL-2.0.txt) dos projetos originais; o Gerenciador é gratuito e tem a [nossa licença](LICENCA.md). Veja os [projetos de base e terceiros](TERCEIROS.md). Jogos, capas e marcas são dos donos deles, e nenhum jogo vem com o projeto. As fotos foram tiradas no emulador Dolphin, com um disco de demonstração.

## 📝 Blog

Novidades, testes e outros projetos retrô no blog **Maniaco Game Room**: [www.maniacogameroom.com.br](https://www.maniacogameroom.com.br/)
