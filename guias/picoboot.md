# MGR Cube OS para PicoBoot / for PicoBoot

`MGR-Cube-OS-PicoBoot-1.1.uf2` é o PicoBoot **v0.3.1** oficial com outro carregador dentro: o que procura o `ipl.dol` no cartão SD.
O original desiste na primeira tentativa quando o cartão demora a responder. O nosso lê o cartão do mesmo jeito que o Swiss e
continua tentando, com um aviso na tela.

**Que versão está no Pico?** Ligue com um cartão que ele não lê: até a **v0.3** ele volta sozinho para a tela de fábrica; da
**v0.3.1** em diante para num texto que termina em `No DOL found! Halting.`

> [!WARNING]
> **A 1.1 foi testada em um console só** (24/12/2026): ligou com um cartão que antes caía na tela de fábrica. A 1.0 não ligava o console e foi retirada: não use. Só para o Raspberry Pi Pico (RP2040) com a ligação antiga, a dos firmwares
> anteriores ao v0.4 (pinos **GP6 e GP7 unidos**). Não serve para o Pico 2 nem para outras placas.

**Em desenvolvimento:** o **RP2040-Zero com a ligação antiga** (GP6 e GP7 unidos) e, para as duas placas, Pico e RP2040-Zero, a **ligação nova** (sem a ponte, a dos firmwares v0.4 em diante).

## Antes de mexer no Pico

1. Grave o cartão que não liga com o Gerenciador 0.3.20 ou mais novo, com a abertura (cubeboot) instalada.
2. **Desligue e ligue o console.** Não use o Reset: depois da primeira partida o Pico só volta a agir quando o console é religado.
3. Se ligar, ou se aparecer um aviso do MGR Cube OS, o Pico está lendo o cartão e não precisa de troca. Se cair na tela de
   fábrica sem aviso nenhum, o carregador do Pico não leu o cartão: siga abaixo.

## Gravar

1. Desligue o console da tomada. Sem um diodo no fio de 3,3 V, solte esse fio antes de ligar o USB.
2. Segure o botão **BOOTSEL** do Pico e ligue o cabo USB no PC. Aparece uma unidade chamada `RPI-RP2`.
3. Copie `MGR-Cube-OS-PicoBoot-1.1.uf2` para ela. A unidade some sozinha quando termina.
4. Tire o USB, refaça a ligação e ligue o console.

SHA-256 do arquivo: `7c6372c50204017ca5b3f572a3e44d3262d6f4719adf4909359f928393075af5`

**Para voltar atrás:** faça o mesmo com o `picoboot.uf2` do [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/releases/tag/v0.3.1).

**O que houve com a 1.0:** o arquivo tinha um buraco nos endereços. O gravador do Pico escolhe o que apagar pelo número do bloco,
então apagou partes que acabara de gravar, e o console recebia um programa estragado. A 1.1 não tem esse buraco. Se uma gravação falhar, o Pico não se perde: o modo BOOTSEL sempre volta.

## In English

`MGR-Cube-OS-PicoBoot-1.1.uf2` is the official PicoBoot **v0.3.1** with a different loader inside, the part that looks for `ipl.dol`
on the SD card. The original gives up on the first try when the card is slow to answer. Ours reads the card the way Swiss does
and keeps trying, with a message on the screen.

**Which version is on the Pico?** Start with a card it cannot read: up to **v0.3** it goes back to the stock menu by itself; from
**v0.3.1** on it stops at a text ending in `No DOL found! Halting.`

**1.1 has been tested on one console only** (2026-12-24): it started with a card that used to land on the stock menu. 1.0 left the console unable to start and was removed: do not use it. Only for the Raspberry Pi Pico (RP2040) with the old wiring, the one used before v0.4 (pins
**GP6 and GP7 joined**). Not for the Pico 2 or other boards.

**In development:** the **RP2040-Zero with the old wiring** (GP6 and GP7 joined) and, for both boards, Pico and RP2040-Zero, the **new wiring** (no bridge, as used by firmware v0.4 and newer).

**First, without touching the Pico:** write the failing card with Manager 0.3.20 or newer, with the boot screen (cubeboot)
installed, then **turn the console off and on**. Do not use Reset: after the first start the Pico stays idle until the power is
cycled. If it starts, or a MGR Cube OS message shows up, the Pico reads the card and needs no change. If you get the stock menu
with no message, the Pico's loader did not read the card.

**To flash:** unplug the console (with no diode on the 3.3 V wire, disconnect that wire before using USB); hold **BOOTSEL**
while plugging the Pico into the PC; copy the file to the `RPI-RP2` drive; unplug, reconnect and turn the console on.
SHA-256 of the file: `7c6372c50204017ca5b3f572a3e44d3262d6f4719adf4909359f928393075af5`

**To go back:** do the same with `picoboot.uf2` from [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/releases/tag/v0.3.1).

**What went wrong with 1.0:** the file had a gap in its addresses. The Pico's bootloader picks what to erase by block number, so it
erased parts it had just written and the console was fed a broken program. 1.1 has no such gap. A failed flash never bricks the Pico: BOOTSEL mode is always there.

## Projetos originais / Original projects

- Firmware: [webhdx/PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/tree/v0.3.1), o arquivo oficial com o carregador trocado. / The official file with the loader replaced.
- Carregador / Loader: [redolution/gekkoboot](https://github.com/redolution/gekkoboot), alterado por nós. / Modified by us.
- Licença dos dois / Licence of both: [GPL-2.0](../GPL-2.0.txt).

Um projeto [Maniaco Game Room](https://www.maniacogameroom.com.br/) / A [Maniaco Game Room](https://www.maniacogameroom.com.br/) project
