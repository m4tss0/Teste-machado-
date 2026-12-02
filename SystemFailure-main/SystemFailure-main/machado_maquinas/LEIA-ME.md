# Machado só na Sala de Máquinas, flutuando

Conferido contra a `main` atual do AOC (commit `b9af4a9`, com inimigos, Enfermaria e a animação nova do machado).

## Resposta curta: basta alterar o `machado.s`?

**Sim. Só o `src/machado.s` precisa mudar.** Conferi isso compilando o AOC atual com **apenas** o `machado.s` novo: a ROM é idêntica, byte a byte, à que passou em todos os testes. Não mexe em `main.s`, `constantes.inc`, `salas.s`, `TitleSprites.chr` nem em nenhum outro arquivo.

Existe uma segunda mudança, **opcional**, em outro arquivo: uma limpeza de 5 linhas no `chaves.s` (veja "A limpeza opcional no `chaves.s`" mais abaixo). Ela não muda o jogo.

O machado agora:

- **aparece só na Sala de Máquinas**, no canto circulado: o corredor da direita, **logo abaixo da lixeira** e à direita da placa "WE SEES YOU". Em pixels, o ponto é **(224, 128)**.
- **fica subindo e descendo** como as chaves: sobe e desce de 1 em 1 pixel, em degraus, num total de 3 pixels. Um ciclo dura 64 quadros (um pouco mais de 1 segundo).
- **só pode ser pego nessa sala.** Nas outras salas ele fica escondido.

Antes, o machado aparecia em todas as salas, no canto de cima à esquerda (32, 32).

![machado na sala](machado_na_sala.png)

## Como aplicar

Duas formas:

1. **Substituir o arquivo.** Copie o `machado.s` desta pasta por cima do `src/machado.s` do AOC. Ele é o `machado.s` atual do AOC (inclusive com a animação nova do machado "respirando" parado) mais as mudanças abaixo.
2. **Aplicar o patch**, com o git instalado, na pasta do AOC: `git apply machado_maquinas.patch`. Para desfazer: `git apply -R machado_maquinas.patch`.

### As mudanças no `machado.s` (para você conferir)

**1. Sala e posição do machado**, no bloco `CONFIGURACAO`. Estas são as únicas linhas que você muda para outro lugar ou outra sala:

```asm
AX_SALA      = ROOM_MAQUINAS ; sala onde o machado fica no chao: so la ele aparece e so la da pra pegar
AX_ITEM_X    = 224          ; corredor da direita da Sala de Maquinas, logo abaixo da lixeira
AX_ITEM_Y    = 128
```

`ROOM_MAQUINAS` já existe no `constantes.inc` de vocês (vale 3). Não precisa definir nada.

**2. Em `machado_update`**, só dá para pegar na sala dele (3 linhas depois do "já pegou?"):

```asm
    lda room
    cmp #AX_SALA
    bne @desenha
```

**3. Em `machado_draw`**, no machado do chão: só desenha na sala dele, e flutua:

```asm
    lda room
    cmp #AX_SALA
    beq @no_chao
    ldx #AX_OAM_CHAO
    jmp ax_hide             ; outra sala: esconde
@no_chao:
    ...
    lda anim_timer          ; flutua: sobe e desce 0 a 3 pixels
    lsr a
    lsr a
    lsr a                   ; o passo muda a cada 8 quadros
    and #%00000111
    tay
    lda #AX_ITEM_Y
    sec
    sbc ax_tab_sobe, y
    sta ax_y
```

**4. A tabela da subida**, no fim, junto de `ax_tab_set`:

```asm
ax_tab_sobe: .byte 0, 1, 2, 3, 3, 2, 1, 0
```

Para o machado flutuar **mais rápido**, tire um `lsr a` (o passo passa a durar 4 quadros). Para flutuar **mais alto**, aumente os números de `ax_tab_sobe`.

## Importante: a Sala de Máquinas precisa estar ligada ao jogo

