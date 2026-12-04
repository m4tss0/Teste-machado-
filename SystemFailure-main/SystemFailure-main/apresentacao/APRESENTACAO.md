# Apresentação: machado, chaves e névoa (fog of war)

Tempo: **cerca de 4 minutos** (15 min ÷ 4 pessoas). Referência: `main` do AOC, commit `1642dab`. Os números de linha
valem para esse commit. Se alguém do grupo mexer nos arquivos, as linhas deslocam um pouco.

| Parte | Tempo | Arquivo principal |
|-------|-------|-------------------|
| 0. Abertura e a ideia em comum | 0:30 | `machado.s` (`ax_draw16`) |
| 1. Machado | 1:00 | `machado.s` |
| 2. Chaves | 1:15 | `chaves.s` |
| 3. Névoa | 1:00 | `fog-of-war.s`, `inimigos.s` (`in_revelado`) |
| 4. Fechamento | 0:15 | `main.s` |

Abra os arquivos nessa ordem, cada um já na linha indicada. Projete as imagens de `imagens/` na hora de falar dos tiles.

---

## 0. Abertura (0:30)

**Fale:** "Eu fiquei com os itens do jogo, o machado e as duas chaves, e com a névoa que esconde tudo até o
personagem chegar perto. As três partes usam a mesma ideia: um **sprite de 2×2 tiles**, desenhado direto na **OAM**,
e a posição dele em pixels."

**Mostre:** `machado.s`, rotina `ax_draw16` (linha 221).

- Um sprite do NES tem 8×8 pixels. Para ter 16×16, o jogo usa **4 sprites** com os tiles **T, T+1, T+$10, T+$11**
  (tile de cima/esquerda, cima/direita, baixo/esquerda, baixo/direita).
- Cada sprite ocupa **4 bytes na OAM**: Y, tile, atributo, X. O atributo guarda a **paleta de sprite** (2 bits) e o
  **espelhamento** (bit `$40`).
- A OAM é copiada para a PPU todo quadro pelo NMI (`main.s`, linha 209). O código só escreve na cópia em RAM.

---

## 1. Machado (1:00) — `src/machado.s`

| O que mostrar | Linhas |
|---------------|--------|
| Configuração: onde fica, distância para pegar, paleta | 6–13 |
| `machado_update`: o personagem chegou perto? Pegou | 48–78 |
| `machado_draw`, parte do chão: névoa e flutuação | 97–125 |
| `machado_draw`, parte da mão: qual quadro desenhar | 127–204 |
| Tabelas: tiles, deslocamentos e conjunto por direção | 296–317 |

**Fale:**
1. **Pegar** (linhas 55–78): o machado está no chão em (224, 128), na Sala de Máquinas. Quando `|player − machado| < 12`
   pixels em X **e** em Y, `ax_have` vira 1, o ícone acende no HUD (`hud_give_item`) e toca o som.
2. **No chão** (97–125): ele **flutua**, subindo 0, 1, 2, 3, 3, 2, 1, 0 pixels (`ax_tab_sobe`), um passo a cada
   8 quadros. O passo vem do relógio `anim_timer` dividido por 8 (três `lsr`). Antes disso ele pergunta à névoa se o
   lugar já foi revelado (explico na parte 3).
3. **Na mão** (127–204): o quadro depende do que o personagem faz. Parado, o machado "respira"; andando, balança;
   atacando, passa por 3 fases de 4 quadros (preparar, golpe, recuperar). A posição é a do personagem mais um
   deslocamento da tabela `ax_tab_dx/dy`.
4. **Esquerda é espelho da direita**: o jogo só tem desenhos para direita, baixo e cima. Para a esquerda liga o bit
   `$40` do atributo e troca a posição dos tiles (`@espelhado`, linha 259).
5. **Para que serve**: só o machado faz o **zumbi** sumir (`combate.s`, `cb_machadada`). O mascarado morre com ou sem
   ele.

**Tiles de arte** (`imagens/1_machado_tiles.png` e `4_mapa_TitleSprites_chr.png`):
- Estão em `assets/Tiles/TitleSprites.chr`, nas **4 últimas linhas da folha** (`$C0–$FF`). Cada quadro é um bloco 2×2 do NEXXT.
- **16 quadros**: 3 conjuntos de 5 (**direita**, **baixo**, **cima**) + 1 do chão. Os 5 quadros de cada conjunto são
  andar A, andar B, preparar, golpe e recuperar.
