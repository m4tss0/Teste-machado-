# Patches 5 e 6: as portas começam fechadas e abrem quando o jogador as usa

> **Patch 6 (atualização):** a porta vertical (Spawn direita e Máquinas esquerda) fechada agora é a **porta verde fechada**
> (`CC..FD`), e não mais o retângulo cinza de cantos arredondados (`4E..7F`). A aberta é a porta verde entreaberta
> (`CE..FF`), igual nas duas salas. Só mudou a tabela de tiles em `src/portas.s`. Para quem já aplicou o patch 5:
> `git apply --ignore-whitespace patches\6_porta_verde_fechada.patch` e `make`. Onde este texto diz `4E..7F`, vale `CC..FD`.

Este patch vem **depois do patch 4** (pasta `chaves_nevoa_azul/`). Ele substitui só o item 3 do patch 4
(painel de baixo da Máquinas sempre fechado). Névoa, ícone verde e chave azul continuam como estavam.

## O que estava errado

No patch 4 o desenho da porta dependia só de o jogador **ter** a chave. Com a chave na mão, toda porta já
aparecia aberta assim que era vista (Spawn direita, Enfermaria cima, Máquinas esquerda) e nenhuma porta fazia a
troca de fechada para aberta na hora de usar. O painel de baixo da Máquinas ficava fechado o tempo todo e nunca abria.

## Como funciona agora

As 4 portas com desenho seguem a mesma regra:

1. **Ao entrar na sala, a porta está sempre fechada**, com ou sem a chave.
2. **Ao usar a porta**, isto é, encostar nela e apertar na direção dela, sem estar trancada:
   a porta troca para o desenho **aberto**, fica aberta por ~1/3 de segundo (20 quadros) com o jogo parado,
   e só então a sala troca.
3. **Na sala nova**, a porta do outro lado está fechada de novo.
4. **Sem a chave**, a porta de entrada da Máquinas continua fechada e trancada, sem animação.

| Porta | Fechada | Aberta |
|-------|---------|--------|
| Spawn, direita | porta verde fechada: `CC CD / DC DD / EC ED / FC FD` | entreaberta: `CE CF / DE DF / EE EF / FE FF` |
| Máquinas, esquerda | porta verde fechada: `CC CD / DC DD / EC ED / FC FD` | entreaberta: `CE CF / DE DF / EE EF / FE FF` |
| Enfermaria, cima | `AC AD AE AF / BC BD BE BF` (3 luzes) | `8C 8D 8E 8F / 9C 9D 9E 9F` (verde cheio) |
| Máquinas, baixo | `AC AD AE AF / BC BD BE BF` (3 luzes) | `8C 8D 8E 8F / 9C 9D 9E 9F` (verde cheio) |

Usar uma porta abre **só ela**: na Máquinas, usar a da esquerda não abre o painel de baixo, e vice-versa.
As portas sem desenho (Spawn ↔ Quarto 2, Quarto 2 ↔ Enfermaria) trocam de sala na hora, como antes.

Os dois lados da Máquinas (esquerda e baixo) também fazem a animação, mesmo sendo saídas livres. Na prática o
jogador sempre está com a chave ali, porque sem ela não se entra na sala.

## O que alterar na main (2 arquivos)

| Arquivo | Alteração |
|---------|-----------|
| `src/portas.s` | `porta_tile` passa a olhar `porta_open` (grupos de porta abertos) em vez dos itens. Nova rotina `porta_anima` e a tabela `porta_uso` (as 4 portas). Some a coluna `porta_tab_sem` do patch 4. |
| `src/salas.s` | `check_doors` chama `jsr porta_anima` logo antes de trocar de sala (3 linhas). |

O `main.s` e o `Rooms.chr` não mudam. Não usa RAM nova além de 7 bytes na Zero Page.

## Como aplicar (Windows, cmd)

Troque `C:\caminho\AOC` pela pasta do AOC e `C:\caminho\patch5` pela pasta `portas_abrem_ao_usar` desta branch.
O patch 4 precisa estar aplicado (o `git status` deve mostrar `src/portas.s` e os outros arquivos do patch 4 modificados,
ou já commitados).

