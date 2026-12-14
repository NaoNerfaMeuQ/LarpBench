# LarpBench

[English](README.md)

Menu F4 dentro do jogo para testes de desempenho padronizados: as mesmas 6 rotas, hora, clima e velocidade em qualquer máquina, para que os resultados possam ser comparados. Código-fonte: https://github.com/NaoNerfaMeuQ/larp-neo-xess-rtx3060/tree/main/bench (GPL-3.0-or-later).

## Instalar
Com o jogo fechado, copie a pasta `mods\` para dentro da pasta do Neo (ao lado de `bin\`). No jogo, F4 abre o menu. Feito para o jogo build 1.0.2.1.

- `mods\LarpBench.dll` - o mod
- `mods\LarpBench.ini` - hora, clima, velocidade (25-300%), aquecimento e repetições (1-10)
- `mods\routes\route-1..6.txt` - as rotas (texto simples: `t_ms x y z yaw pitch`)
- `bench-fps.ps1` - junta o relatório (`mods\bench\bench-*.txt`) com o log do Neo e mostra o FPS por cena (funciona com e sem geração de quadros) e, com repetições, a média e a variação por rota

Uso: `powershell -ExecutionPolicy Bypass -File bench-fps.ps1 -Report mods\bench\bench-AAAAMMDD-HHMMSS.txt` (lê `logs\play.log` e `logs\play.log.err`; ou passe `-Log <arquivo>`).

Menu F4: *Route speed* vai de 25% a 300% (acima de 100% a rodada é mais curta, mas carrega mais o streaming; compare só rodadas com a mesma velocidade). *Repeats* roda o conjunto de rotas de 1 a 10 vezes seguidas; o relatório lista cada rodada, e uma variação grande entre rodadas da mesma rota indica que não são comparáveis. O log guarda médias de 5 s, então o script mostra a pior janela de 5 s, não um 1% low por quadro.

O bench só mede; não altera gráficos nem memória.
