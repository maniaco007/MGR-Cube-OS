# Wiki do MGR Cube OS

🇧🇷 **Português** · 🇺🇸 [English](MANUAL.en.md)

O MGR Cube OS é o nosso Swiss para GameCube: a mesma base que abre jogos do cartão SD, com menus em português, capas, vídeos, manuais, temas e um programa para Windows que prepara o cartão. Esta wiki mostra cada tela, opção e botão, e como instalar tudo.

![MGR Cube OS: Swiss em português com visual renovado para o Nintendo GameCube](imagens/pt/banner.jpg)

> Convenção usada neste documento: quando um texto aparece na tela do Swiss, mostro `EN / PT-BR` na primeira menção de cada opção, e depois uso só o nome em português no restante do texto.

## Índice

- [Comece aqui](#comece-aqui)

1. [Como o Swiss é organizado](#1-como-o-swiss-é-organizado)
2. [Navegador de arquivos](#2-navegador-de-arquivos)
3. [Abrindo um arquivo (A)](#3-abrindo-um-arquivo-a)
4. [Favoritos (Autoload ⭐) e Pasta de Inicialização](#4-favoritos-autoload--e-pasta-de-inicialização)
5. [Ordenação, arquivos ocultos e filtros](#5-ordenação-arquivos-ocultos-e-filtros)
6. [Lista de Recentes](#6-lista-de-recentes)
7. [Gerenciar Arquivo (Z) — copiar, mover, excluir, renomear](#7-gerenciar-arquivo-z--copiar-mover-excluir-renomear)
8. [Seleção de Dispositivo](#8-seleção-de-dispositivo)
9. [Barra de opções inferior (B)](#9-barra-de-opções-inferior-b)
10. [Combos escondidos e curiosidades](#10-combos-escondidos-e-curiosidades)
11. [Menu de Configurações — visão geral](#11-menu-de-configurações--visão-geral)
12. [Configurações: Aparência e Navegação](#12-configurações-aparência-e-navegação)
13. [Configurações: Console, Vídeo e TV, Início e Cartão](#13-configurações-console-vídeo-e-tv-início-e-cartão)
14. [Configurações: Rede e Servidores](#14-configurações-rede-e-servidores)
15. [Configurações: Todos os Jogos e Desenvolvedor](#15-configurações-todos-os-jogos-e-desenvolvedor)
16. [Configurações: vídeo e controle dos jogos](#16-configurações-vídeo-e-controle-dos-jogos)
17. [Dispositivos e conectividade suportados](#17-dispositivos-e-conectividade-suportados)
18. [Reset dentro do Jogo (IGR)](#18-reset-dentro-do-jogo-igr)
19. [Cheats (motor WiiRD)](#19-cheats-motor-wiird)
20. [Múltiplos discos e imagens TGC](#20-múltiplos-discos-e-imagens-tgc)
21. [Tela de Informações do Sistema](#21-tela-de-informações-do-sistema)
22. [Capas de jogo (covers) e wallpapers](#22-capas-de-jogo-covers-e-wallpapers)
23. [Teclado virtual e caixas de mensagem](#23-teclado-virtual-e-caixas-de-mensagem)
24. [Gerenciador de Cartão de Memória](#24-gerenciador-de-cartão-de-memória)
25. [Música de Fundo](#25-música-de-fundo)
26. [Temas, tipos de capa, vídeos, favoritos e teste de controles](#26-temas-tipos-de-capa-vídeos-favoritos-e-teste-de-controles)
27. [Instalar e atualizar](#27-instalar-e-atualizar)
28. [Gerenciador do SD para Windows](#28-gerenciador-do-sd-para-windows)
29. [PicoBoot: cartões que não ligavam](#29-picoboot-cartões-que-não-ligavam)
30. [MGR Online, em desenvolvimento](#30-mgr-online-em-desenvolvimento)

- [Apêndice A — Estrutura de pastas no SD](#apêndice-a--estrutura-de-pastas-no-sd)
- [Apêndice B — Tabela mestra de todos os botões](#apêndice-b--tabela-mestra-de-todos-os-botões)
- [Apêndice C — Observações técnicas e pontos de atenção](#apêndice-c--observações-técnicas-e-pontos-de-atenção)

---

## Comece aqui

| Eu quero… | Vá para |
|---|---|
| Instalar ou atualizar | [Instalar e atualizar](#27-instalar-e-atualizar) |
| Pôr jogos, capas, vídeos e temas no cartão pelo PC | [Gerenciador do SD para Windows](#28-gerenciador-do-sd-para-windows) |
| Resolver um cartão que não liga pelo PicoBoot | [PicoBoot: cartões que não ligavam](#29-picoboot-cartões-que-não-ligavam) |
| Saber de cada botão | [Tabela de botões](#apêndice-b--tabela-mestra-de-todos-os-botões) |
| Saber o que vem depois | [MGR Online, em desenvolvimento](#30-mgr-online-em-desenvolvimento) |

### O que ele tem de novo

![O vídeo do jogo tocando na Vitrine](imagens/pt/gif-video.gif)

- **O vídeo do jogo toca no menu**, com som, quando você para em cima dele. [Ver](#26-temas-tipos-de-capa-vídeos-favoritos-e-teste-de-controles)
- **Quatro visuais de carrossel** (Vitrine, Leque, Estante e Clássico) e três capas (frente, caixa 3D e disco), trocados no direcional C.
- **Manual do jogo na tela**, no botão L.
- **Recentes, favoritos e tempo de jogo**, no START.
- **Temas** com cores, fundo, ícones, música e sons, oito deles inspirados em jogos.
- **Configurações em duas colunas**, com ajuda em cada opção. [Ver](#11-menu-de-configurações--visão-geral)
- **Teste de Controle** que desenha o controle e mexe junto com ele.
- **Cartões de memória**: físicos e virtuais, com cópia, exportação e um cartão virtual por jogo. [Ver](#24-gerenciador-de-cartão-de-memória)
- **Cartão virtual e música do disco ao mesmo tempo**, em cerca de 200 jogos que antes perdiam um dos dois.
- **Sair do jogo com A + Z + Start** volta ao menu, também em modchips que ligam pelo `ipl.dol`. [Ver](#18-reset-dentro-do-jogo-igr)

![Trocando o visual do carrossel](imagens/pt/gif-visuais.gif)

> As fotos desta wiki foram tiradas no emulador Dolphin, com um disco de demonstração no lugar do cartão SD e saves de exemplo. No console a tela é a mesma, mas o seu modelo, a temperatura e os aparelhos ligados mudam. Capas e marcas dos jogos são dos donos delas e aparecem só para mostrar o programa.

---

## 1. Como o Swiss é organizado

- Todo texto do Swiss existe em inglês e em português: o idioma da interface é escolhido em **Configurações → Aparência → Idioma do Swiss** e não afeta o idioma que os *jogos* usam (isso é outra opção, ver [Idioma do Sistema](#12-configurações-aparência-e-navegação)).
- As configurações ficam salvas em três lugares diferentes:
  - **SRAM do console** — opções de hardware que sobrevivem mesmo sem cartão de configuração (Modo de Inicialização, Som, Vídeo, Idioma do Sistema, Posição da Tela, Dispositivo de Configuração, calibração de temperatura).
  - `swiss/settings/global.ini` (ou o antigo `swiss.ini`, migrado automaticamente) — todas as demais configurações globais.
  - `swiss/settings/game/<ID-DE-4-LETRAS>.ini` — configurações específicas de um jogo (só grava o que for **diferente** do padrão).
- Um recorte importante: **algumas senhas de rede (FSP, FTP, SMB) são salvas em texto puro** no `global.ini`, só aparecem mascaradas (`*****`) na tela.

---

## 2. Navegador de arquivos

| ![Carrossel](imagens/pt/vitrine.png) | ![Lista](imagens/pt/lista.png) | ![Lista larga](imagens/pt/lista-larga.png) |
|---|---|---|
| Carrossel | Lista | Lista larga |

O Swiss tem **três layouts visuais diferentes** para o navegador de arquivos, escolhidos em Configurações → Navegação, e cada um pode ser usado num contexto diferente ao mesmo tempo:

| Layout | Onde se aplica | Configuração | Visual |
|---|---|---|---|
| **Lista** (Standard) | Pastas em geral | `Lista de Arquivos` | Lista de uma coluna + caixa de armazenamento/capa à esquerda |
| **Lista larga** (Fullwidth) | Só dentro de uma pasta chamada `apps` ou `games` | `Lista na Pasta de Apps` / `Lista na Pasta de Jogos` | Lista de uma coluna ocupando a tela toda, com barra de dispositivo mais enxuta |
| **Carrossel** (Carousel) | Onde for configurado | idem acima | Quatro visuais: Vitrine, Leque, Estante e Clássico (ver "Visual do Carrossel") |

Por padrão, o fork já vem configurado com **Fullwidth** para `/apps` e `/games`, e **Standard** para o resto.

Como os três layouts têm eixos de navegação diferentes (lista rola vertical, carrossel rola horizontal), a tabela abaixo já separa isso:

| Botão | Lista / Lista larga | Carrossel |
|---|---|---|
| **Cima/Baixo** (ou analógico) | Move a seleção 1 item | Pula 9 itens; na Estante, troca de fileira |
| **Esquerda/Direita, L/R** | Pula 8 (Lista) ou 7 (Lista larga) itens (paginação) | Move a seleção 1 item; na Estante, **L/R** pula 12 |
| **A** | Entra na pasta / sobe um nível / abre ou inicia o arquivo | idem |
| **X** | Sobe direto para a pasta pai, não importa o que está selecionado | idem |
| **Y** | Alterna ordenação Nome ↔ Tamanho | idem |
| **Z** *(precisa de "Gerenciamento de Arquivos" ligado)* | Sobre um arquivo/pasta: abre o menu **Gerenciar**. Sobre o item ".." (voltar): alterna o favorito ⭐ da pasta atual | idem |
| **START** *(precisa da Lista de Recentes ligada)* | Abre a lista de **Recentes** | idem |
| **B** | Move o foco para a barra de opções inferior | idem |
| **Clap/microfone do Bongo (DK Konga)** | Easter egg — ver [seção 10](#10-combos-escondidos-e-curiosidades) | idem |

Arquivos e pastas ocultos aparecem com 50% de transparência quando "Mostrar Arquivos Ocultos" está ligado.

---

## 3. Abrindo um arquivo (A)

| ![A tela do jogo](imagens/pt/jogo.png) | ![O carregamento](imagens/pt/carregando.png) |
|---|---|
| A tela do jogo | O carregamento |

Ao pressionar **A** sobre um arquivo reconhecido, o Swiss decide o que fazer pela extensão:

| Extensão | O que acontece |
|---|---|
| `.bin` `.dol` `.dol+cli` `.elf` | Inicia como homebrew (`boot_dol()`) |
| `.fpkg` | Em dispositivos FlippyDrive/FlippyFlash: reinicia e regrava o firmware do RP2040 |
| `.fzn` | Grava firmware em dispositivos WKF/WASP (exige exatamente `0x1D0000` bytes) |
| `.fdi` `.gcm` `.iso` `.tgc` | Inicia o jogo (`load_game()`), se o dispositivo suportar imagens de disco |
| `.gcz` `.rvz` | Recusado — pede para descomprimir primeiro com NKit ou Dolphin |
| `.mp3` | Abre o tocador de MP3 embutido |
| Qualquer outra | "Tipo de arquivo desconhecido!", ou abre o menu **Gerenciar** se "Gerenciamento de Arquivos" estiver ligado |

Depois de escolher um jogo bootável, aparece a tela do jogo (`info_game()`). Ela mostra a ficha, o tempo jogado, a classificação de idade, os acessórios que o jogo aceita, quantos cheats estão ligados e quantos saves ele tem nos cartões, com a data do último. As opções:

- **A** — Iniciar (ou "Inicialização Limpa" se configurado como padrão)
- **L + A** — força uma **Inicialização Limpa** (reinício "seco", sem nenhum patch aplicado — útil para jogos sensíveis a modificações; restrições de região do jogo original voltam a valer)
- **B** — Cancelar e voltar (desabilitado em dispositivos WODE, que não conseguem voltar)
- **X** — Abre as configurações específicas daquele jogo (vídeo, controle e save)
- **Y** — Abre a tela de **Cheats**
- **START** — Põe o jogo nos favoritos, ou tira
- **Z** — Liga e desliga **Abrir ao ligar** (a ⭐ daquele jogo)
- **L** — Abre o manual, quando há
- **R** — Verifica a integridade do disco (checagem de CRC/hash), só aparece quando aplicável

---

## 4. Favoritos (Autoload ⭐) e Pasta de Inicialização

Existem **dois mecanismos independentes** que decidem o que o Swiss abre ao ligar o console, com prioridades diferentes:

### Favorito / Autoload (a estrelinha ⭐)

- Pode marcar **uma pasta inteira** ou **um jogo específico**.
- **Para favoritar uma pasta**: entre nela, selecione a entrada **".." (voltar)** no topo da lista, e pressione **Z** (precisa de "Gerenciamento de Arquivos" ligado).
- **Para favoritar um jogo específico**: na tela de confirmação do jogo (depois de selecioná-lo), pressione **Z**. O texto na tela mostra "(Z) Carregar na inicialização [Atual: Sim/Não]".
- Caso especial: se o jogo favoritado estiver vindo de um **DVD físico**, o Swiss salva o padrão `dvd:/*.gcm` em vez do nome do arquivo — assim, qualquer disco que você colocar no drive já inicia sozinho.
- A estrelinha aparece ao lado do caminho da pasta atual (se a pasta é a favorita) e ao lado da capa/banner de um jogo (se aquele jogo específico é o favorito).
- **No boot, o Favorito sempre tem prioridade** sobre a Pasta de Inicialização — se estiver marcado, o Swiss carrega/inicia direto nele.

### Pasta de Inicialização (Boot Directory)

- Só define **em qual pasta** o Swiss abre — não inicia nada automaticamente.
- Duas formas de configurar:
  - No navegador: **Z** sobre uma pasta (não a ".." — a pasta em si) → menu Gerenciar → **START** → "Pasta Inicial".
  - Em Configurações → Início e Cartão → **Pasta de Inicialização**: aperte **A** (ou Direita), escolha o dispositivo, entre na pasta com **A** e selecione com **X** (**B** cancela). **Esquerda** volta para "Padrão" (a raiz do dispositivo).
- Só é usada se **nenhum** Favorito estiver configurado.

### Lista de Recentes (terceira opção, menor prioridade)

Se nem Favorito nem Pasta de Inicialização estiverem configurados, e a **Lista de Recentes** estiver no modo "Ativado" (não "Econômica"), o Swiss abre automaticamente o último jogo/arquivo carregado.

---

## 5. Ordenação, arquivos ocultos e filtros

| Recurso | Como usar | Onde configurar |
|---|---|---|
| **Ordenar por Nome/Tamanho** | Botão **Y** no navegador (não tem opção fixa no menu de Configurações) | — |
| **Mostrar Arquivos Ocultos** | — | Configurações → Navegação |
| **Ocultar Arquivos Desconhecidos** | Some da lista qualquer arquivo que o Swiss não sabe abrir (mantém `.bin/.dol/.elf/.dol+cli`, `.gcm/.iso/.nkit.iso/.tgc`, `.mp3`, `.fzn`, `.gci/.gcs/.sav`) | Configurações → Navegação |
| **Juntar Subpastas** (Flatten) | Aceita um padrão glob; mescla um nível de subpastas direto na listagem da pasta pai — útil para pastas tipo `games/` cheias de uma subpasta por jogo | Configurações → Navegação |

---

## 6. Lista de Recentes

| ![Recentes](imagens/pt/recentes.png) | ![Favoritos](imagens/pt/favoritos.png) |
|---|---|
| Recentes | Favoritos |

- Configuração de 3 níveis (Configurações → Navegação → **Lista de Recentes**): **Desativado**, **Econômica** (só adiciona itens novos, não reordena os que já estão na lista — economiza gravações no SD) e **Ativado** (sempre joga o último jogo carregado para o topo, e vira o alvo de abertura automática no boot).
- Guarda até **8 entradas**.
- Acesso: pressione **START** no navegador (ou na barra de opções inferior) → um painel lateral com a capa, a última vez e o tempo jogado de cada um. **Cima/Baixo** escolhe, **L/R** alterna com os **Favoritos**, **A** abre e **B** fecha.
- Também aparece dentro do Gerenciador de Cartão de Memória, como atalho.

---

## 7. Gerenciar Arquivo (Z) — copiar, mover, excluir, renomear

![gerenciar](imagens/pt/gerenciar.png)

Ativado em Configurações → Navegação → **Gerenciamento de Arquivos**. Com ele ligado, **Z** sobre um arquivo/pasta abre um menu cujas opções variam de acordo com o que o dispositivo atual permite:

| Botão | Opção | Condição para aparecer |
|---|---|---|
| **X** | Copiar | Sempre, para arquivos (mesmo de dispositivos somente-leitura, como DVD) |
| **Y** | Mover | Dispositivo com suporte a escrita, e é um arquivo (não pasta) |
| **Z** | Excluir | Dispositivo com suporte a escrita e função de excluir |
| **R** | Renomear | Dispositivo com suporte a escrita e função de renomear |
| **L** | Ocultar / Reexibir | Mesma condição de Renomear (peculiaridade do Swiss: a checagem usa a mesma flag de "pode renomear", não uma flag própria de "ocultar") |
| **START** | Pasta Inicial (só em pastas) | Sempre, se o item selecionado for uma pasta |
| **B** | Cancelar | Sempre |

Detalhes de cada ação:

- **Excluir**: pede confirmação com **L + A** juntos (não é só apertar Z de novo) — texto na tela: "Confirmação de exclusão necessária. Pressione L + A para continuar, ou B para cancelar."
- **Ocultar/Reexibir**: aplica na hora, sem confirmação.
- **Pasta Inicial**: grava o caminho da pasta selecionada como Pasta de Inicialização (ver [seção 4](#4-favoritos-autoload--e-pasta-de-inicialização)) e salva a configuração imediatamente.
- **Renomear**: abre o teclado na tela, pré-preenchido com o nome atual.
- **Copiar/Mover**: abre o seletor de dispositivo de destino, depois um mini-navegador só de pastas (Cima/Baixo move, **A** entra na pasta, **X** confirma "copiar/mover aqui", **B** cancela). Se já existir um arquivo com o mesmo nome no destino, o Swiss oferece **(A) Renomear** (gera automaticamente um sufixo `_NN`, até 99 cópias) ou **(Z) Substituir**. Durante a cópia, uma barra de progresso mostra velocidade e tempo estimado; **B** cancela a transferência a qualquer momento. Copiar de/para um Cartão de Memória físico já trata automaticamente a extensão `.gci` e o cabeçalho do save.

**Não existe seleção múltipla** — todas as operações acima afetam um arquivo ou uma pasta por vez.

---

## 8. Seleção de Dispositivo

![dispositivo](imagens/pt/dispositivo.png)

Acesso: barra de opções inferior → **Dispositivo** (ou automaticamente ao escolher "Copiar/Mover" para outro dispositivo).

- **Esquerda/Direita ou L/R** — percorre os dispositivos disponíveis (só mostra os detectados, a não ser que "Mostrar todos" esteja ativo)
- **Z** — "Mostrar todos os dispositivos", inclusive os que não estão conectados no momento
- **X** — "Opções EXI" (só aparece em adaptores de SD que suportam a troca de velocidade): alterna entre 27 MHz e 13,5 MHz
- **Y** — "Mostrar detalhes do dispositivo" (se o dispositivo tiver essa informação disponível)
- **A** — Confirma a escolha
- **B** — Cancela

---

## 9. Barra de opções inferior (B)

Pressionando **B** no navegador, o foco vai para 6 ícones:

| Ícone | Ação |
|---|---|
| **Dispositivo** | Abre o seletor de dispositivo ([seção 8](#8-seleção-de-dispositivo)) |
| **Configurações** | Abre o menu de Configurações completo |
| **Informação** | Abre a tela de Informações do Sistema ([seção 21](#21-tela-de-informações-do-sistema)) |
| **Recarregar** | Relê a pasta raiz do dispositivo atual (em cartuchos flash tipo WKF, também reinicializa o dispositivo) |
| **Cartão de Memória** | Abre o [Gerenciador de Cartão de Memória](#24-gerenciador-de-cartão-de-memória) |
| **Sair** | Reinicia o console de verdade (`SYS_ResetSystem`), voltando ao menu/IPL original do GameCube — não é só "fechar o Swiss" |

---

## 10. Combos escondidos e curiosidades

- **Easter egg do Donkey Konga**: usando um controle de Bongos (DK Bongos), bater palma/gritar no microfone dele pula a seleção para o próximo jogo da série Donkey Konga / Donkey Kong Jungle Beat na pasta atual. Não tem indicação nenhuma na tela — é puro fan service dos desenvolvedores originais.
- **L + A na tela de confirmação do jogo** = força Inicialização Limpa (só aparece em dispositivos ligados na porta de DVD).
- **L + A no menu Gerenciar** = confirma exclusão (Z sozinho não basta).
- **Sair** na barra de opções faz um **reset físico de verdade** (`SYS_HOTRESET`), não um simples "fechar aplicativo".

---

## 11. Menu de Configurações — visão geral

| ![Categorias e opções](imagens/pt/cfg-1.png) | ![A ajuda, com Y](imagens/pt/cfg-ajuda.png) |
|---|---|
| Categorias e opções | A ajuda, com Y |

- As categorias ficam à esquerda e as opções da escolhida à direita: Aparência, Navegação, Console, Vídeo e TV, Início e Cartão, Todos os Jogos, Padrão: Vídeo, Padrão: Controle, Rede, Servidores e Desenvolvedor.
- L/R troca de categoria, cima/baixo escolhe a opção e esquerda/direita muda o valor. A abre as opções que são digitadas ou escolhidas em outra tela, como a data e a pasta de inicialização.
- Y explica a opção selecionada.
- B sai. Se algo mudou, o Swiss pergunta: A salva, X descarta e B continua editando.
- Opções que este console ou dispositivo não pode usar não aparecem. As que dependem de outra opção ficam apagadas.
- Com X na tela de um jogo, abrem só as categorias daquele jogo, mais Todos os Jogos.

---

## 12. Configurações: Aparência e Navegação

### Aparência

| ![Aparência](imagens/pt/cfg-1.png) | ![Tamanho da Interface, com as marcas dos cantos](imagens/pt/tamanho-interface.png) |
|---|---|
| Aparência | Tamanho da Interface, com as marcas dos cantos |

| Opção | O que faz |
|---|---|
| **Idioma do Swiss** | Idioma dos menus e mensagens do próprio Swiss.<br>O idioma dos jogos é o “Idioma dos Jogos”, em Console. |
| **Tema** | Automático - O tema embutido neste Swiss (padrão).<br>Qualquer outro valor - Muda as cores e, se o tema tiver, o título, o fundo, a música e os desenhos. Depois, troque o fundo ou a música à parte, se quiser. Os seus ficam em swiss/themes/ e continuam ao atualizar o Swiss.<br>O gerenciador de SD para PC cria temas. |
| **Fundo de Tela** | Do tema - O que vem com o tema escolhido.<br>Automático - Usa swiss/backdrop.tpl, com troca por data se o arquivo tiver várias imagens (padrão).<br>Qualquer outro valor - Usa o arquivo .tpl escolhido em swiss/wallpaper/, sempre o mesmo.<br>O gerenciador de SD para PC transforma imagens em fundos. |
| **Tamanho da Interface** | 100% - Usa a tela inteira (padrão)<br>Valores menores encolhem os menus para o centro, para TVs que escondem as bordas da imagem (overscan), como a maioria das TVs de tubo. Com esta opção selecionada, diminua até aparecerem as quatro marcas nos cantos. O fundo de tela continua preenchendo a tela e os jogos não mudam. |
| **Música de Fundo** | Desativado - Sem música (padrão)<br>Do tema - A que vem com o tema escolhido.<br>Qualquer outro valor - Toca em loop o arquivo .mp3 escolhido em swiss/music/ enquanto você navega. A música para quando um jogo ou app inicia e volta quando você retorna ao menu.<br>Coloque arquivos .mp3 de até 4 MB em swiss/music/ para que apareçam aqui. Recomenda-se 128 kbps ou menos. |
| **Volume da Música** | De 10% a 100%, aplicado na hora para você poder ajustar enquanto ouve. Vale também para os vídeos dos jogos e os sons do menu. |
| **Sons do Menu** | Sim - Os botões fazem os sons do tema (padrão).<br>Não - Botões sem som.<br>Só vale para temas que trazem sons, como os inspirados em jogos do gerenciador de SD para PC. O volume é o do “Volume da Música”. |

### Navegação

![cfg-2](imagens/pt/cfg-2.png)

| Opção | O que faz |
|---|---|
| **Lista de Arquivos** | Lista - Lista com os detalhes ao lado (padrão).<br>Lista larga - Lista na tela inteira, sem os painéis laterais.<br>Carrossel - Capas, ideal para um cartão só com jogos. Experimente desligar o “Gerenciamento de Arquivos” e ligar o “Ocultar Arquivos Desconhecidos”. |
| **Lista na Pasta de Jogos** | Como a pasta /games aparece. As outras pastas usam a “Lista de Arquivos”. |
| **Lista na Pasta de Apps** | Como a pasta /apps aparece. As outras pastas usam a “Lista de Arquivos”. |
| **Visual do Carrossel** | Vitrine - Tudo sobre o jogo, sobre uma fila de capas (padrão).<br>Leque - Uma capa grande e as outras inclinadas dos lados.<br>Estante - Doze capas de uma vez; cima e baixo trocam a linha.<br>Clássico - Um jogo, com os nomes dos outros em pé.<br>Na lista, mova o direcional C para a esquerda ou para a direita para trocar. |
| **Capa do Carrossel** | Frente, Caixa 3D ou Disco - A imagem mostrada em cada jogo. Um jogo sem a escolhida mostra a frente.<br>Na lista, mova o direcional C para cima ou para baixo para trocar. |
| **Vídeos dos Jogos** | Sim - Pare um instante em um jogo e o vídeo dele toca, na Lista e no Carrossel (padrão).<br>Os vídeos ficam em swiss/clips/, com o ID do jogo no nome. |
| **Som dos Vídeos** | Sim - Os vídeos tocam com o som do jogo, e a música de fundo espera (padrão).<br>Não - Os vídeos ficam mudos e a música continua.<br>O volume é o do “Volume da Música”. Um vídeo sem o .mp3 de mesmo nome ao lado fica sempre mudo. |
| **Lista de Recentes** | Ativado - Pressione Start enquanto navega para mostrar os recentes.<br>Econômica - Igual, mas a lista só é gravada com itens novos.<br>Desativado - Sem lista de recentes.<br>Econômica e Desativado existem para gravar menos no cartão SD. |
| **Gerenciamento de Arquivos** | Quando ativado, pressionar Z em um item da lista permite copiar, mover, renomear ou apagar. |
| **Mostrar Arquivos Ocultos** | Mostra arquivos e pastas marcados como ocultos. |
| **Ocultar Arquivos Desconhecidos** | Sim - Só mostra as pastas e os arquivos que o Swiss abre:  Executáveis de GameCube (.bin/.dol/.elf)  Imagens de disco (.gcm/.iso/.nkit.iso/.tgc)  Música MP3 (.mp3)  Arquivos de Flash WASP/WKF (.fzn)  Arquivos de Cartão de Memória de GameCube (.gci/.gcs/.sav)  Executáveis de GameCube com parâmetros anexados (.dol+cli) |
| **Juntar Subpastas** | Mostra direto o conteúdo de cada subpasta, nas pastas que combinam com um padrão glob (o normal é \*/games). |

---

## 13. Configurações: Console, Vídeo e TV, Início e Cartão

### Console

| ![Console](imagens/pt/cfg-3.png) | ![Data e Hora](imagens/pt/data-hora.png) |
|---|---|
| Console | Data e Hora |

| Opção | O que faz |
|---|---|
| **Som do Sistema** | Tipo de saída de áudio padrão usado pela maioria dos jogos. |
| **Idioma dos Jogos** | O idioma do console, usado pelos jogos que têm mais de um, principalmente os PAL multi-5. |
| **Data e Hora** | Ajusta o relógio original do GameCube, o mesmo que o menu do console e os jogos usam. Aperte A para abrir.<br>O ajuste fica gravado no próprio console e continua valendo com ele desligado. |
| **Vibração do Controle** | Não - Os controles nunca vibram, no Swiss nem nos jogos. |
| **Recalibração do Controle** | Não - Evita problemas com controles de GameCube fora do padrão. |
| **Posição da Tela** | Move a imagem dos jogos para a esquerda ou para a direita. |
| **Vídeo do Sistema** | Destinado a selecionar entre NTSC e PAL-M no DOL-002(BRA). |
| **Modo de Inicialização** | Define o modo de desenvolvimento ou produção em hardware de desenvolvimento. Em consoles comuns com GC Loader ou PicoLoader, o padrão pula a tela do logo do GameCube. |
| **Calibração de Temperatura** | Com o console frio, ajuste este valor para que a temperatura da CPU em Informações > Console fique próxima à do ambiente.<br>Não há calibração de fábrica. |

### Vídeo e TV

![cfg-4](imagens/pt/cfg-4.png)

| Opção | O que faz |
|---|---|
| **Modo de Vídeo do Swiss** | O modo de vídeo destes menus. Os jogos têm o deles, nas configurações do jogo. Se a TV não mostrar nada, espere 10 segundos: volta sozinho ao modo de antes. |
| **Compatibilidade AVE** | Define o modo de compatibilidade para o codificador de áudio/ vídeo utilizado.<br>AVE N-DOL - Envia PAL como NTSC 50<br>AVE P-DOL - Desativa o modo progressivo<br>CMPV-DOL - Ativa 1080i e 540p<br>GCDigital - Aplica filtragem de entrada na OSD<br>GCVideo - Aplica soluções gerais para o GCVideo (padrão)<br>AVE-RVL - Suporta 960i e 1152i sem o WiiVideo |
| **Forçar Status DTV** | Não - Usa o sinal de detecção da Saída AV Digital (padrão)<br>Sim - Força a detecção em caso de falha de hardware<br>Por região - Facilita a transição entre configurações de TV SD/ED |
| **Entrada HDMI RetroTINK-4K** | Para o modo de compatibilidade GCDigital:  Requer firmware FX-Framework versão 3.9.46.178 ou posterior  e firmware RetroTINK-4K versão 1.9.4 ou posterior, usando  o modo DV1-Direct.<br>Para o modo de compatibilidade GCVideo:  Requer firmware GCVideo-DVI versão 3.0 ou posterior. |

### Início e Cartão

![cfg-5](imagens/pt/cfg-5.png)

| Opção | O que faz |
|---|---|
| **Gravar Configurações Em** | O dispositivo que o Swiss usa para carregar e gravar as configurações. Essa opção fica na SRAM do console e permanece após reiniciar. |
| **Pasta de Inicialização** | A pasta que o Swiss abre ao iniciar.<br>Aperte A ou Direita para escolher: selecione o dispositivo, entre na pasta com A e aperte X para selecioná-la (B cancela). Aperte Esquerda para voltar ao Padrão (a raiz do dispositivo). |
| **Iniciar Sem Confirmações** | Os jogos iniciam direto, sem a tela de informações. |
| **Velocidade SD/IDE-EXI** | A velocidade de clock a tentar usar no barramento EXI para cartões SD e dispositivos IDE-EXI. 27 MHz pode não funcionar com alguns cartões SD ou adaptadores; se o cartão falhar, cai sozinho para 13,5 MHz. Escolha 13,5 MHz se jogos travarem. |
| **Iniciar Leitor de DVD ao Ligar** | Não - Deixa como está (padrão)<br>Sim - Desativa o sinal de reset quando o Swiss inicia<br>Isso é necessário para o botão de ejetar funcionar no Panasonic Q quando o Swiss é usado como substituto da IPL. |
| **Parar Motor do Leitor de DVD** | Não - Deixa como está (padrão)<br>Sim - Para o disco de girar quando o Swiss inicia<br>Essa opção é principalmente para quem inicializa por exploits de save de jogo, onde o disco já estará girando. |
| **Buffer de Áudio do DVD** | Desativado - Sem transmissão de áudio<br>Auto - Ativa se o disco for conhecido por usá-la<br>Ativado - Ativa se o disco solicitar (padrão)<br>O buffer de áudio consome grande parte do cache de leitura antecipada da unidade de disco do GameCube, aumentando os tempos de carregamento. |

---

## 14. Configurações: Rede e Servidores

Estas duas categorias só aparecem quando uma placa de rede é detectada.

As senhas de FSP, FTP e SMB ficam mascaradas na tela, mas são salvas em texto puro no global.ini.

O FSP faz muito mais que FTP e SMB: inicia jogos pela rede, com reset dentro do jogo, patches e transmissão de áudio. FTP e SMB servem só para copiar e gerenciar arquivos.

### Rede

![cfg-rede](imagens/pt/cfg-rede.png)

| Opção | O que faz |
|---|---|
| **Iniciar Rede ao Ligar** | Não - Não inicializa o BBA mesmo se presente (padrão)<br>Sim - Se um BBA estiver presente, ele será inicializado ao ligar<br>Se inicializado, acesse o IP em um navegador web para fazer backup de vários dados. O wiiload fica disponível para desenvolvimento iterativo. |
| **Endereço Automático (DHCP)** | Sim - O roteador dá o endereço ao console (padrão).<br>Não - Usa o endereço, a máscara e o gateway abaixo. |
| **Endereço IPv4** | O endereço do console na rede, sem DHCP. |
| **Máscara de Rede IPv4** | Tamanho do prefixo da rede. Redes domésticas usam 24, o mesmo que 255.255.255.0. |
| **Gateway IPv4** | O endereço do roteador, sem DHCP. |
| **IP do RetroTINK-4K** | Endereço do ser2net ligado à porta serial do RetroTINK-4K. |
| **Porta do RetroTINK-4K** | Porta do ser2net ligado ao RetroTINK-4K. |

### Servidores

![cfg-servidores](imagens/pt/cfg-servidores.png)

| Opção | O que faz |
|---|---|
| **FSP: IP do Servidor** | File Service Protocol: joga a partir de um computador da rede. |
| **FSP: Porta** | File Service Protocol: joga a partir de um computador da rede. |
| **FSP: Senha** | File Service Protocol: joga a partir de um computador da rede. |
| **FSP: MTU do Caminho** | O intervalo válido é entre 576 e 2030 bytes (padrão: 1500). Aumentar esse valor pode melhorar o desempenho.<br>O tamanho máximo de pacote no servidor deve ser configurado para pelo menos esse valor, menos 40 bytes. A MTU de Camada 2 em todas as interfaces de rede envolvidas deve ser configurada para pelo menos esse valor.<br>Uma configuração incorreta resultará em erros de leitura. Usuários do USB Dolphin precisam observar as limitações específicas do seu adaptador Ethernet USB. |
| **FTP: IP do Servidor** | Navega nos arquivos de um servidor FTP da rede. |
| **FTP: Porta** | Navega nos arquivos de um servidor FTP da rede. |
| **FTP: Usuário** | Navega nos arquivos de um servidor FTP da rede. |
| **FTP: Senha** | Navega nos arquivos de um servidor FTP da rede. |
| **FTP: Modo PASV** | Navega nos arquivos de um servidor FTP da rede. |
| **SMB: IP do Servidor** | Navega em uma pasta compartilhada pelo Windows ou por um NAS. |
| **SMB: Compartilhamento** | Navega em uma pasta compartilhada pelo Windows ou por um NAS. |
| **SMB: Usuário** | Navega em uma pasta compartilhada pelo Windows ou por um NAS. |
| **SMB: Senha** | Navega em uma pasta compartilhada pelo Windows ou por um NAS. |

---

## 15. Configurações: Todos os Jogos e Desenvolvedor

### Todos os Jogos

![cfg-6](imagens/pt/cfg-6.png)

| Opção | O que faz |
|---|---|
| **Reset Dentro do Jogo** | Segure A + Z + Start durante o jogo para sair dele.<br>Reiniciar - Reset a quente com um dispositivo compatível<br>Apploader - Requer /swiss/patches/apploader.img |
| **Menu Principal do GameCube** | Quando ativado, os jogos iniciam com a tela do logo do GameCube e o Menu Principal acessível, com os patches aplicados.<br>Requer /swiss/patches/ipl.bin no Wii. |
| **Emular Cartão de Memória** | Os jogos salvam em arquivos no cartão SD em vez de um cartão de memória de verdade. O cartão de cada jogo é escolhido nas configurações dele. |
| **Cheats Automáticos** | Se o jogo tiver um arquivo de cheats, ex.: /swiss/cheats/GPOP8D.txt (em um dispositivo compatível), os cheats ativados antes são ativados de novo. |
| **Pausar ao Mudar Resolução** | Quando ativado, uma mudança na resolução de vídeo pausa o jogo por 2 segundos. |
| **Desativar Patches de Vídeo** | Nenhum - O Swiss corrige o vídeo dos jogos (padrão)<br>Do jogo - Sem as correções feitas para jogos específicos<br>Todos - Nenhuma correção: as opções de vídeo dos jogos deixam de funcionar. |
| **Desativar GameID do MemCard PRO** | Deixa de avisar o MemCard PRO do slot qual jogo está iniciando, e ele não troca de cartão sozinho. |
| **Restaurar Esta Página** | Volta todas as opções desta página ao padrão. |

### Desenvolvedor

![cfg-9](imagens/pt/cfg-9.png)

| Opção | O que faz |
|---|---|
| **Ativar USB Gecko** | Se um USB Gecko estiver presente, as mensagens enviadas à UART de depuração serão redirecionadas. Quando o host USB não estiver lendo ativamente o USB Gecko, isso pode travar o sistema.<br>O wiiload também fica disponível para desenvolvimento iterativo. |
| **Aguardar USB Gecko** | Aguarda o buffer de transmissão ser lido pelo host USB quando cheio. |
| **Depuração WiiRD** | Não - Inicia normalmente (padrão)<br>Sim - Inicia os jogos com o depurador WiiRD ativado e pausado<br>O depurador WiiRD ocupa mais memória e pode causar problemas. |
| **Tamanho de MRAM Simulado** | Limita a quantidade de memória disponível em hardware de desenvolvimento. |

---

## 16. Configurações: vídeo e controle dos jogos

![As configurações de um jogo só](imagens/pt/jogo-config.png)

Padrão: Vídeo e Padrão: Controle guardam os valores de todo jogo sem configuração própria. Com X na tela de um jogo, as mesmas opções abrem como Vídeo e Controle e Save, e mudam só aquele jogo.

Algumas opções só existem para um jogo, como o idioma e o Cartão Virtual de cada slot.

Em dispositivos SD/FAT, a Transmissão de Áudio funciona junto com o Cartão Virtual. As emulações de Velocidade de Leitura e de Adaptador de Rede não: com uma delas ligada, e sem Transmissão de Áudio no jogo, o Cartão Virtual fica desativado naquele jogo.

### Padrão: Vídeo

![cfg-7](imagens/pt/cfg-7.png)

| Opção | O que faz |
|---|---|
| **Idioma do Jogo** | Padrão - O que está em Console (padrão).<br>Só para jogos que seguem o idioma do console. |
| **Forçar Modo de Vídeo** | Auto - O modo que o jogo pede (padrão).<br>480p precisa de um cabo ou adaptador na Saída AV Digital. |
| **Forçar Modo de Vídeo NTSC** | Para jogos americanos e japoneses.<br>Auto - O modo que o jogo pede (padrão). |
| **Forçar Modo de Vídeo PAL** | Para jogos europeus.<br>Auto - O modo que o jogo pede (padrão). |
| **Forçar Tela Panorâmica** | Para uma TV 16:9.<br>3D - Só alarga as cenas 3D<br>2D+3D - Corrige também os menus e textos<br>Alguns jogos mostram falhas nas bordas da imagem. |
| **Forçar Escala Horizontal** | Largura da imagem do jogo na tela.<br>Auto - A que o jogo pede (padrão). |
| **Forçar Deslocamento Vertical** | Move a imagem do jogo para cima ou para baixo, em linhas. |
| **Forçar Filtro Vertical** | Para 480i e 576i:  Auto - Não faz nada (padrão)<br>Para 240p e 288p:  Auto - Equivalente a 0 (padrão)  0 - Mescla 50%/50% com as linhas inferiores  1 - Mescla 50%/50% com as linhas superiores  2 - Descarta linhas pares<br>Para outros modos de vídeo:  Auto - Equivalente a 0 (padrão)  0 - Apenas resolução 3×MSAA  1 - Mescla 18.75%/62.5%/18.75%  2 - Mescla 25%/50%/25% (deflicker) |
| **Forçar Renderização de Campo** | Para os modos entrelaçados: desenha só as linhas do campo atual, com imagem mais nítida.<br>Auto - O que o jogo pede (padrão). |
| **Corrigir Centro do Pixel** | Não confundir com o “480p Pixel Fix” do Wii. |
| **Desativar Dithering Alpha** | Remove o pontilhado que alguns jogos desenham sobre as áreas transparentes. |
| **Forçar Filtro Anisotrópico** | O hardware de amostragem de texturas do GameCube é otimizado para a filtragem trilinear de texturas de 16 bpp e a filtragem bilinear de texturas de 32 bpp.<br>Não é incomum o desempenho cair repentinamente quando o filtro anisotrópico é ativado, então use com moderação. |
| **Perfil RetroTINK-4K** | Pressiona um botão de perfil através de uma conexão TCP ser2net configurada para a porta serial do RetroTINK-4K. |

### Padrão: Controle

![cfg-8](imagens/pt/cfg-8.png)

| Opção | O que faz |
|---|---|
| **Inverter Stick da Câmera** | Não - Deixa o Stick C como está (padrão)<br>X - Inverte o eixo X do Stick C<br>Y - Inverte o eixo Y do Stick C<br>X&Y - Inverte ambos os eixos do Stick C |
| **Trocar Stick da Câmera** | Não - Deixa o Stick C como está (padrão)<br>X - Troca o eixo X do Stick C com o Stick de Controle<br>Y - Troca o eixo Y do Stick C com o Stick de Controle<br>X&Y - Troca ambos os eixos do Stick C com o Stick de Controle |
| **Nível do Gatilho Digital** | Define o ponto em que o Botão L/R é considerado totalmente pressionado. |
| **Forçar Taxa de Polling** | Quantas vezes o jogo lê os controles.<br>VSync - Maior compatibilidade<br>1000Hz - Menor latência de entrada |
| **Cartão de Memória A** | O arquivo de cartão de memória virtual usado como Slot A neste jogo. Requer “Emular Cartão de Memória”, em Todos os Jogos.<br>Automático - Usa o cartão padrão da região do jogo. |
| **Cartão de Memória B** | O arquivo de cartão de memória virtual usado como Slot B neste jogo. Requer “Emular Cartão de Memória”, em Todos os Jogos.<br>Automático - Usa o cartão padrão da região do jogo. |
| **Desativar Cartão de Memória** | Alguns jogos se comportam mal quando há dispositivos inesperados nos slots de cartão de memória. Quando selecionado, o dispositivo ficará oculto do jogo se estiver presente na inicialização. |
| **Emular Transmissão de Áudio** | A transmissão de áudio é um recurso de hardware que permite que uma faixa de áudio comprimida seja reproduzida em segundo plano pela unidade de disco.<br>A emulação é necessária para dispositivos não conectados à Interface de DVD, ou para os que não a implementam mesmo assim. |
| **Emular Velocidade de Leitura** | Não - Inicia a transferência imediatamente (padrão)<br>Sim - Atrasa a transferência para simular a unidade de disco do GameCube<br>Wii - Atrasa a transferência para simular a unidade de disco do Wii<br>Isso é necessário para evitar erros de programação mascarados pela mídia original, ou para speedrunning. |
| **Emular Adaptador de Rede** | Disponível apenas com o File Service Protocol ou um módulo ETH2GC/GCNET inicializado, quando as limitações de memória permitirem.<br>Pacotes não destinados ao hypervisor são encaminhados para o MAC virtual. O endereço MAC virtual é o mesmo do MAC físico. O MAC/PHY físico mantém sua configuração feita pelo Swiss, incluindo a velocidade do link. |
| **Desativar Hypervisor** | Desativa todos os recursos e correções que dependem do hypervisor, junto com a pré-aplicação e persistência de patches.<br>Disponível apenas para dispositivos conectados à Interface de DVD. |
| **Preferir Inicialização Limpa** | Quando ativado, o GameCube será reiniciado e o jogo carregado pelos processos normais, sem alterações aplicadas. Restrições de região podem se aplicar.<br>Disponível apenas para dispositivos conectados à Interface de DVD. |
| **Restaurar Vídeo e Controle** | Volta todas as opções das páginas de Vídeo e de Controle ao padrão. |

---

## 17. Dispositivos e conectividade suportados

### Resumo do que cada "recurso de dispositivo" significa

| Recurso | Significado |
|---|---|
| Ler / Escrever | Consegue navegar / criar-apagar arquivos |
| Iniciar imagem de disco | Consegue rodar `.gcm/.iso/.tgc` diretamente |
| Ser o dispositivo de boot / configuração | Pode ser escolhido como origem inicial / onde salvar configurações |
| Autoload de DOL | Suporta iniciar um homebrew automaticamente |
| Hypervisor | Suporta IGR (reset dentro do jogo) e emulação de Cartão Virtual |
| Patches | Pode guardar a pasta `swiss/patches` (apploader, patches de IGR) e os arquivos de Cartão Virtual |
| Transmissão de áudio | Suporta streaming de áudio comprimido (necessário pra FMVs/música de CD em mídias que não são o drive original) |
| Velocidade EXI | Permite alternar 16/32 MHz na porta serial |

### Armazenamento físico

| Dispositivo | Onde conecta | Recursos |
|---|---|---|
| **Drive de DVD** | Interface de DVD original | Ler, iniciar disco, hypervisor, transmissão de áudio (somente leitura) |
| **Cartão de Memória (Slot A/B)** | Slots de controle | Escolher um deles abre o [Gerenciador de Cartão de Memória](guias/cartao-de-memoria.md) naquele slot; **B** volta para o dispositivo anterior. Pode ser dispositivo de boot (não inicia jogos, é só armazenamento de save) |
| **SD (SD Gecko / SD2SP1 / SD2SP2)** | Slot A, Slot B ou Porta Serial 2 | Conjunto completo: ler, escrever, iniciar disco, boot, config, autoload, hypervisor, patches, áudio, velocidade EXI |
| **IDE-EXI (HD via adaptador)** | Slot A ou Slot B | Igual ao SD acima |
| **M.2 Loader (SSD SATA)** | Porta Serial 1 | Igual ao SD acima |
| **MMCE / MemCard PRO** | Slot A, Slot B ou Porta Serial 2 | Ler, escrever, boot, config, autoload — **sem** iniciar disco/hypervisor/patches/áudio (funciona só como armazenamento tipo cartão de memória) |
| **GC Loader** (cartucho flash) | Conector de DVD | Quase o conjunto completo (sem velocidade EXI); recursos de escrita/patches dependem da versão do firmware |
| **WODE Jukebox** | Conector de DVD | Ler, iniciar disco, hypervisor (somente leitura) |
| **WiiKey Fusion / WASP** | Conector de DVD | Ler, iniciar disco, autoload, hypervisor, áudio (somente leitura) |
| **FlippyDrive** | Conector de DVD | Conjunto quase completo, incluindo escrita e patches; tem também uma partição interna separada ("FlippyDrive Flash") |
| **Qoob Pro** (flash do modchip) | Interno | Só ler/escrever arquivos (sem iniciar disco) |
| **KunaiGC** (flash interno) | Interno | Ler, escrever, boot, config, autoload |
| **Memory Expansion Pak (ARAM)** | Porta de Alta Velocidade | Disco RAM temporário — perde tudo ao desligar |
| **USB Gecko** | Slot B apenas | Acesso a arquivos do PC via cabo, precisa de um programa rodando no PC |

### Rede

Requer uma placa de rede compatível (BBA original, ENC28J60, WIZnet W5500/W6100/W6300), detectada automaticamente em qualquer slot/porta.

| Protocolo | Recursos | Observação |
|---|---|---|
| **FSP** | Ler, escrever, iniciar disco, hypervisor, patches, áudio | O mais completo — dá pra jogar direto pela rede |
| **FTP** | Ler, escrever | Só gerenciamento de arquivos |
| **SMB** | Ler, escrever | Só gerenciamento de arquivos, protocolo SMB1 (pode precisar reativar no servidor) |

---

## 18. Reset dentro do Jogo (IGR)

O IGR deixa o jogador segurar uma combinação de botões **durante o jogo** para voltar direto ao menu do Swiss, sem precisar do botão físico de reset. Só funciona em dispositivos com suporte a Hypervisor (ver tabela de dispositivos acima).

- **Configuração**: Configurações → Todos os Jogos → **Reset Dentro do Jogo** (Desativado / Reboot / Apploader).
  - **Reboot**: faz um reset "a quente" via um dispositivo compatível.
  - **Apploader**: exige o arquivo `swiss/patches/apploader.img`. Ele abre o `boot.dol` da raiz do cartão. O gerenciador do SD grava esse arquivo e escolhe este modo junto com o Swiss. Com modchips que ligam pelo `ipl.dol`, use este: em **Reboot**, o console volta para a tela original.
- O combo que aciona o IGR é **fixo: A+Z+Start**, não configurável (uma versão anterior deste fork tinha um seletor de combo, mas foi removida por causar uma regressão que quebrava o IGR por completo — ver [Apêndice C](#apêndice-c--observações-técnicas-e-pontos-de-atenção)).
- Existe também um combo separado e sempre ativo: **R+Z+Start** força um reinício completo, independente do tipo de IGR configurado.

---

## 19. Cheats (motor WiiRD)

![A tela de cheats](imagens/pt/jogo-cheats.png)

- Arquivos de cheat ficam em `swiss/cheats/<ID-de-6-caracteres-do-jogo>.txt` (ex: `swiss/cheats/GPOP8D.txt`), no formato clássico WiiRD/GeckoOS: um nome de cheat seguido de pares de endereço/valor em hexadecimal.
- **Cheats de uma revisão só**: se existir `swiss/cheats/<ID>_v<100 + revisão>.txt` (ex: `GALE01_v102.txt` para a revisão 2), ele vale no lugar do arquivo comum. A revisão aparece na tela do jogo.
- **Acesso**: na tela do jogo, pressione **Y** para abrir a tela de cheats.
  - **A** — liga ou desliga o cheat selecionado
  - **X** — mostra só os ligados, ou todos
  - **L / R** — sobe ou desce uma página
  - **Z** — avançado: a memória usada e o depurador WiiRD
  - **B** — volta
  - Os cheats ligados cabem em 5.448 bytes. Quando um não cabe, a tela avisa e ele fica desligado.
- As escolhas de quais cheats estão ligados ficam salvas por jogo (arquivo `.chtsel`), e são reaplicadas automaticamente no próximo boot se **Cheats Automáticos** estiver ligado (Configurações → Todos os Jogos).
- **Depuração WiiRD** (Configurações → Desenvolvedor): inicia o jogo com o depurador de cheats pausado — usa mais memória, só recomendado para quem está desenvolvendo cheats.

---

## 20. Múltiplos discos e imagens TGC

- **Jogos de dois discos**: se os dois arquivos (Disco 1 e Disco 2) estiverem na mesma pasta com nomes compatíveis, o Swiss detecta e associa os dois automaticamente. A tela de confirmação mostra "Disco X/Y [Encontrado: Sim/Não]".
- **Troca de disco sem trocar de mídia**: quando o próprio jogo pede o disco seguinte, o Swiss intercepta esse pedido e já responde com os dados do outro arquivo — não precisa fazer nada manualmente, nem existe uma tela de "ejetar/inserir".
- **TGC** (imagem de GameCube "aparada"/reduzida): suportado como qualquer outra imagem de disco; o Swiss lê o cabeçalho especial do TGC para saber onde está o disco de verdade dentro do arquivo.

---

## 21. Tela de Informações do Sistema

![gif-info](imagens/pt/gif-info.gif)

| ![Console](imagens/pt/info-console.png) | ![Dispositivos](imagens/pt/info-dispositivos.png) |
|---|---|
| Console | Dispositivos |
| ![Conectados](imagens/pt/info-conectados.png) | ![Sobre](imagens/pt/info-sobre.png) |
| Conectados | Sobre |

Acesso: barra de opções inferior → **Informação**. Tem 5 abas no alto, trocadas com **L/R** ou **Esquerda/Direita**; **X** abre o Teste de Controle e **B** fecha.

1. **Sistema** — resumo do MGR Cube OS: versão, a versão do Swiss em que ele se baseia, dispositivo em uso, espaço e memória livres, quantos jogos você já jogou, o tempo total e um gráfico dos mais jogados.
2. **Console** — modelo do console, versão da IPL, modo de vídeo, áudio (mono/estéreo), idioma, processador, chip do sistema e ECID.
3. **Dispositivos** — o que está conectado em cada slot/porta (Slot A/B, Portas Seriais 1/2, Leitor de disco, Porta de Alta Velocidade), o dispositivo em uso e onde as configurações são salvas.
4. **Conectados** — atualizado em tempo real: o controle em cada entrada de 1 a 4 (incluindo o Tarukonga), o que está nos Slots A e B e o status do vídeo progressivo.
5. **Sobre** — créditos do projeto e do Swiss, o autor do Gerenciador de Cartão de Memória (CodeFly), licença, hash/revisão do git da build, string do compilador e links úteis.

---

## 22. Capas de jogo (covers) e wallpapers

Recurso próprio deste fork PT-BR: capas de jogos aparecem tanto na visão Padrão quanto na Carrossel, tanto para jogos de disco quanto para homebrew/apps.

- **Visão Padrão**: a coluna da esquerda mostra a capa, a ficha do jogo e, embaixo, o dispositivo. A capa é a mesma do Carrossel; sem ela, vale `swiss/covers/<chave>.tpl` (96×128 px).
- **Visão Carrossel**: procura `swiss/carousel/<chave>.tpl` (140×196 px — proporção diferente, pasta separada), aparece no lugar do banner/descrição do item central.
- **A "chave"**: para jogos de disco, é o ID de 6 caracteres do jogo (ex: `GLEP08`); para homebrew sem ID de disco, é o próprio nome do arquivo sem a extensão (ex: `MeuApp.dol` → `MeuApp.tpl`), ou o nome da pasta quando o arquivo se chama `default.dol` ou `boot.dol` (ex: `apps/fceugx/default.dol` → `fceugx.tpl`). A ficha em `swiss/info/` segue a mesma chave.
- **Como criar as capas**: o [Gerenciador do SD](#28-gerenciador-do-sd-para-windows) põe as três capas de cada jogo e converte imagens suas.
- **Wallpaper**: além do fundo padrão rotativo (`swiss/backdrop.tpl`), qualquer arquivo `.tpl` de 320×240 colocado em `swiss/wallpaper/` aparece como opção em Configurações → Aparência → Fundo de Tela, e muda na hora, sem precisar reiniciar.
- **De onde vem o título mostrado**: normalmente do banner do próprio disco (`opening.bnr`); se a imagem for uma versão "aparada" (NKit) e o banner estiver incompleto, o Swiss usa um banco de dados interno (compilado dentro do próprio Swiss) para recuperar o título certo — esse mesmo banco também é usado para avisar quando um arquivo é uma cópia malfeita ("bad dump").

---

## 23. Teclado virtual e caixas de mensagem

| ![Endereços e números](imagens/pt/editor-ip.png) | ![Textos](imagens/pt/teclado.png) |
|---|---|
| Endereços e números | Textos |

- **Endereços e números** (IP, máscara, gateway, portas e MTU) mudam como a Data e Hora, com uma caixa por dígito: **esquerda/direita** escolhe, **cima/baixo** muda (segure para acelerar), **A** grava, **B** cancela. No IP, **X** limpa o campo. Um IP ainda vazio já começa com a rede do console, e nenhum número passa do limite permitido.
- **Textos** (usuário, senha, compartilhamento, nome de arquivo) usam um teclado na tela: **direcional/analógico** escolhe a tecla, **A** digita, **Y** apaga, **X** alterna minúsculas/MAIÚSCULAS, **L/R** andam no texto, **START** grava, **B** cancela. A última linha do teclado faz o mesmo com o A. Ao renomear, as teclas que o cartão não aceita em nomes ficam apagadas.
- Não existe campo de **DNS**: o Swiss encontra os servidores só pelo número do IP.
- Campos de senha usam um modo mascarado (mostra `*` em vez do texto digitado).
- Caixas de mensagem/erro são todas visualmente iguais (uma caixa preta translúcida com borda prateada) — não mudam de cor por tipo de aviso.

---

## 24. Gerenciador de Cartão de Memória

| ![Os saves de um cartão](imagens/pt/cartao-saves.png) | ![Ações](imagens/pt/cartao-acoes.png) | ![Biblioteca](imagens/pt/cartao-biblioteca.png) |
|---|---|---|
| Os saves de um cartão | Ações | Biblioteca |

Documentado em detalhe, com todas as telas, ações e atalhos, no manual dedicado:

➡️ **[Gerenciador de Cartão de Memória — manual completo](guias/cartao-de-memoria.md)**

Resumo rápido: gerencia tanto Cartões de Memória físicos (Slot A/B) quanto **Cartões Virtuais (VMC)** — cartões inteiros emulados como um único arquivo no SD. Suporta copiar, exportar, importar, excluir e organizar saves, além de criar/associar VMCs a jogos específicos (inclusive escolhendo Slot A ou B na hora de associar). Depende da **Emulação de Cartão de Memória** estar ligada (Configurações → Todos os Jogos das Configurações) e do dispositivo atual suportar Hypervisor.

---

## 25. Música de Fundo

Recurso próprio deste fork PT-BR: uma música em MP3 tocando em loop enquanto você navega pelos menus do Swiss.

- **Como usar**: coloque arquivos `.mp3` em `swiss/music/` no dispositivo em que você navega (como os wallpapers) e escolha um em Configurações → Aparência → **Música de Fundo**. Esquerda/direita percorre as músicas em ordem alfabética, "Do tema" toca a que vem com o tema e "Desativado" desliga. A escolha fica salva no `global.ini` (`BackgroundMusic=` e `BackgroundMusicVolume=`), então a música volta sozinha na próxima vez que o Swiss abrir.
- **Volume**: de 10% a 100%, de 10 em 10 (padrão 60%), aplicado na hora para você ajustar ouvindo.
- **Limites**: até 4 MB por arquivo, porque ele fica inteiro na memória enquanto toca — recomenda-se 128 kbps ou menos. Aparecem até 64 músicas, com nomes de até 63 caracteres.
- **Quando ela para**: ao iniciar um jogo ou um app/DOL, a música para e libera a memória antes de qualquer coisa ser carregada, então o áudio do jogo não é afetado. Se você voltar da tela de informações do jogo sem iniciar, ela continua tocando. Ao abrir um `.mp3` pelo navegador de arquivos, a música de fundo pausa e volta quando o player fecha, e "Descartar e Sair" nas configurações volta para a música que estava antes.
- **Arquivos com problema**: se a música não existir, passar de 4 MB ou não for um MP3 de verdade (ex: um `.wav` renomeado), o Swiss mostra um aviso e não toca nada. Tags ID3/APE (capa, letra etc.) são ignoradas, então o loop emenda direto do fim da música para o começo.
- **Desligada por padrão**: com a opção em "Desativado", o sistema de áudio nem é inicializado — nada muda para quem não usa.

---

## 26. Temas, tipos de capa, vídeos, favoritos e teste de controles

| ![Vitrine](imagens/pt/vitrine.png) | ![Leque](imagens/pt/leque.png) |
|---|---|
| Vitrine | Leque |
| ![Estante](imagens/pt/estante.png) | ![Clássico](imagens/pt/classico.png) |
| Estante | Clássico |

| ![Frente, caixa 3D e disco](imagens/pt/gif-capas.gif) | ![O vídeo na Lista](imagens/pt/gif-lista.gif) |
|---|---|
| Frente, caixa 3D e disco | O vídeo na Lista |
| ![O manual do jogo](imagens/pt/gif-manual.gif) | ![Teste de Controle](imagens/pt/gif-controles.gif) |
| O manual do jogo | Teste de Controle |
| ![Carregando um jogo](imagens/pt/gif-carregando.gif) | ![Os temas](imagens/pt/gif-temas.gif) |
| Carregando um jogo | Os temas |

| ![Indigo](imagens/pt/tema-indigo.png) | ![Black](imagens/pt/tema-black.png) | ![Orange](imagens/pt/tema-orange.png) |
|---|---|---|
| Indigo | Black | Orange |
| ![Emerald](imagens/pt/tema-emerald.png) | ![Platinum](imagens/pt/tema-platinum.png) | ![Mar de Vento](imagens/pt/tema-mar-de-vento.png) |
| Emerald | Platinum | Mar de Vento |
| ![Ilha do Sol](imagens/pt/tema-ilha-do-sol.png) | ![Casa Assombrada](imagens/pt/tema-casa-assombrada.png) | ![Visor](imagens/pt/tema-visor.png) |
| Ilha do Sol | Casa Assombrada | Visor |
| ![Jardim Secreto](imagens/pt/tema-jardim-secreto.png) | ![Corrida Zero](imagens/pt/tema-corrida-zero.png) | ![Vila Feliz](imagens/pt/tema-vila-feliz.png) |
| Jardim Secreto | Corrida Zero | Vila Feliz |
| ![Vila Sombria](imagens/pt/tema-vila-sombria.png) |   |   |
| Vila Sombria |   |   |

Recursos próprios deste fork PT-BR. O jeito mais fácil de preparar os arquivos é o [Gerenciador do SD para Windows](#28-gerenciador-do-sd-para-windows), que grava tudo isto no lugar certo.

- **Visual do carrossel**: mova o **direcional C** para a esquerda ou para a direita para alternar entre **Vitrine**, **Leque**, **Estante** e **Clássico**. A escolha fica salva e também está em Configurações → Navegação → **Visual do Carrossel**. Os quatro tocam o vídeo do jogo. As capas vizinhas são lidas uma a uma enquanto nada é apertado; até lá, o jogo aparece com o banner dele.
- **Tipo de capa**: no Carrossel, mova o **direcional C** para cima ou para baixo para alternar entre **Frente**, **Caixa 3D** e **Disco**. A escolha fica salva e também está em Configurações → Navegação → **Capa do Carrossel**. As imagens ficam em `swiss/carousel/`, `swiss/carousel-3d/` e `swiss/carousel-disc/`, com o mesmo nome; um jogo sem o tipo escolhido mostra a frente.
- **Vídeos dos jogos**: pare cerca de 3 segundos em um jogo no Carrossel ou na visão Padrão e a capa dá lugar ao vídeo dele (na Vitrine, ele toca ao lado), com o som do jogo e em repetição. A música de fundo espera e continua de onde parou. Qualquer movimento traz a capa de volta. Os arquivos são `swiss/clips/<ID-6-letras>.cmv` e `swiss/clips/<ID-6-letras>.mp3`, o som. As opções **Vídeos dos Jogos** e **Som dos Vídeos** desligam o vídeo ou só o som.
- **Ficha do jogo**: gênero, ano, jogadores e produtora aparecem no Carrossel, na visão Padrão e na tela do jogo quando existe `swiss/info/<ID-6-letras>.txt`.
- **Manual do jogo**: quando o jogo tem manual, aparece a tecla **L** com a palavra Manual na lista, no Carrossel e na tela do jogo. **L** abre já na largura da tela, para ler sem ampliar. **Cima/Baixo** ou o analógico rolam a página, e no fim dela **Baixo** passa para a próxima; **L/R** vira, **A** mostra a página inteira e **B** fecha. O arquivo é `swiss/manuals/<ID-6-letras>.gxm`. O gerenciador baixa o manual do banco, procura no archive.org ou converte um PDF seu (aba **Manual** da prévia, na página Jogos), sempre com uma página por imagem.
- **Tempo de jogo**: aparece na ficha, na tela do jogo, nos Recentes e em **Informação**, e fica em `swiss/settings/playtime.ini`. A conta é exata quando você volta ao Swiss pelo reset dentro do jogo. Se desligar o console direto, vale a hora do último save no cartão virtual; sem save, só a partida é contada.
- **Favoritos**: **START** na tela do jogo, ou no menu Gerenciar (Z), marca e desmarca com uma estrela vermelha. **START** no navegador abre a lista, e **L/R** alterna entre Recentes e Favoritos; **Y** tira o item da lista. Cabem 64, guardados em `swiss/settings/favorites.ini`. Não confunda com a estrela do Autoload ([seção 4](#4-favoritos-autoload--e-pasta-de-inicialização)), que escolhe o que abre sozinho ao ligar.
- **Temas**: Configurações → Aparência → **Tema** troca as cores na hora. **Automático** usa o tema embutido no próprio `.dol`. Já vêm Swiss, Indigo, Black, Orange, Emerald e Platinum; os seus ficam em `swiss/themes/<nome>.ini`. O console lista até 48 temas seus e só carrega o que estiver em uso. O gerenciador também monta o `.dol` com cores, logo e texto do alto, fundo e desenhos seus ao gravar o cartão. O tema inteiro, com os desenhos, também fica no cartão: ao trocar o `.dol` por um novo, ele continua. Um **Fundo de Tela** ou uma música escolhidos à parte valem mais que os do tema, até a próxima troca de tema. Com um fundo diferente do padrão, a lista ganha uma película na cor das caixas do tema, para o texto não sumir na imagem. Prefira texto claro.
- **Temas inspirados em jogos**: o gerenciador traz oito, com ícones, fundo, cores, música e sons de botão próprios: Mar de Vento (*The Wind Waker*), Ilha do Sol (*Super Mario Sunshine*), Casa Assombrada (*Luigi's Mansion*), Visor (*Metroid Prime*), Jardim Secreto (*Pikmin*), Corrida Zero (*F-Zero GX*), Vila Feliz (*Animal Crossing*) e Vila Sombria (*Resident Evil 4*). Os desenhos e as músicas que vêm no programa foram feitos para este projeto. O gerenciador também busca o material original sozinho: a música é tirada do seu próprio disco, no seu PC, e a imagem oficial é baixada do LaunchBox na hora. A música de *Animal Crossing* vem do vídeo do jogo, porque não existe gravada no disco. Qualquer tema pode ter música sua (`Music=`, um arquivo de `swiss/music/`) e sons (`Sounds=`, um arquivo `.snd` de `swiss/themes/`). A música escolhida em **Música de Fundo** vale mais que a do tema.
- **Teste de Controle**: em **Informação**, aperte **X**. A tela desenha o que está em cada porta (com fio, WaveBird, bongôs, volante, teclado, Nintendo 64 e Game Boy Advance) com as peças se mexendo: os botões acendem e afundam, os analógicos se movem e os gatilhos descem conforme a força. Ao lado ficam a posição e os valores dos analógicos e a barra de cada gatilho, que fica laranja no clique do fim do curso. Um WaveBird desligado aparece apagado, com o aviso para ligar. Com um controle, o desenho ocupa a tela; com vários, são quatro quadros. Segurar **Z** faz vibrar, e segurar **B** por 2 segundos sai. Um número apagado é a folga normal da alavanca ou do gatilho, que a maioria dos jogos ignora: ela muda um pouco quando se aperta um botão, e o desenho só se mexe acima dela (15 nas alavancas, 30 nos gatilhos). Teclado e Game Boy Advance são só identificados.

---

## 27. Instalar e atualizar

Você precisa de um GameCube que já abra o Swiss e de um cartão em **FAT32** ou **exFAT**.

### Em quais aparelhos funciona

O nosso objetivo é atender **todos os aparelhos que usam o Swiss**. O MGR Cube OS mantém o suporte do Swiss oficial a cada um deles, mas até agora só testamos em dois consoles: um com PicoBoot e SD2SP2, outro com CUBE ODE.

| Como o console liga | Situação | O que usar |
|---|---|---|
| PicoBoot no Pico (RP2040) | ✅ Testado | `ipl.dol` na raiz do cartão |
| CUBE ODE | ✅ Testado | `boot.iso` na raiz do cartão |
| GC Loader e outros aparelhos que ligam pelo `boot.iso` | 🟡 Deve funcionar | `boot.iso` na raiz |
| PicoBoot no Pico W, Pico 2, Pico 2 W e RP2040-Zero | 🟡 Deve funcionar | `ipl.dol` na raiz, com o firmware que você já usa |
| PicoLoader, Qoob Pro, Qoob SX e ViperGC, com o [gekkoboot](https://github.com/redolution/gekkoboot) gravado | 🟡 Deve funcionar | `ipl.dol` na raiz |
| Exploit de save, com o gekkoboot no cartão de memória | 🟡 Deve funcionar | `ipl.dol` na raiz |
| KunaiGC | 🟡 Deve funcionar | `ipl.dol` dentro da pasta `KUNAIGC` |
| FlippyDrive | 🟡 Deve funcionar | `boot.dol` na raiz |
| Action Replay com SDLoad | 🟡 Deve funcionar | `AUTOEXEC.DOL` na raiz |
| Wiikey Fusion e WASP | 🚧 Em desenvolvimento | Falta o nosso `.fzn` |
| WODE e disco gravado (DVD) | 🚧 Em desenvolvimento | Faltam as nossas imagens `.iso` |
| PicoLoader, Qoob Pro e ViperGC, direto na memória do chip | 🚧 Em desenvolvimento | Faltam os nossos arquivos de gravação |
| Exploit de save, direto do cartão de memória | 🚧 Em desenvolvimento | Falta o nosso `boot.gci` |
| Wii, no modo GameCube | 🚧 Em desenvolvimento | Falta o nosso aplicativo para o Homebrew Channel |

- **✅ Testado:** ligou e rodou em um console de verdade.
- **🟡 Deve funcionar:** o aparelho abre um programa do cartão, e o nosso é do mesmo tipo que o do Swiss oficial. Na teoria serve, mas ainda não testamos.
- **🚧 Em desenvolvimento:** o aparelho pede um arquivo próprio, que ainda não publicamos.

**O seu está em desenvolvimento?** Na teoria dá para usar já: ligue com o Swiss oficial, vá até o `boot.dol` do MGR Cube OS no cartão SD e abra com **A**. Também não testamos esse caminho nesses aparelhos.

**Onde ficam os jogos:** o suporte é o do Swiss oficial, na lista do [capítulo 17](#17-dispositivos-e-conectividade-suportados). Testamos com SD2SP2 e CUBE ODE. SD Gecko, SD2SP1, IDE-EXI, M.2 Loader, GC Loader, FlippyDrive, Wiikey Fusion, WASP e WODE devem funcionar, sem teste nosso.

Testou em algum destes? Conte para nós, funcionando ou não.

### Com o Gerenciador (recomendado)

1. Baixe o `MGR-Cube-OS-Gerenciador-0.3.35.exe` na [página de releases](https://github.com/maniaco007/MGR-Cube-OS/releases/latest) e abra. Não precisa instalar. O programa não tem assinatura digital, então o Windows pode avisar que não conhece o autor: confira antes o SHA-256 com o do `SHA256.txt` da release.
2. Ponha o cartão no PC e escolha-o no alto da janela.
3. Em **Jogos**, clique em **Adicionar pasta…** e escolha onde estão os seus jogos.
4. Em **Sistema**, escolha como o seu console liga e marque **Gravar o MGR Cube OS no cartão**.
5. Se quiser, escolha um tema, um fundo e uma música.
6. Em **Gravar no cartão**, confira o plano e clique em **Gravar**. O que for trocado vai antes para um backup no PC.
7. Ponha o cartão no console e ligue.

### À mão

Baixe o `MGR-Cube-OS-0.3.35-cartao.zip` da release e copie o conteúdo para a raiz do cartão. O `boot.dol` precisa ter o nome que o seu console procura:

| Como o console liga | Nome no cartão |
|---|---|
| PicoBoot, ou outro chip com o gekkoboot | `ipl.dol` |
| KunaiGC | `KUNAIGC/ipl.dol` |
| FlippyDrive | `boot.dol` |
| Action Replay com SDLoad | `AUTOEXEC.DOL` |

**CUBE ODE e GC Loader** usam outro pacote, o `MGR-Cube-OS-0.3.35-cartao-ode.zip`: copie o conteúdo para a raiz do cartão do aparelho, com o `boot.iso` no lugar do que estava lá. Guarde antes uma cópia do seu `boot.iso`. Nesses aparelhos, deixe **Reset Dentro do Jogo** em **Reboot**: o console reinicia pelo próprio `boot.iso`.

Nos outros aparelhos, deixe também uma cópia como `boot.dol` na raiz: é ela que o reset dentro do jogo abre, junto com o `swiss/patches/apploader.img` do pacote. Depois, em Configurações → Todos os Jogos, ponha **Reset Dentro do Jogo** em **Apploader**. Os jogos vão em `games/` e os aplicativos em `apps/`.

### Atualizar

Faça o mesmo por cima. Jogos, saves, configurações, favoritos e temas gravados pelo Gerenciador ficam. O próprio Gerenciador avisa quando sai versão nova.

### Se o console não ligar pelo cartão

- **Cai na tela original:** veja se o arquivo da raiz tem o nome da tabela acima. A página **Sistema** do Gerenciador avisa quando falta.
- **Um cartão liga e outro não, com PicoBoot:** é o caso do [capítulo 29](#29-picoboot-cartões-que-não-ligavam).
- **Desligue e ligue** em vez de usar o Reset: depois da primeira partida, o PicoBoot só age de novo quando o console é religado.

---

## 28. Gerenciador do SD para Windows

Um programa só, sem instalar, que prepara o cartão inteiro. Nada vai para o cartão sem passar pela página **Gravar no cartão**, menos renomear o que já está nele, que age depois de você confirmar.

### Jogos

![Página Jogos](imagens/pt/gerenciador-jogos.png)

- **Adicionar pasta…** e **Arquivos…** aceitam `.iso`, `.gcm`, `.tgc` e `.fdi`. Também entram `.7z`, `.zip`, `.rar`, `.rvz`, `.wia`, `.gcz` e `.ciso`, que viram `.iso` direto no cartão.
- Cada jogo é reconhecido pelo ID do disco, e a capa, a caixa 3D, o disco, a ficha e os cheats vão junto.
- **Buscar vídeos** e **Buscar manuais** baixam o que falta. Também dá para usar um vídeo, uma imagem ou um PDF seu.
- O alto da janela mostra quanto cabe, e avisa na hora em que os jogos deixam de caber.
- Clique no alto de uma coluna para ordenar e no ▾ para filtrar.

| ![Caixa 3D](imagens/pt/gerenciador-jogos-caixa3d.png) | ![Disco](imagens/pt/gerenciador-jogos-disco.png) |
|---|---|
| Caixa 3D | Disco |
| ![Vídeo](imagens/pt/gerenciador-jogos-video.png) | ![Manual](imagens/pt/gerenciador-jogos-manual.png) |
| Vídeo | Manual |

**Um jogo novo do PC** aparece em verde, e a barra do alto soma o tamanho dele:

![Jogo do PC na lista](imagens/pt/gerenciador-copiar.png)

**Editar cheats…** liga, desliga, cria e importa códigos, e mostra quanto espaço resta:

![Editor de cheats](imagens/pt/gerenciador-cheats.png)

**Renomear…** dá a cada jogo o título do banco e mostra o antes e o depois. Dá para desfazer:

![Renomear](imagens/pt/gerenciador-renomear.png)

### Aplicativos

Emuladores e ferramentas, baixados da página de cada autor na versão mais nova e conferidos pelo SHA-256. **Adicionar ROMs…** copia os seus jogos para a pasta que o emulador lê.

![Aplicativos](imagens/pt/gerenciador-aplicativos.png)

No console eles aparecem com capa, na pasta `apps`:

![A pasta de aplicativos no Swiss](imagens/pt/apps.png)

### Sistema

Instala ou atualiza o MGR Cube OS com o nome que o seu console procura. Para CUBE ODE e GC Loader, escolha **GC Loader, CUBE ODE e compatíveis (boot.iso)**: o programa monta o `boot.iso` na hora, já com o seu tema.

| ![PicoBoot](imagens/pt/gerenciador-sistema.png) | ![CUBE ODE e GC Loader](imagens/pt/gerenciador-sistema-ode.png) |
|---|---|
| PicoBoot e outros modchips | CUBE ODE e GC Loader |

### Tema do Swiss

Seis temas prontos, oito inspirados em jogos e até 48 seus. Clique numa parte da tela para mudar a cor dela.

| ![Mar de Vento](imagens/pt/gerenciador-tema-mar-de-vento.png) | ![Visor](imagens/pt/gerenciador-tema-visor.png) |
|---|---|
| Mar de Vento | Visor |
| ![Cores](imagens/pt/gerenciador-tema-cores.png) | ![Ícones](imagens/pt/gerenciador-tema-imagens.png) |
| Cores | Ícones: 16 estilos |
| ![Som: a música e os sons dos botões](imagens/pt/gerenciador-tema-som.png) | ![Vila Sombria](imagens/pt/gerenciador-tema-vila-sombria.png) |
| Som: a música e os sons dos botões | Vila Sombria |

Nos temas de jogos, o programa pode usar a imagem e a música originais: a música sai do seu próprio disco e a imagem é baixada na hora, só para o seu PC e o seu cartão. Elas não vêm no programa. Sem elas, o tema usa a arte e a música feitas para este projeto, que são as das fotos.

### Fundos e músicas

O que você escolhe aparece e toca na hora, e vai para o cartão já ligado. Imagens e músicas suas são convertidas sozinhas.

![Fundos e músicas](imagens/pt/gerenciador-fundos.png)

### Abertura do console

Muda a cor do cubo e o nome embaixo dele quando o GameCube liga, com o [cubeboot](https://github.com/OffBroadway/cubeboot). O nome pode ser um texto ou uma imagem sua.

![Abertura do console](imagens/pt/gerenciador-abertura.png)

### Gravar no cartão

Mostra tudo que vai entrar ou ser trocado, antes de gravar. Cada arquivo é lido de volta do cartão e conferido. O rodapé mostra a porcentagem, a velocidade e o tempo que falta.

![Gravar no cartão](imagens/pt/gerenciador-gravar.png)

- O que for trocado fica em `%LOCALAPPDATA%\Swiss PT-BR\backups`. O programa não apaga jogos do cartão.
- Se a gravação parar no meio, leia o cartão de novo: ele oferece limpar os arquivos incompletos.

A lista completa de recursos está no [guia do Gerenciador](guias/gerenciador.md).

---

## 29. PicoBoot: cartões que não ligavam

**O problema:** com o PicoBoot, alguns cartões SD caem na tela original do GameCube, mas os mesmos cartões funcionam bem depois que o Swiss abre.

**A causa que achamos:** o carregador gravado no Pico, o que procura o `ipl.dol`, desiste na primeira tentativa quando o cartão demora a responder. O Swiss insiste, e por isso lê o mesmo cartão. O cubeboot tinha o mesmo defeito.

**O que fizemos:** um carregador que lê o cartão do jeito que o Swiss lê e continua tentando, com um aviso na tela. Ele vai em dois lugares:

| Onde | O que resolve | Como pôr |
|---|---|---|
| No cubeboot do Gerenciador | O Pico lê o cartão, mas a abertura para | Página **Abertura do console** → **Instalar** |
| No próprio Pico, com o `MGR-Cube-OS-PicoBoot-1.1.uf2` | O Pico nem chega a ler o cartão | Passos abaixo |

> **Leia antes.** A versão 1.1 foi testada **em um console só** (24/12/2026), onde ligou com um cartão que antes caía na tela original. Serve apenas para o **Raspberry Pi Pico (RP2040)** com a ligação antiga, a dos firmwares anteriores ao v0.4, com os pinos **GP6 e GP7 unidos**. **Não serve para o Pico 2.**
>
> Instalou o PicoBoot **sem** a ponte entre GP6 e GP7, como no [nosso tutorial do RP2040-Zero](https://www.maniacogameroom.com.br/2026/10/picoboot-rp2040-zero-gamecube) e em toda instalação do v0.4 para cima? Então **não grave este arquivo**: ele é do tempo da ligação antiga. O conserto do cubeboot, na primeira linha da tabela, serve para você também.

### Placas e ligações

| Placa | Ligação antiga (GP6 e GP7 unidos) | Ligação nova (sem a ponte, v0.4 em diante) |
|---|---|---|
| Raspberry Pi Pico (RP2040) | Pronto: versão 1.1 | Em desenvolvimento |
| RP2040-Zero | Em desenvolvimento | Em desenvolvimento |

Onde está "Em desenvolvimento", ainda não há arquivo nosso: fique com o firmware oficial do PicoBoot.

### Primeiro, sem mexer no Pico

1. Grave o cartão que não liga com o Gerenciador, com a abertura (cubeboot) instalada.
2. **Desligue e ligue o console.** Não use o Reset.
3. Se ligar, ou se aparecer um aviso do MGR Cube OS, o Pico está lendo o cartão e não precisa de troca. Se cair na tela original sem aviso nenhum, siga abaixo.

### Gravar no Pico

1. Baixe o `MGR-Cube-OS-PicoBoot-1.1.uf2` na [página de releases](https://github.com/maniaco007/MGR-Cube-OS/releases/latest). O SHA-256 dele é
   `7c6372c50204017ca5b3f572a3e44d3262d6f4719adf4909359f928393075af5`.
2. Tire o console da tomada. Se a sua instalação não tem um diodo no fio de 3,3 V, solte esse fio antes de ligar o USB.
3. Segure o botão **BOOTSEL** do Pico e ligue o cabo USB no PC. Aparece uma unidade chamada `RPI-RP2`.
4. Copie o `.uf2` para ela. A unidade some sozinha quando termina.
5. Tire o USB, refaça a ligação e ligue o console.

**Para voltar atrás**, faça o mesmo com o `picoboot.uf2` do [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/releases/tag/v0.3.1). Uma gravação que falhou não estraga o Pico: o modo BOOTSEL sempre volta.

O arquivo é o [PicoBoot v0.3.1](https://github.com/webhdx/PicoBoot/tree/v0.3.1) oficial, de webhdx, só com o carregador trocado. O carregador é o [gekkoboot](https://github.com/redolution/gekkoboot), de redolution, alterado por nós. Os dois projetos usam a licença GPL-2.0. Veja também o [guia do firmware](guias/picoboot.md). Testou em outro console ou outro cartão? Conte para nós, funcionando ou não.

---

## 30. MGR Online, em desenvolvimento

O próximo passo do projeto: o GameCube baixando sozinho capas, fichas, cheats, vídeos e a atualização do sistema pelo cabo de rede, sem PC no meio.

> **Ainda não faz parte desta versão e não há nada para baixar.** Funciona no PC e no emulador, mas nunca rodou em um console. Só entra no MGR Cube OS depois desse teste.

| Parte | Situação |
|---|---|
| Baixar pela rede, com várias conexões | Pronta; testada no PC e no emulador |
| Conferir a assinatura e cada arquivo antes de usar | Pronta; testada |
| Atualizar o sistema pelo próprio console, guardando o anterior | Pronta; testada no emulador |
| Teste com o adaptador de rede no console (SP1ETH, com ENC28J60) | Esperando o adaptador |
| Tela dentro do MGR Cube OS e site | Depois do teste no console |

Como foi pensado: um arquivo que mudou no caminho é recusado, nada fica pela metade no cartão, e a capa ou o cheat que você já tem não é trocado.

---

## Apêndice A — Estrutura de pastas no SD

```
swiss/
├── settings/
│   ├── global.ini            # configurações globais
│   ├── recent.ini            # lista de recentes
│   ├── favorites.ini         # favoritos
│   ├── playtime.ini          # tempo de jogo
│   └── game/
│       └── <ID-4-letras>.ini # configuração específica de um jogo
├── cheats/
│   ├── <ID-6-letras>.txt     # códigos de cheat
│   └── <ID-6-letras>.chtsel  # quais cheats estão ativos
├── covers/                   # capas, visão Padrão (96×128)
├── carousel/                 # capas, visão Carrossel (140×196)
├── carousel-3d/              # caixas 3D do Carrossel (140×196)
├── carousel-disc/            # discos do Carrossel (196×196)
├── info/                     # ficha de cada jogo (<ID-6-letras>.txt)
├── clips/                    # vídeos dos jogos (.cmv) e o som deles (.mp3)
├── manuals/                  # manuais dos jogos (.gxm)
├── themes/                   # temas (.ini), com os desenhos (.tpl) e os sons (.snd) deles
├── wallpaper/                # fundos de tela extras (320×240)
├── music/                    # músicas de fundo (.mp3, até 4 MB cada)
├── backdrop.tpl              # fundo padrão (rotativo)
├── saves/                    # arquivos de Cartão Virtual (VMC)
└── patches/
    ├── apploader.img         # necessário para IGR em modo "Apploader"
    └── ipl.bin                # necessário para "Carregar Menu Principal do GameCube" no Wii
```

---

## Apêndice B — Tabela mestra de todos os botões

### No navegador de arquivos
| Botão | Ação |
|---|---|
| A | Entrar / subir / abrir / iniciar |
| B | Focar barra de opções inferior |
| X | Subir para a pasta pai |
| Y | Alternar ordenação Nome/Tamanho |
| Z | Gerenciar arquivo, ou favoritar pasta (sobre "..") |
| L / R | Paginar (ou mover seleção, no Carrossel); **L** abre o manual quando o jogo tem um |
| START | Recentes e Favoritos (L/R alterna) |
| Direcional C ←/→ | Trocar o visual do carrossel |
| Direcional C ↑/↓ | Trocar o tipo de capa (só no Carrossel) |
| L+A (no menu Gerenciar) | Confirmar exclusão |

### Na tela de confirmação do jogo
| Botão | Ação |
|---|---|
| A | Iniciar |
| L+A | Forçar Inicialização Limpa |
| B | Cancelar |
| X | Configurações do jogo |
| Y | Cheats |
| START | Pôr ou tirar dos favoritos |
| Z | Abrir este jogo ao ligar |
| R | Verificar integridade do disco |
| L | Abrir o manual (quando há) |

### No menu de Configurações
| Botão | Ação |
|---|---|
| Esquerda/Direita | Mudar valor |
| L/R | Trocar de categoria |
| Y | Ver dica de ajuda |
| A | Confirmar / editar (texto, data, etc.) |
| B | Sair (se algo mudou, pergunta se salva) |

### Nos endereços e números
| Botão | Ação |
|---|---|
| D-pad/analógico | Esquerda/direita: escolher o dígito. Cima/baixo: mudar (segure para acelerar) |
| A | Gravar |
| X | Limpar (só no IP) |
| B | Cancelar |

### No teclado virtual
| Botão | Ação |
|---|---|
| D-pad/analógico | Navegar entre as teclas |
| A | Digitar a tecla |
| Y | Apagar |
| X | Minúsculas ↔ MAIÚSCULAS |
| L/R | Mover cursor no texto |
| START | Gravar |
| B | Cancelar |

---

## Apêndice C — Observações técnicas e pontos de atenção

Coisas encontradas durante a leitura do código que valem nota para quem for mexer no projeto:

- **Senhas de rede (FSP/FTP/SMB) são salvas em texto puro** no `global.ini` — só são mascaradas na tela.
- No menu **Gerenciar Arquivo**, a opção "Ocultar/Reexibir" (botão L) na verdade usa a mesma verificação de permissão de "Renomear" no código, não uma checagem própria — funciona na prática, mas é uma inconsistência que pode causar bugs sutis em dispositivos que só suportam uma das duas coisas.
- No seletor de dispositivo, ao usar "Copiar/Mover" e escolher um dispositivo de destino que não suporta escrita, o botão A não faz nada visível (não dá feedback de erro) — um `TODO` no código confirma que esse caso não está tratado.
- **Histórico**: este fork teve, por um tempo, um seletor de combinação de botões para o IGR (opção "Combinação do Reset", 6 combos à escolha). Testes em hardware real isolaram essa mudança como a causa de uma regressão que quebrava o IGR por completo, mesmo com a análise estática do código não encontrando nenhum bug concreto. A funcionalidade foi removida e o IGR voltou a usar o combo fixo original (A+Z+Start) a partir do commit que remove esse recurso.
- **Corrigido**: os *valores* de várias opções de configuração (não os rótulos, que já eram traduzidos) vinham de listas fixas em inglês e nunca eram traduzidos. Hoje todos são traduzidos na hora de desenhar; as listas continuam em inglês porque também servem para salvar e ler o `.ini`.
- **Cartão Virtual e Transmissão de Áudio ao mesmo tempo (ex: Crazy Taxi) — resolvido neste fork.** No Swiss original, em dispositivos SD/FAT o hypervisor só roda **um** modo de emulação por vez, e a Transmissão de Áudio tem prioridade: todo jogo marcado no banco de dados interno como usuário de áudio pelo disco (cerca de 200 títulos, entre eles Crazy Taxi, Mario Kart: Double Dash!!, Pikmin e Star Fox Adventures) fica **sem Cartão Virtual** com "Emular Transmissão de Áudio" em "Auto" (padrão) ou "Ativado" — o jogo simplesmente não vê cartão nenhum ([emukidid/swiss-gc#493](https://github.com/emukidid/swiss-gc/issues/493)). A causa é espaço: o hypervisor inteiro precisa caber em 9216 bytes de memória baixa (`0x80000C00–0x80003000`), e a versão com os dois recursos passa disso por 670 a 960 bytes. Este fork gera essa versão em **duas partes**: a de sempre, na memória baixa, e um pedaço de ~1,5 KB (a decodificação do áudio e o protocolo do cartão) no topo da RAM, na área que o jogo já é instruído a não usar — o mesmo lugar onde o Swiss coloca os patches de cada jogo. Resultado: com "Emular Cartão de Memória" ligado, os jogos com áudio pelo disco ficam com a música **e** com o save. Custo: ~1,5 KB de RAM do jogo, além dos ~9 KB que a Transmissão de Áudio já usava. Ponto de atenção: salvar durante a música grava no mesmo cartão SD de onde o áudio é lido, o que pode causar um corte curto no som. (Antes disso, o Crazy Taxi vinha com a Transmissão de Áudio desligada por padrão como paliativo; isso foi removido e ele voltou a ter música.)
- **Continua valendo**: "Emular Velocidade de Leitura" e "Emular Adaptador de Rede" ainda não combinam com o Cartão Virtual — com qualquer uma delas ligada (e sem Transmissão de Áudio no jogo), o Cartão Virtual fica desativado. Exemplo: Tales of Symphonia vem com "Emular Velocidade de Leitura" ligada por padrão; para usar o Cartão Virtual nele, desligue essa opção só para esse jogo (X na tela do jogo).
- **Menus cortados em TV de tubo — resolvido neste fork.** O Swiss desenha os menus em 640×480 de ponta a ponta (a barra de título começa na linha 17, a barra de botões vai até a última linha e os nomes dos botões ficam a poucos pixels da borda de baixo) e ainda estica a imagem para 704 dos 720 pixels da linha. Como uma TV de tubo costuma esconder de 3% a 7% de cada borda (*overscan*), partes dos menus somem. A "Posição da Tela" não resolve: ela só move a imagem na horizontal, e com 704 de 720 pixels sobram uns 8 para cada lado. A opção **Tamanho da Interface** (Configurações → Aparência, de 80% a 100%) encolhe tudo por igual na projeção 2D usada por todo o desenho do Swiss e recorta o que ficaria fora da área encolhida — nenhuma tela precisou ser redesenhada. O fundo de tela é desenhado maior, então continua cobrindo a tela toda. Em 100% (o padrão) o desenho é idêntico ao original, e os jogos não são afetados (eles têm os próprios "Forçar Escala Horizontal" e "Forçar Deslocamento Vertical"). Abaixo de 100% o texto fica um pouco mais suave, o que não se nota numa TV de tubo. Fica salvo no `global.ini` como `InterfaceSize=`.