```
cd C:\caminho\AOC
git apply --ignore-whitespace --check C:\caminho\patch5\patches\5_portas_abrem_ao_usar.patch
git apply --ignore-whitespace C:\caminho\patch5\patches\5_portas_abrem_ao_usar.patch
make
```

Se o `--check` der `patch does not apply`, o patch 4 não está aplicado nessa pasta. Nesse caso, em vez dos dois patches
use o arquivo que junta os dois, sobre a main `25406bb`:

```
git apply --ignore-whitespace C:\caminho\patch5\patches\4_5_6_juntos_sobre_a_main.patch
copy /Y C:\caminho\patch5\..\chaves_nevoa_azul\arquivos_novos\Rooms.chr assets\Tiles\Rooms.chr
make
```

(o `Rooms.chr` é o mesmo do patch 4; a pasta `chaves_nevoa_azul` fica ao lado de `portas_abrem_ao_usar` nesta branch).

Para desfazer só o patch 5 antes de commitar (o patch 4 continua):

```
git apply --ignore-whitespace -R C:\caminho\patch5\patches\5_portas_abrem_ao_usar.patch
```

Para enviar ao grupo:

```
git add src
git commit -m "Portas comecam fechadas e abrem ao usar (animacao de abertura)"
git push
```

## O que foi testado e o que não foi

Testado **sem Mesen**: `ca65`/`ld65` de verdade e um simulador de NES em Python. A ROM `jogo_AOC_patch6.nes` é
idêntica, byte a byte, à gerada depois de aplicar os patches 4 e 5 na main (cópias com final de linha LF e CRLF), e
também à gerada pelo arquivo `4_5_6_juntos_sobre_a_main.patch`.

- **As 4 portas, com a chave:** começam fechadas; ao usar, o desenho vira aberto poucos quadros depois do aperto
  e a sala só troca depois de ~19 quadros com a porta aberta; na sala nova, a porta do outro lado está fechada.
- **Durante a animação** o personagem, o zumbi e todos os sprites ficam parados (conferi a OAM inteira).
- **Máquinas:** usar a porta da esquerda não abre o painel de baixo.
- **Sem a chave:** apertar DIREITA no Spawn por 40 quadros não entra e o desenho não muda.
- **Portas sem desenho** (Spawn → Quarto 2): trocam em 1 quadro, sem espera.
- **Partidas aleatórias:** 12 partidas de até 5.000 quadros jogam **igual** ao patch 4 (estado do jogo, sprites, paletas e
  nametable inteira) enquanto o jogador não pega a chave; a comparação para quando ela é pega, porque dali em diante as
  portas abrem de outro jeito de propósito. Outras 8 partidas de 5.000 quadros **com** a chave, passando pelas 4 salas
  (12 a 65 trocas de sala cada), nunca travaram, e fora da animação nunca havia porta aberta na tela.
- **Névoa, chaves e machado:** o roteiro do patch 4 foi repetido nesta ROM e passou sem erros.

**Não testado:** no Mesen e em console de verdade. Vale rodar e olhar as 4 portas.

## Interpretação

Entendi o pedido como: toda porta começa fechada e o jogador a vê abrir quando usa a chave. Se você queria que a
porta já aparecesse aberta depois de pegar a chave, é só dizer; a regra está toda em `porta_tile`.

## Ajustes

- Tempo da porta aberta: `PORTA_QUADROS` no topo de `portas.s` (60 quadros = 1 segundo; hoje 20).
- Porta nova com desenho: uma linha em `porta_tab_*` por tile e uma coluna em `porta_uso_*` (sala, botão, grupo, posição
  e tamanho em tiles). O `.assert` no fim da tabela avisa se alguma lista ficou com tamanho errado.

## Imagem

`imagens/portas_animacao.png`: cada porta antes de usar (fechada), usando (aberta) e na sala nova (fechada de novo).