Na `main` do AOC, a Sala de Máquinas **ainda não está nas tabelas de `salas.s`** (o `constantes.inc` só a reserva: `ROOM_MAQUINAS = 3`, com `NUM_ROOMS = 3`). Enquanto isso, **o machado não aparece em lugar nenhum**, e portanto não dá para pegá-lo. Isso é o esperado. Quando vocês ligarem a sala, ela precisa ser a **sala número 3** (a quarta nas tabelas `room_*`), que é o número que já está em `ROOM_MAQUINAS`, e o machado passa a aparecer nela.

Eu **não testei com a ligação real de vocês**, porque ela ainda não existe na `main`. Testei com uma ligação provisória, só na ROM de demonstração.

## A limpeza opcional no `chaves.s`

O `chaves.s` que está no AOC tem 5 linhas de "reserva" que definem `ROOM_MAQUINAS = 2` **caso o `constantes.inc` não a defina**. Isso vem de uma época em que a sala 2 ainda não existia. Hoje a sala 2 é a **Enfermaria**, então, se alguém um dia apagar a linha `ROOM_MAQUINAS = 3` do `constantes.inc`, as chaves e o machado passariam a apontar para a Enfermaria **em silêncio**. Isso não acontece hoje, porque o `constantes.inc` define a constante e a reserva é ignorada.

O `chaves_limpeza.patch` apaga essa reserva. Depois dele, se faltar `ROOM_MAQUINAS`, o `ca65` dá **erro alto** (`Symbol 'ROOM_MAQUINAS' is undefined`) em vez de compilar errado. Conferi: a ROM do jogo sai **idêntica** com e sem essa limpeza. É sua escolha aplicar ou não: `git apply chaves_limpeza.patch`.

## Como o machado chega lá

O corredor da direita da Sala de Máquinas é fechado por cima pela lixeira, então se chega **por baixo**. Pelo cálculo com a hitbox real do jogo, da porta da esquerda até o machado são **534 passos** (uns 9 segundos), dando a volta pela sala. O personagem consegue pegar o machado a partir de 80 posições diferentes (a menos de 12 pixels dele).

## Para ver

- **`jogo_AOC_com_machado_na_sala_de_maquinas.nes`**: o jogo atual do AOC com o `machado.s` novo. Como a Sala de Máquinas não está ligada, o machado **não aparece** nele (é o esperado). Serve para conferir que o resto do jogo está igual.
- **`demo_sala_de_maquinas.nes`**: o mesmo jogo com uma **ligação provisória** da Sala de Máquinas como sala 3, só para esta demonstração: uma porta na **direita da Enfermaria** leva a ela, e uma porta à esquerda da sala volta. Aperte START, vá ao Quarto 2 pela porta de baixo do Spawn, entre na Enfermaria pela direita do Quarto 2 e atravesse o labirinto até a abertura da direita.

![machado flutuando](machado_flutuando.png)

A imagem acima mostra os 8 passos do ciclo (a linha vermelha é o topo do quadrado de 16x16 do machado no chão).

## O que foi verificado

Tudo com o `ca65`/`ld65` reais (versão 2.19) e o `make` do AOC, rodando as ROMs num simulador de NES meu:

- **O machado só aparece na Sala de Máquinas:** no Spawn, no Quarto 2 e na Enfermaria ele não aparece. Na Sala de Máquinas aparece no ponto certo, com os tiles e a paleta certos.
- **A flutuação:** em 200 quadros, a posição bate com um modelo escrito à parte. O machado sobe e desce entre Y=125 e Y=128, em degraus de 1 pixel, com ciclo de 64 quadros.
- **Pegar:** andando pelo corredor da direita, o personagem pega o machado, que some do chão e aparece na mão. O HUD recebe o machado (`items` passa de `00000000` para `00000100`). O golpe com A continua funcionando, e a animação nova do machado "respirando" parado também.
- **O resto do jogo não muda:** comparei o AOC antigo e o novo em 6 partidas com botões aleatórios, com os inimigos andando. O personagem, as paletas, o fundo, o HUD, a névoa e as chaves ficaram idênticos. As únicas diferenças acontecem de propósito, nas partidas em que o jogador anda até o canto (32, 32): o AOC antigo pega o machado ali e o novo não, porque ele não está mais lá.
- `machado.s` compila sem erro. O único aviso (`ax_draw16 is defined but never used`) já existia antes da mudança.
- **Não foi testado no Mesen.** Eu rodei só no meu simulador.
