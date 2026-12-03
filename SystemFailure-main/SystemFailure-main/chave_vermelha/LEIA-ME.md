# Patch 7: a chave azul passa a ser vermelha

Vem depois dos patches 4, 5 e 6. Usa só paletas que o jogo já tem. Nenhuma paleta, nenhum `.chr` e nenhum mapa mudou.

## O que muda

| Onde | Antes | Agora |
|------|-------|-------|
| Chave no chão (sprite) | tiles `$32`.., paleta de sprite 0 (azul `$31`) | tiles `$30`.. (o mesmo desenho da verde), paleta de sprite **2**, a do zumbi: contorno `$06`, corpo `$16` vermelho, brilho `$30` |
| Ícone no HUD (coluna 17) | tile `$37`, paleta de fundo 3 (azul `$21`) | tile `$3A` (o mesmo da verde), paleta de fundo **0**, cor `$16`, o vermelho dos corações |

O corpo da chave no chão e o ícone do HUD são o mesmo vermelho (`$16`) em todas as salas.

## Arquivos (3)

| Arquivo | Alteração |
|---------|-----------|
| `src/chaves.s` | `ck_tab_tile: .byte $30, $30` e `ck_tab_attr: .byte $01, $02` |
| `src/constantes.inc` | `HUD_TILE_KEY = $3A` |
| `src/hud.s` | `hud_room_setup` grava o atributo `$23C4` com o bloco das colunas 16-17, linhas 0-1, na paleta 0 (os outros bits ficam como no mapa). Nesse bloco só existe o ícone: a linha 1 ali é vazia nas 4 salas. |

No código o nome continua `ITEM_KEY_BLUE` / "chave azul", para não quebrar o que o resto do grupo já usa.

## Como aplicar

Com os patches 4, 5 e 6 já aplicados:

```
git apply --ignore-whitespace --check C:\caminho\chave_vermelha\patches\7_chave_azul_vira_vermelha.patch
git apply --ignore-whitespace C:\caminho\chave_vermelha\patches\7_chave_azul_vira_vermelha.patch
make
```

Se o `--check` falhar, use `4_a_7_juntos_sobre_a_main.patch`, que vale para a main `25406bb`. Ele precisa do
`Rooms.chr` do patch 4 (`chaves_nevoa_azul/arquivos_novos/Rooms.chr`).

## Testado (sem Mesen)

- Nos 3 lugares da chave: o sprite usa os tiles `$30 $31 $40 $41` com paleta 2, e o corpo é `$16`. A chave continua oculta pela névoa até o personagem chegar perto, e é pega normalmente.
- O ícone fica na coluna 17, com tile `$3A`, paleta 0 e cor `$16`, nas 4 salas.
- A nametable e os atributos são iguais aos do patch 6, exceto os bits 0-1 do byte `$23C4`.
- 8 partidas aleatórias de 5.000 quadros jogam igual ao patch 6, exceto pela cor da chave.
- A ROM gerada depois de aplicar os patches 4 a 7 (com CRLF) é idêntica a `jogo_AOC_patch7.nes`.

**Limite:** o contorno (`$06`) e o corpo (`$16`) são dois vermelhos próximos, então a chave fica menos recortada que a
azul. Perto das manchas de sangue do mapa, ela se destaca menos. Mudar isso exige mexer na paleta 2, que é a do zumbi.