- Paleta de sprite 3 (`$0F $07 $10 $28`): preto, marrom do contorno, **cinza da lâmina** e **amarelo do cabo**.

---

## 2. Chaves (1:15) — `src/chaves.s`

| O que mostrar | Linhas |
|---------------|--------|
| Cabeçalho: o que faz e como o sorteio funciona | 1–35 |
| `chaves_tick` (conta na tela inicial) e `chaves_init` | 68–88 |
| `ck_sorteia`: o LFSR | 95–117 |
| `chave_desenha`: sala certa, pegar, névoa, flutuar, OAM | 148–294 |
| Tabelas: sala, tile, paleta, lugares (X, Y) | 299–320 |

**Fale:**
1. **Duas chaves, um desenho.** A chave **verde** (Quarto 2) abre a Sala de Máquinas. A **vermelha** (Sala de Máquinas)
   abre a saída da Recepção. É o mesmo desenho (`ck_tab_tile`: `$30` nas duas). Só muda a **paleta de sprite**:
   1 = verde, 2 = vermelha (`ck_tab_attr`, linha 304).
2. **Sorteio sem número aleatório** (o NES não tem). Na tela inicial `chaves_tick` soma 1 por quadro. Quando o jogador
   aperta START, esse contador é a **semente**: depende de quanto tempo ele esperou. `ck_sorteia` embaralha a
   semente com um **LFSR de 8 bits** (8 passos, `eor $B8`) e tira o resto da divisão por 3. Resultado: cada chave fica em
   **1 de 3 lugares**, listados em `ck_tab_x` e `ck_tab_y` (linhas 316–317).
3. **Cada chave só existe na sala dela** (linhas 150–159): nas outras, os 4 sprites vão para Y = `$FF` (fora da tela).
4. **Pegar** (linhas 195–203): mesma conta do machado, distância menor que 12. O bit do item entra em `items` e o
   HUD mostra o ícone. `ck_tab_item` diz qual bit cada chave dá.
5. **Para que servem**: a verde é pedida em `room_need` (`portas.s`, linha 269) para **entrar** na Sala de Máquinas.
   A vermelha é conferida em `salas.s` (linhas 66–77) para a porta da Recepção levar à tela de vitória.
6. **Névoa** (linhas 211–236): a chave só aparece quando o tile do meio dela foi revelado.

**Tiles de arte** (`imagens/2_chaves_tiles.png`):
- **Sprite no chão**: 2×2 em `TitleSprites.chr`, tiles `$30 $31 / $40 $41`. Fica **deitada** (12×8 pixels dentro do
  bloco de 16×16).
- **Ícone no HUD**: 1 tile só, o `$37` de `Rooms.chr` (fundo, não sprite). Ele é desenhado na **cor 1** da paleta. O
  `hud_room_setup` (`hud.s`, linhas 241–264) muda a **paleta da coluna**: coluna 15 usa a paleta 2 (verde) e a coluna 17
  usa a paleta 0 (vermelho `$16`). Os dois ícones são o mesmo tile com paletas diferentes.

---

## 3. Névoa / fog of war (1:00) — `src/fog-of-war.s`

| O que mostrar | Linhas |
|---------------|--------|
| Cabeçalho: ideia geral e quem chama quem | 1–19 |
| `fog_room_setup` e `fog_load_nametable`: ao entrar na sala | 28–105 |
| `fog_reveal`: o quadrado revelado em volta do personagem | 127–275 |
| `fog_flush`: o NMI manda os tiles novos para a PPU | 281–305 |
| `in_revelado` (em `inimigos.s`): "esse tile já foi visto?" | 1094–1123 |
| Constantes `FOG_SIZE`, `FOG_TILE`, `FOG_BUF_MAX` | `constantes.inc` 77–80 |

**Fale:**
1. **Um bit por tile.** Cada sala tem um mapa de bits na RAM (`fog_bits`): 32×30 tiles = 960 bits = **120 bytes
   por sala**. Bit 1 = tile descoberto. Os bits nunca são apagados, então sair e voltar mantém o que já foi visto.
2. **Ao entrar na sala** (`fog_room_setup`): copia a nametable para a PPU, mas troca por `FOG_TILE` (tile `$00`, um
   tile vazio, só a cor de fundo) os tiles que não foram descobertos.
3. **Todo quadro** (`fog_reveal`): marca como descobertos os tiles de um quadrado de **6×6 tiles (48 pixels)** com o
   personagem no centro, arredondado para blocos 2×2 (o mesmo bloco 16×16 das paredes e da paleta). Cada tile novo
   entra numa **fila** (`fog_buf`).
