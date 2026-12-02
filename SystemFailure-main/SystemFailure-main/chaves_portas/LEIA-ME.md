# Chave verde, portas trancadas e Sala de Máquinas

Conferido contra a `main` do AOC no commit `b9af4a9` (com inimigos, Enfermaria e a animação nova do machado).

## O que eu entendi (e o que ficou pronto)

- A **Sala de Máquinas** tem **duas entradas**: a da **esquerda** (vem do Spawn) e a de **baixo** (vem da Enfermaria). As duas só abrem com a **chave verde**.
- A porta da esquerda estava desenhada **aberta**. Agora aparece **fechada** até o jogador ter a chave, e **aberta** depois.
- A de baixo estava desenhada **fechada** (cinza com 3 luzes). Com a chave vira **verde cheio**.
- O personagem **pega a chave verde** ao chegar perto dela (menos de 12 pixels). O ícone no HUD **acende** e a chave **some** da tela.
- A **chave azul** fica para depois: ela aparece na Sala de Máquinas, mas **não pode ser pega** ainda.

![antes e depois](portas_antes_depois.png)

A porta da esquerda da Sala de Máquinas, **fechada** (sem a chave) e **aberta** (com a chave):

![fechada](maquinas_porta_fechada.png) ![aberta](maquinas_porta_aberta.png)

## O que alterar na `main` (3 patches, em ordem)

Na pasta do AOC, com o git instalado:

```
git apply patches/1_ligar_sala_de_maquinas.patch
git apply patches/2_chaves_tranca_e_desenho_das_portas.patch
git apply patches/3_machado_na_sala_de_maquinas.patch
make
```

| # | Patch | Arquivos que mexe | Para quê |
|---|---|---|---|
| 1 | `1_ligar_sala_de_maquinas.patch` | `constantes.inc`, `main.s`, `salas.s`, `mapas/spwan.s`, `mapas/enfermaria.s`, **`mapas/maquinas.s` (novo)** | **Liga a Sala de Máquinas** (sala 3) ao jogo e cria as duas passagens. |
| 2 | `2_chaves_tranca_e_desenho_das_portas.patch` | `chaves.s`, `fog-of-war.s`, `main.s`, `salas.s`, **`portas.s` (novo)** | Pegar a chave, acender o HUD, **trancar** as portas e **trocar o desenho**. |
| 3 | `3_machado_na_sala_de_maquinas.patch` | `machado.s` | O machado só na Sala de Máquinas, flutuando (já combinado antes). |

O patch **2 depende do 1** (ele edita a tabela de salas que o 1 cria). O 3 é independente. Se vocês **já têm a Sala de Máquinas ligada** na versão local, pulem o 1: mas aí as **passagens** que ele cria (veja "Se vocês já ligaram a sala") precisam estar iguais.

**Sem o git?** Os dois arquivos novos estão prontos em `arquivos_novos/` (`portas.s` e `maquinas.s`): copie para `src/` e `src/mapas/`. As edições nos outros arquivos estão listadas abaixo.

### O que cada patch faz, arquivo por arquivo

**Patch 1: ligar a Sala de Máquinas**
- `constantes.inc`: `NUM_ROOMS = 3` vira `4`. (`ROOM_MAQUINAS = 3` já existia.)
- `mapas/maquinas.s` **(novo)**: paleta, mapa e lista de portas da sala. As duas portas: esquerda (volta ao Spawn) e baixo (volta à Enfermaria).
- `mapas/spwan.s`: nova linha de porta, **direita** do Spawn → Sala de Máquinas.
- `mapas/enfermaria.s`: nova linha de porta, **cima** da Enfermaria → Sala de Máquinas.
- `salas.s`: acrescenta a sala 3 em cada tabela (`room_pal`, `room_nam`, `room_doors`, `room_fog`).
- `main.s`: `.include "mapas/maquinas.s"`.

**Patch 2: chaves, tranca e desenho das portas**
- `portas.s` **(novo)**: a tabela `room_need` (a **tranca**: o que precisa ter para entrar em cada sala) e a função `porta_tile`, que troca o desenho da porta (aberta ou fechada) conforme o jogador tem ou não a chave.
- `salas.s`: em `check_doors`, 7 linhas novas que consultam `room_need` antes de deixar o personagem entrar.
- `fog-of-war.s`: chama `porta_tile` nos pontos em que o mapa vai para a tela (carga da sala, tile descoberto pela névoa e sala sem névoa).
- `chaves.s`: pegar a chave (perto = pega, acende o HUD, a chave some).
- `main.s`: `.include "portas.s"`.

**Patch 3: machado** (`machado.s`): o machado só na Sala de Máquinas, em (224, 128), flutuando. A explicação completa está no `LEIA-ME` da pasta `machado_maquinas`, na branch `machado-maquinas` deste repositório.

## Como a tranca e o desenho funcionam

São **duas coisas separadas** que andam juntas:

1. **A tranca** (o que o jogo permite): a tabela `room_need` em `portas.s`, uma linha por sala. A linha da Sala de Máquinas é `ITEM_KEY_GREEN`. `check_doors` só deixa entrar quem tem o item. Como a regra é **por sala de destino**, as duas entradas ficam trancadas **sem mexer nas listas de portas**.
2. **O desenho** (o que o jogador vê): a tabela `porta_tab` em `portas.s` diz, para cada tile de porta, qual tile desenhar com e sem a chave. O mapa na ROM **não muda**: a troca acontece quando o tile vai para a tela.

Como a chave está no **Quarto 2** e as portas que ela abre ficam em **outras salas**, o desenho só precisa estar certo quando a sala é carregada. Por isso não há redesenho "ao vivo" no momento de pegar a chave.

