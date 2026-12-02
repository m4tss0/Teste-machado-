# Patch 4: névoa nos itens, ícone verde, painel de baixo e chave azul

> **Atualização:** o item 3 abaixo (painel de baixo da Máquinas sempre fechado) foi **substituído pelo patch 5**, na pasta
> `portas_abrem_ao_usar/`: agora todas as portas começam fechadas e abrem quando o jogador as usa. Os outros itens
> (névoa, ícone verde, chave azul) continuam valendo como descritos aqui.

Este patch vale para a `main` do AOC no commit **25406bb** ("Mecânica Chave Verde"). Ele **não** repete os
patches 1, 2 e 3 (a pasta `chaves_portas/` desta branch já está aplicada na main; pode ignorar).

## O que muda no jogo

| # | Pedido | Como ficou |
|---|--------|------------|
| 1 | Chave e machado ocultos pela névoa | A chave verde (Quarto 2), a chave azul e o machado (Sala de Máquinas) só aparecem quando o personagem chega perto o bastante para a névoa revelar o lugar deles. É a mesma regra do inimigo mascarado (`in_revelado`). Depois de revelados, continuam visíveis até serem pegos. |
| 2 | Ícone da chave verde com a mesma cor | O ícone verde do HUD agora é verde (era cinza em todas as salas). O azul já era azul. |
| 3 | Painel de baixo da Sala de Máquinas | Volta ao desenho original (fechado, com as 3 luzes), mesmo com a chave verde. |
| 4 | Pegar a chave azul | Ao chegar perto, a chave some e o ícone azul acende no HUD (coluna 17). Por enquanto ela não abre nada. |

Detalhes de cada item:

1. **Névoa.** `chaves.s` e `machado.s` perguntam a `in_revelado` (que já existe em `inimigos.s`) se o tile do meio
   do item foi revelado. Se não foi, o sprite fica fora da tela. Em sala sem névoa, tudo aparece.
2. **Ícone verde.** O tile `$37` do HUD só usa a cor de índice 2, e nenhuma paleta de fundo do jogo tem verde nesse
   índice (o verde está no índice 1). Por isso o ícone verde saía cinza. A solução foi criar o tile `$3A` no
   `Rooms.chr` (mesmo desenho do `$37`, mas no índice 1) e usá-lo só para a chave verde. A paleta das salas não mudou,
   então portas e armários continuam iguais.
3. **Painel de baixo da Máquinas.** O painel de cima da Enfermaria e o de baixo da Máquinas usam os mesmos tiles
   (`$AC..$BF`). Em `portas.s` entrou a coluna `porta_tab_sem`, que diz em que sala uma linha **não** troca o desenho.
   O painel horizontal tem `ROOM_MAQUINAS` nessa coluna. O painel de cima da Enfermaria continua indo de 3 luzes
   para verde cheio quando o jogador tem a chave, e as portas verticais (Spawn e Máquinas) continuam fechada → aberta.
4. **Chave azul.** Em `chaves.s`, `ck_tab_item` passou de `ITEM_KEY_GREEN, 0` para `ITEM_KEY_GREEN, ITEM_KEY_BLUE`.

## O que alterar na main (6 arquivos, `main.s` não muda)

| Arquivo | Alteração |
|---------|-----------|
| `src/chaves.s` | bloco da névoa em `@desenha`; chave azul pegável (`ck_tab_item`) |
| `src/machado.s` | bloco da névoa em `@no_chao` |
| `src/portas.s` | coluna `porta_tab_sem` e o teste dela em `porta_tile` |
| `src/constantes.inc` | nova constante `HUD_TILE_KEY_G = $3A` |
| `src/hud.s` | a chave verde usa `HUD_TILE_KEY_G` |
| `assets/Tiles/Rooms.chr` | só o tile `$3A` muda (o resto do arquivo é idêntico) |

Os cinco arquivos `.s`/`.inc` vão no patch. O `Rooms.chr` é binário, então vai como arquivo pronto em
`arquivos_novos/Rooms.chr` (copiar por cima).

## Como aplicar (Windows, cmd)

Troque `C:\caminho\AOC` pela pasta do AOC e `C:\caminho\patch4` pela pasta `chaves_nevoa_azul` desta branch.

```
cd C:\caminho\AOC
git status
git pull
git log --oneline -1
```

O último comando deve mostrar `25406bb Mecânica Chave Verde` (ou um commit mais novo que não tenha mexido nesses
arquivos). Depois:

```
git apply --ignore-whitespace --check C:\caminho\patch4\patches\4_nevoa_hud_painel_chave_azul.patch
git apply --ignore-whitespace C:\caminho\patch4\patches\4_nevoa_hud_painel_chave_azul.patch
copy /Y C:\caminho\patch4\arquivos_novos\Rooms.chr assets\Tiles\Rooms.chr
make
```