4. **No NMI** (`fog_flush`): a PPU só pode ser escrita no vblank, e o vblank é curto. Por isso a fila manda no
   máximo **32 tiles por quadro** (`FOG_BUF_MAX`). Se a fila enche, o resto fica para o quadro seguinte.
5. **A colisão não usa a névoa.** Ela lê a nametable da ROM, então uma parede escondida continua sendo parede.
6. **Como machado e chaves se ligam à névoa**: `in_revelado` recebe a coluna e a linha de um tile e devolve o
   resultado no **Carry** (1 = já visto). O machado (`machado.s` 99–104), as chaves (`chaves.s` 211–236) e os
   mascarados (`parados.s` 100) perguntam a ela antes de se desenhar. Se não foi visto, o sprite vai para Y = `$FF`.

**Tiles de arte** (`imagens/3_nevoa.png` e `5_mapa_Rooms_chr.png`):
- O **tile `$00`** de `Rooms.chr` é o da névoa: nenhum pixel desenhado, só a cor 0 da paleta (preto).
- A névoa reaproveita a arte do fundo. Ela só decide, tile a tile, se mostra o tile do mapa ou o `$00`.
- O quadrado amarelo da imagem é a área revelada; na segunda foto a chave verde aparece porque o tile do meio dela
  entrou nessa área.

---

## 4. Fechamento (0:15) — `src/main.s`, linhas 126–136

**Fale:** "A ordem em cada quadro importa: `fog_update` roda **antes** de `machado_update` e `chaves_update`. Assim o
item sempre pergunta à névoa já atualizada naquele quadro, e o sprite aparece no mesmo quadro em que o tile é
revelado. Passo para o próximo integrante."

---

## Demonstração no emulador (30 s, se der tempo)

1. Na tela inicial, **SELECT + START** liga o **modo de teste** (o personagem não toma dano). Assim os inimigos não
   atrapalham a demo.
2. **Spawn → porta de baixo → Quarto 2.** A tela está preta. Ande até a chave verde (um dos 3 lugares): ela aparece só
   quando você chega perto, flutuando.
3. Volte ao Spawn e entre pela **porta da direita** (a porta abre antes de a sala trocar).
4. Na **Sala de Máquinas**, o machado está no corredor da direita. Pegue e aperte **A** para atacar. A chave vermelha
   fica em um de 3 lugares.

Para mostrar outro sorteio, reinicie o jogo e espere um tempo diferente na tela inicial antes de apertar START.

## Perguntas que o professor pode fazer

- **Por que não existe `random()`?** O 6502 do NES não tem gerador de números aleatórios. Usamos o tempo de espera na
  tela inicial como semente e um LFSR para embaralhar (`chaves.s`, linhas 95–117).
- **Por que a PPU só é escrita no NMI?** Fora do vblank a PPU está lendo a memória de vídeo para desenhar a tela.
  A fila `fog_buf` junta os tiles no código principal e o NMI os despeja (`fog-of-war.s`, 281).
- **Por que sprites 2×2?** O sprite tem 8×8 pixels. Para desenhos de 16×16, usamos 4 sprites. Os tiles ficam
  em posições fixas da folha (T, T+1, T+$10, T+$11), então basta guardar o número de T.
- **Como o espelhamento funciona?** O bit `$40` do atributo espelha cada sprite. Para o 2×2 inteiro ser
  espelhado, também trocamos a coluna esquerda com a direita (`machado.s`, `@espelhado`).
- **Por que `ITEM_KEY_BLUE` se a chave é vermelha?** A chave era azul no começo. Mudamos só a paleta e mantivemos o
  nome no código para não mexer no resto do jogo.

## Imagens (pasta `imagens/`)

1. `1_machado_tiles.png`: os 16 quadros do machado, com o número de cada tile.
2. `2_chaves_tiles.png`: a chave nas duas paletas, o 2×2 desmontado, o ícone do HUD e os lugares do sorteio.
3. `3_nevoa.png`: a névoa ao entrar na sala e depois de andar, com o quadrado revelado em amarelo.
4. `4_mapa_TitleSprites_chr.png`: folha de sprites, com os tiles do machado e das chaves marcados.
5. `5_mapa_Rooms_chr.png`: folha de fundo, com o tile da névoa (`$00`) e os ícones do HUD (`$37` e `$38`) marcados.
