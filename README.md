# LarpBench (so o mod)

Menu F4 dentro do jogo para benchmark neutro (6 rotas). Esta pasta so tem o mod pronto; o codigo-fonte esta em
https://github.com/NaoNerfaMeuQ/larp-neo-xess-rtx3060/tree/main/bench (GPL-3.0-or-later).

## Instalar
Com o jogo fechado, copie a pasta `mods\` para dentro da pasta do Neo (ao lado de `bin\`). No jogo, F4 abre o menu.

- `mods\LarpBench.dll` - o mod (jogo build 1.0.2.1)
- `mods\LarpBench.ini` - hora, clima, velocidade e aquecimento
- `mods\route-1..6.txt` - rotas
- `bench-fps.ps1` - junta o relatorio (`mods\bench\bench-*.txt`) com `logs\play.log` e mostra o FPS por cena

Uso: `powershell -ExecutionPolicy Bypass -File bench-fps.ps1 -Report mods\bench\bench-AAAAMMDD-HHMMSS.txt -Log logs\play.log`

O bench so mede; nao altera graficos nem memoria. Registre sempre undervolt, limite de energia e modo de energia ao comparar rodadas.