- `--ignore-whitespace` é necessário porque os arquivos do Windows têm final de linha CRLF.
- O `--check` só confere se o patch cabe, sem alterar nada. Se der `patch does not apply`, alguém mexeu nos mesmos
  trechos depois do 25406bb: me mande a mensagem de erro e o `git log --oneline -5`.
- Para desfazer antes de commitar: `git checkout -- src assets/Tiles/Rooms.chr`.
- Se o `Rooms.chr` da main mudou depois do 25406bb (alguém editou no NEXXT), **não** copie o arquivo por cima.
  Me avise: o único ajuste necessário é o tile `$3A`.

Depois de testar no Mesen, para enviar ao grupo:

```
git add src assets/Tiles/Rooms.chr
git commit -m "Nevoa em chaves e machado, icone verde, painel de baixo da Maquinas, chave azul"
git push
```

## O que foi testado e o que não foi

Testado **sem Mesen**: compilei com `ca65`/`ld65` de verdade (cc65 2.19) e rodei a ROM num simulador de NES que fiz
em Python. A ROM `jogo_AOC_patch4.nes` é byte a byte igual à que sai dos mesmos comandos do `Makefile` (`ca65` + `ld65`) depois
de aplicar o patch e copiar o `Rooms.chr` (conferi com `cmp`, em cópia com final de linha LF e em cópia com CRLF).

- **Névoa:** nos 3 lugares da chave verde, nos 3 da azul e no machado, o item começa oculto ao entrar na sala e, em
  **todos os quadros** da caminhada até ele, sprite visível = tile revelado. Depois de revelado, não some de novo.
  Com `fog_on = 0` (sala sem névoa) a chave verde aparece de longe.
- **Chave azul:** nos 3 lugares, `items` vai a `011`, o ícone da coluna 17 vira `$37` e a chave some.
- **Ícone verde:** tile `$3A` na coluna 15 nas 4 salas, com cor verde na paleta de cada sala (`$19` no Spawn e no
  Quarto 2, `$1A` na Enfermaria e na Máquinas).
- **Painel de baixo da Máquinas:** `AC AD AE AF / BC BD BE BF` mesmo com a chave. O painel de cima da Enfermaria vira
  `8C..9F` com a chave e `AC..BF` sem ela. A porta da esquerda da Máquinas continua desenhada aberta e a entrada pelo Spawn e pela Enfermaria continua
  funcionando com a chave. Apertar BAIXO no painel
  continua voltando para a Enfermaria.
- **Comparação com a main atual:** 16 partidas aleatórias de 5.000 quadros nas duas ROMs (as 4 salas foram visitadas
  em várias delas). Fora das diferenças pedidas (sprites do machado no chão e das chaves, ícones do HUD, bit da chave azul,
  painel de baixo da Máquinas), estado do jogo, OAM, paletas e nametable foram iguais em todos os quadros.

**Não testado:** no Mesen e em console de verdade. Vale rodar `make run` e olhar as 4 coisas acima.

## Limites que vocês precisam saber

- **Cor do ícone verde.** No HUD o verde é `$19`/`$1A` (verde escuro). A chave verde do mundo usa `$2A` (verde claro).
  São "primos", não iguais. O NES só tem 4 cores por paleta e o HUD usa a paleta de fundo da sala, então não dá para
  ter o mesmo verde claro sem mudar as paletas e estragar portas e armários. O azul tem o mesmo problema em menor grau
  (HUD `$21`, chave `$31`). Se quiserem o tom exato, o caminho é reservar uma paleta de fundo só para o HUD.
- **Porta de baixo da Máquinas.** Entendi "a que já estava inicialmente" como o desenho **fechado, com 3 luzes**, em
  todos os casos. Só esse painel (o de baixo da Máquinas) fica fixo. Se você quis dizer outra coisa, é só trocar
  `ROOM_MAQUINAS` por `$FF` nas 8 últimas linhas de `porta_tab_sem`.
- **A chave azul ainda não abre nada.** A saída da Recepção não existe no jogo. Quando existir, é acrescentar linhas
  na tabela de `portas.s` com `ITEM_KEY_BLUE` e uma linha em `room_need` (o comentário no topo de `portas.s` explica).

## Imagens (pasta `imagens/`)

1. `1_hud_chaves_antes_depois.png`: HUD com as duas chaves nas 4 salas, antes e depois.
2. `2_nevoa_chaves.png`: chave verde (Quarto 2) e chave azul (Máquinas) ocultas, quase reveladas e reveladas.
3. `3_nevoa_machado.png`: o mesmo para o machado.
4. `4_painel_de_baixo_maquinas.png`: painel de baixo da Máquinas com a chave verde, antes (aberto) e depois (original).
