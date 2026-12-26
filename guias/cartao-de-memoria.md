# Gerenciador de Cartão de Memória

🇧🇷 **Português** · 🇺🇸 [English](cartao-de-memoria.en.md)

O Gerenciador de Cartão de Memória é uma ferramenta dentro do Swiss para visualizar, copiar, exportar, importar e organizar seus saves (jogos salvos) do GameCube — tanto em Cartões de Memória físicos (Slot A e Slot B) quanto em **Cartões Virtuais** (VMC), que são cartões de memória inteiros emulados em um único arquivo no seu SD.

## Índice

- [Como acessar](#como-acessar)
- [Visão geral da tela](#visão-geral-da-tela)
- [Navegando pela prateleira de cartões](#navegando-pela-prateleira-de-cartões)
- [O painel de detalhes (saves de um cartão)](#o-painel-de-detalhes-saves-de-um-cartão)
- [Menu de ações (o que dá pra fazer com um save)](#menu-de-ações-o-que-dá-pra-fazer-com-um-save)
- [Criando um Cartão Virtual (VMC)](#criando-um-cartão-virtual-vmc)
- [Renomeando um Cartão Virtual](#renomeando-um-cartão-virtual)
- [Excluindo um Cartão Virtual](#excluindo-um-cartão-virtual)
- [Biblioteca: todos os seus saves, por jogo](#biblioteca-todos-os-seus-saves-por-jogo)
- [Backups no SD](#backups-no-sd)
- [Associar um Cartão Virtual a um jogo](#associar-um-cartão-virtual-a-um-jogo)
- [Avisos importantes](#avisos-importantes)
- [Referência rápida de controles](#referência-rápida-de-controles)

## Como acessar

Na tela principal do Swiss, abra o menu inferior e selecione o botão **Cartão de Memória** (ícone de cartão de memória, ao lado de Recarregar/Informação/Configurações).

## Visão geral da tela

![Os saves de um cartão](../imagens/pt/cartao-saves.png)

O Gerenciador tem duas visões, alternadas a qualquer momento com o botão **X**:

- **Cartões** (visão padrão): mostra uma prateleira de cartões à esquerda e o conteúdo do cartão selecionado à direita.
- **Biblioteca**: mostra todos os seus saves agrupados por jogo, não importa em qual cartão ou VMC eles estejam.

## Navegando pela prateleira de cartões

A prateleira (painel esquerdo, título "Cartões") lista, nesta ordem:

1. **Slot A** — o Cartão de Memória físico no Slot A do controle.
2. **Slot B** — o Cartão de Memória físico no Slot B.
3. Todos os seus **Cartões Virtuais** (arquivos `.raw`/`.gci` de cartão inteiro, salvos em `swiss/saves/` no seu SD).
4. **Criar Novo...** — cria um novo Cartão Virtual.

Um pontinho verde ao lado do nome indica que aquele cartão está presente/conectado; cinza indica ausente (só se aplica a Slot A/B — Cartões Virtuais aparecem sempre que o arquivo existir no SD).

Com o cursor na prateleira:

- **Cima/Baixo** — move entre os itens da prateleira.
- **A** ou **Direita (→)** — abre o cartão selecionado, carregando seus saves no painel de detalhes à direita.
- **Y** — abre as opções do Cartão Virtual selecionado: **Renomear...** ou **Excluir** (não funciona em Slot A/B — cartões físicos não são renomeados nem "excluídos" pelo Swiss).
- **X** — alterna para a visão Biblioteca.
- **B** — sai do Gerenciador de Cartão de Memória, voltando ao menu do Swiss.

## O painel de detalhes (saves de um cartão)

Ao abrir um cartão pela prateleira, o painel direito mostra uma grade com o ícone de cada save gravado ali, junto com um cabeçalho mostrando o nome do cartão e o espaço livre (ex: "42/64 livre").

Abaixo da grade, ao selecionar um save, aparece: nome do jogo, número de blocos ocupados e o nome interno do arquivo de save.

Com o cursor no painel de detalhes:

- **Setas / analógico** — move entre os saves na grade.
- **A** — abre o menu de ações para o save selecionado.
- **Seta Esquerda na primeira coluna, ou B** — volta o foco para a prateleira.
- **X** — alterna para a visão Biblioteca.

## Menu de ações (o que dá pra fazer com um save)

![O menu de ações](../imagens/pt/cartao-acoes.png)

Pressionando **A** sobre um save selecionado, abre-se um menu com até 5 opções (algumas ficam desabilitadas dependendo do contexto):

| Ação | O que faz |
|---|---|
| **Copiar...** | Copia o save selecionado para outro destino — outro Slot físico ou outro Cartão Virtual. Escolha o destino em seguida na lista que aparece. |
| **Exportar para SD (.gci)** | Salva uma cópia do save como um arquivo `.gci` avulso em `swiss/saves/` no seu SD — útil para guardar um backup individual fora de qualquer cartão. |
| **Importar do SD (.gci)** | Abre o navegador de **Backups** (arquivos `.gci` soltos no SD) para escolher um save para trazer de volta a este cartão. Só disponível se houver um cartão presente para receber o save. |
| **Excluir** | Apaga o save do cartão atual, depois de confirmar. |
| **Associar a um jogo...** | (Somente em Cartões Virtuais) Define este VMC como o cartão padrão para o jogo dono do save selecionado — veja [Associar um Cartão Virtual a um jogo](#associar-um-cartão-virtual-a-um-jogo). |

Use **Cima/Baixo** para navegar o menu, **A** para confirmar a opção e **B** para cancelar e fechar o menu.

### Substituir ou manter os dois, ao exportar

Se ao exportar já existir um arquivo `.gci` com aquele mesmo nome em `swiss/saves/`, o Swiss pergunta:

- **(A) Substituir** — sobrescreve o arquivo existente.
- **(X) Manter Ambos** — salva o novo com um número no nome (ex: `GALE01 (2).gci`).
- **(B) Cancelar** — cancela a exportação.

## Criando um Cartão Virtual (VMC)

Selecione **Criar Novo...** na prateleira e pressione **A**. Uma tela de criação aparece, permitindo escolher o tamanho do novo cartão:

| Tamanho | Blocos utilizáveis |
|---|---|
| 512KB | 59 blocos |
| 1MB | 123 blocos |
| 2MB | 251 blocos |
| 4MB | 507 blocos |
| 8MB | 1019 blocos |
| 16MB | 2043 blocos (padrão) |

- **L/R** ou **Esquerda/Direita** — muda o tamanho selecionado.
- **A** — cria o cartão com o tamanho escolhido.
- **B** — cancela.

O novo Cartão Virtual é salvo em `swiss/saves/Card_NNN.<região>.raw` e aparece automaticamente na prateleira, já selecionado.

## Se o cartão estiver danificado

Ao abrir um Cartão Virtual que não está formatado, o Swiss pergunta se você quer formatar. **A** formata e apaga tudo o que houver nele; **B** volta sem mudar nada.

Os cartões **automáticos** são criados já formatados na primeira vez que um jogo precisa deles. Antes de cada jogo, o Swiss também acerta a identificação do cartão no console, que os jogos conferem antes de aceitar o cartão. Se houver um cartão de memória de verdade no slot, essa identificação não é alterada.

## Renomeando um Cartão Virtual

Com o cursor na prateleira sobre um Cartão Virtual, pressione **Y** e escolha **Renomear...**. Abre um editor controlado pelo direcional, sem teclado na tela:

- **Cima/Baixo** — troca a letra destacada (A, B, C… depois números, `-`, `_` e espaço).
- **Esquerda/Direita** — vai para a letra anterior/próxima. Para escrever no fim do nome, vá até o espaço vazio depois da última letra e pressione Cima.
- **X** — alterna maiúscula/minúscula da letra destacada.
- **Y** — apaga a letra destacada.
- **L/R** — usa o nome de um jogo: dos jogos associados a esse cartão e dos jogos que têm save nele (acentos viram letra simples e símbolos viram espaço).
- **A** — salva. **B** — cancela.

Segurar o direcional ou o **Y** repete a ação. O analógico também funciona.

Só o nome em si é editável (até 24 caracteres): a região e a extensão, como `.USA.raw`, ficam como estão. Se já existir um cartão com o mesmo nome, o Swiss avisa e não muda nada. Os jogos associados ao cartão (veja [Associar um Cartão Virtual a um jogo](#associar-um-cartão-virtual-a-um-jogo)) passam a apontar para o nome novo automaticamente.

Os cartões **automáticos** — `MemoryCardA` e `MemoryCardB` — não podem ser renomeados. Jogos com **Cartão de Memória A / B** em "Automático" procuram esses arquivos pelo nome fixo (`MemoryCardA.<região>.raw`); se o nome mudasse, o jogo criaria um cartão novo e vazio e diria que o cartão está corrompido. Para dar um nome próprio aos saves de um jogo, crie um cartão novo e associe ao jogo.

## Excluindo um Cartão Virtual

Com o cursor na prateleira sobre um Cartão Virtual, pressione **Y** e escolha **Excluir**. Se esse VMC estiver associado a algum jogo (veja a seção seguinte), o Swiss avisa quais jogos usam esse cartão antes de você confirmar. Segure **L + A** para confirmar a exclusão, ou pressione **B** para cancelar. Vale o L apertado até o clique ou só puxado, desde que os dois botões estejam seguros ao mesmo tempo. Essa ação apaga **todos os saves daquele cartão** — não é possível desfazer.

Os cartões automáticos (`MemoryCardA` e `MemoryCardB`) voltam, vazios, quando você abre um jogo que os usa.

## Biblioteca: todos os seus saves, por jogo

![A Biblioteca](../imagens/pt/cartao-biblioteca.png)

Pressione **X** em qualquer lugar da tela Cartões para abrir a **Biblioteca**. Aqui os saves de todos os seus Cartões de Memória e Cartões Virtuais aparecem juntos, agrupados por jogo — útil para achar rapidamente todos os saves de um jogo específico sem precisar abrir cartão por cartão.

- Painel esquerdo (**Jogos**): lista todo jogo que tem pelo menos um save em algum cartão/VMC, ou um backup solto no SD.
  - **Cima/Baixo** — navega a lista de jogos.
  - **A** ou **Direita (→)** — abre a lista de saves daquele jogo.
  - **B** — sai da Biblioteca, voltando para a visão Cartões.
- Painel direito (**saves do jogo selecionado**): lista os saves daquele jogo em cartões/VMCs, seguido (se houver) de uma seção separada **Backups do SD** com os `.gci` soltos daquele jogo.
  - **Cima/Baixo** — navega a lista de saves (pula a linha divisória "Backups do SD").
  - **A** — abre o menu de ações para o save selecionado (Copiar para..., Renomear/Exportar, Excluir/Excluir backup).
  - **Esquerda (←)** — volta o foco para a lista de Jogos.

## Backups no SD

"Backups" são arquivos `.gci` soltos em `swiss/saves/` no SD (criados via **Exportar para SD**, ou por versões antigas do Swiss). Você chega neles de duas formas:

1. Pela ação **Importar do SD (.gci)** no menu de ações de um cartão — mostra os backups disponíveis para importar de volta.
2. Pela **Biblioteca**, na seção "Backups do SD" de um jogo — aqui você pode **Renomear**, **Duplicar** ou **Excluir** um backup, além de importá-lo, sem precisar passar por um cartão primeiro.

## Associar um Cartão Virtual a um jogo

Ao usar **Associar a um jogo...** em um save de um Cartão Virtual, o Swiss propõe um slot (Slot A ou B, com um palpite inicial baseado no nome do arquivo) — use **L/R** para trocar entre Slot A e Slot B antes de confirmar com **A**, ou **B** para cancelar. Depois de confirmado, esse VMC vira o cartão padrão para aquele jogo especificamente. Da próxima vez que você jogar esse jogo pelo Swiss, ele vai usar automaticamente esse Cartão Virtual, sem precisar selecioná-lo manualmente toda vez.

Essa mesma configuração também pode ser ajustada depois, jogo por jogo, na tela de configurações do jogo (**Cartão de Memória A / B**).

### Dois cartões no mesmo jogo

Você pode ter quantos Cartões Virtuais quiser em `swiss/saves/`, mas cada jogo enxerga no máximo dois de cada vez: um no Slot A e outro no Slot B.

1. Em **Configurações**, deixe **Emular Cartão de Memória** em **Sim**.
2. Na prateleira, use **Criar Novo…** para fazer os cartões.
3. Nas configurações do jogo, escolha um cartão em **Cartão de Memória A** e outro em **Cartão de Memória B**.

Em **Automático**, o jogo usa `MemoryCardA` e `MemoryCardB`, divididos entre todos os jogos da mesma região. Se o SD estiver num adaptador no Slot A ou B, esse slot não pode ser emulado; no SD2SP2, os dois funcionam.

## Avisos importantes

- **Nunca remova o Cartão de Memória físico** durante uma operação de leitura, gravação, exclusão ou formatação — a tela mostra um aviso ("Gravando save...", "Lendo save...", etc.) enquanto isso acontece. Remover o cartão nesse momento pode corromper os dados nele.
- Excluir um save ou um Cartão Virtual **não pode ser desfeito**. Sempre confira o nome antes de confirmar com **L + A**.
- Um Cartão de Memória físico com dados corrompidos será oferecido para formatação — formatar **apaga todos os saves daquele cartão**.

## Referência rápida de controles

| Tela / Contexto | Botão | Ação |
|---|---|---|
| Prateleira de cartões | Cima/Baixo | Navegar |
| Prateleira de cartões | A / Direita | Abrir cartão / Criar novo VMC |
| Prateleira de cartões | Y | Opções do Cartão Virtual (Renomear / Excluir) |
| Prateleira de cartões | X | Ir para Biblioteca |
| Prateleira de cartões | B | Sair do Gerenciador |
| Painel de detalhes | Setas/Analógico | Navegar saves |
| Painel de detalhes | A | Abrir menu de ações |
| Painel de detalhes | Esquerda (na 1ª coluna) / B | Voltar para a prateleira |
| Menu de ações | Cima/Baixo | Navegar opções |
| Menu de ações | A | Confirmar opção |
| Menu de ações | B | Cancelar |
| Criação de VMC | L/R ou Esquerda/Direita | Mudar tamanho |
| Criação de VMC | A | Criar |
| Criação de VMC | B | Cancelar |
| Renomear VMC | Cima/Baixo | Trocar a letra |
| Renomear VMC | Esquerda/Direita | Mover entre as letras |
| Renomear VMC | X | Maiúscula/minúscula |
| Renomear VMC | Y | Apagar a letra |
| Renomear VMC | L/R | Usar nome de jogo |
| Renomear VMC | A | Salvar |
| Renomear VMC | B | Cancelar |
| Associar a um jogo | L/R | Trocar entre Slot A e Slot B |
| Associar a um jogo | A | Confirmar |
| Associar a um jogo | B | Cancelar |
| Biblioteca (Jogos) | Cima/Baixo | Navegar jogos |
| Biblioteca (Jogos) | A / Direita | Ver saves do jogo |
| Biblioteca (Jogos) | B | Voltar para Cartões |
| Biblioteca (Saves) | Cima/Baixo | Navegar saves/backups |
| Biblioteca (Saves) | A | Abrir menu de ações |
| Biblioteca (Saves) | Esquerda | Voltar para lista de Jogos |
| Qualquer confirmação de exclusão | Segurar L + A | Confirmar exclusão |
| Qualquer confirmação de exclusão | B | Cancelar |
