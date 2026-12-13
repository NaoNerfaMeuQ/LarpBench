# LarpBench

[English](README.md)

Menu F4 dentro do jogo para testes de desempenho padronizados: as mesmas 6 rotas, hora, clima e velocidade em qualquer máquina, para que os resultados possam ser comparados. Código-fonte: https://github.com/NaoNerfaMeuQ/larp-neo-xess-rtx3060/tree/main/bench (GPL-3.0-or-later).

## Instalar
Com o jogo fechado, copie a pasta `mods\` para dentro da pasta do Neo (ao lado de `bin\`). No jogo, F4 abre o menu. Feito para o jogo build 1.0.2.1.

- `mods\LarpBench.dll` - o mod
- `mods\LarpBench.ini` - hora, clima, velocidade e aquecimento
- `mods\routes\route-1..6.txt` - as rotas (texto simples: `t_ms x y z yaw pitch`)
- `bench-fps.ps1` - junta o relatório (`mods\bench\bench-*.txt`) com `logs\play.log` e mostra o FPS por cena

Uso: `powershell -ExecutionPolicy Bypass -File bench-fps.ps1 -Report mods\bench\bench-AAAAMMDD-HHMMSS.txt -Log logs\play.log`

O bench só mede; não altera gráficos nem memória.