## Os tiles de porta usados

| Porta | Fechada | Aberta |
|---|---|---|
| Vertical (Spawn à direita, Máquinas à esquerda) | `4E 4F / 5E 5F / 6E 6F / 7E 7F` (cinza com parafusos) | `CE CF / DE DF / EE EF / FE FF` (Spawn) e `CC CD / DC DD / EC ED / FC FD` (Máquinas): a porta verde |
| Painel horizontal (Enfermaria em cima, Máquinas embaixo) | `AC AD AE AF / BC BD BE BF` (3 luzes) | `8C 8D 8E 8F / 9C 9D 9E 9F` (verde cheio) |

Para trocar o desenho de alguma porta, é só mudar a linha correspondente nas colunas "fechada" e "aberta" de `porta_tab` em `portas.s`.

## ⚠️ Duas coisas que vocês precisam saber

**1. A porta vertical fechada aparece BRANCA no Spawn.** Não existe um desenho vertical "cinza com luzes verdes", então usei a porta cinza com parafusos, que é a mesma do Quarto 2 e da Enfermaria. Só que a **cor** de cada bloco 16x16 vem do atributo do mapa, e a região da porta no Spawn usa a **paleta 2 do Spawn** (`0F 19 3D 30`), que tem **branco** onde as outras salas têm cinza. Na Sala de Máquinas ela fica cinza normal (conferi: veja `maquinas_porta_fechada.png`). Eu **não alterei** o mapa nem a paleta (a paleta 2 do Spawn também pinta os armários e o ícone verde da chave do HUD). Se quiserem a porta cinza no Spawn, mudem no editor de mapa o atributo dos **2 blocos da porta** (x=240, y=112 e y=128) para a paleta 0. Isso é só no `.nam`, sem código.

**2. A RAM está quase cheia.** Cada sala com névoa gasta **120 bytes** de RAM para guardar o que já foi descoberto. Com 4 salas, sobram **127 bytes**: cabe **mais uma sala** (a Recepção), e a sexta **estoura**. Se vocês planejam mais de 5 salas, isso precisa ser resolvido antes (por exemplo, salas sem névoa, com `room_fog` em 0, não gastam esse espaço). A Zero Page está em 99 de 256 bytes.

## A chave azul (depois)

Já está pronta para ser ligada. Em `chaves.s`, na tabela `ck_tab_item`:

```asm
ck_tab_item:  .byte ITEM_KEY_GREEN, 0
```

Trocar o `0` por `ITEM_KEY_BLUE` faz a chave azul ser **pega**, acender o ícone azul e sumir da tela. Eu **testei essa troca** e funciona. O que falta para a azul é a **porta que ela abre** (a saída da Recepção, que ainda não existe): para isso, basta uma linha nova em `room_need` e linhas na `porta_tab`, usando `ITEM_KEY_BLUE`.

## Se vocês já ligaram a Sala de Máquinas na versão local

Eu testei só contra a `main` (onde ela **não** está ligada). Se a sua versão já a tem, o patch 1 pode conflitar. Nesse caso, o que o patch 2 precisa que exista é só isto:
- a sala 3 (`ROOM_MAQUINAS = 3`) nas tabelas de `salas.s`, com `NUM_ROOMS = 4`;
- as 4 passagens (as linhas de porta em `spwan.s`, `enfermaria.s` e `maquinas.s`), com os destinos e as posições de chegada do patch 1. Eu medi essas posições com a hitbox real do jogo: se usarem outras, confiram que o personagem **não nasce dentro da parede**.

## Como foi verificado

Tudo com o `ca65`/`ld65` reais (versão 2.19) e o `make` do AOC, rodando as ROMs num simulador de NES meu:

- **Aplicar os 3 patches em ordem** num AOC limpo e compilar gera uma ROM **idêntica** à que passou em todos os testes (`jogo_AOC_com_chaves_e_portas.nes`).
- **As 4 passagens** (Spawn↔Máquinas, Enfermaria↔Máquinas) funcionam **nos dois sentidos com a chave**, e o personagem não fica preso na chegada.
- **Sem a chave**, as duas entradas da Sala de Máquinas ficam **trancadas**, e as outras portas continuam livres.
- **Pegar a chave** nos 3 lugares possíveis: ela some, o ícone do HUD acende e o ícone azul continua apagado. O HUD fica aceso ao trocar de sala.
- **O desenho das portas** (lido da PPU durante o jogo): fechado sem a chave, aberto com ela, nas quatro portas.
- **A chave azul não é pega** (como combinado), e **ligá-la** trocando o `0` funciona.
- **O resto do jogo não muda:** em 8 partidas de 350 quadros com botões aleatórios, o personagem, as paletas e o HUD ficam idênticos ao AOC original (descontando o machado, que mudou de lugar de propósito).
- A trava `.assert` em `portas.s` faz o `ca65` **parar com uma mensagem clara** se alguém criar uma sala nova (`NUM_ROOMS`) e esquecer de acrescentar a linha em `room_need`.
- **Não foi testado no Mesen.** Eu rodei só no meu simulador.
- **Não testei com a ligação real de vocês** da Sala de Máquinas, porque ela não está na `main`.

### Erros meus que corrigi no caminho
- Meu primeiro `porta_tile` usava `pla` e depois testava uma flag que o `pla` já tinha apagado. Reescrevi sem isso.
- Uma comparação minha parecia mostrar o personagem pegando a chave junto com o machado: era o machado antigo em (32,32), que o patch 3 move para a Sala de Máquinas.
- Vários testes "falharam" por defeito do próprio teste (andar em linha reta numa sala que é labirinto, ou medir o movimento na direção da própria porta), e não do jogo. Refiz cada um e conferi o resultado.
