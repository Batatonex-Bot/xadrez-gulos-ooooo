# Xadrez vs Stockfish

Tabuleiro web responsivo com peças arrastáveis, premoves e adversário Stockfish no navegador.

## Executar
Abra o site publicado ou sirva os arquivos por um servidor estático local. O projeto usa bibliotecas carregadas por CDN, então precisa de conexão com a internet.

## Recursos
- Tabuleiro visual com peças arrastáveis.
- Validação de lances, turnos, xeque, xeque-mate, empate e regras especiais com `chess.js`.
- Variante canibal: somente o rei pode capturar peças da própria cor. O lance continua proibido se deixar o próprio rei em xeque; capturar o rei aliado também não é permitido.
- Stockfish 19 Lite Single-threaded como adversário, executado no navegador via Web Worker e WebAssembly.
- Premove: durante o turno do Stockfish, arraste uma peça branca para preparar o próximo lance. O premove só é executado se continuar legal depois da resposta do motor.
- Nível de habilidade configurável de 0 a 20 (opção UCI Skill Level) e profundidade de busca ajustável.
- Nova partida, desfazer e inverter o tabuleiro.
- Animação discreta das peças e suporte a preferência por movimento reduzido.

## Observações
- Você joga de brancas e o Stockfish joga de pretas.
- O premove é uma jogada antecipada simples, sem previsão de respostas alternativas.
- O motor roda localmente no navegador; o desempenho depende do dispositivo.
- As dependências são carregadas por CDN, portanto a primeira inicialização depende da rede.
- O Stockfish é distribuído sob GPL-3.0; consulte os termos da distribuição do projeto original.

## Bibliotecas
- [chessboard-element](https://github.com/justinfagnani/chessboard-element) (MIT)
- [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause)
- [Stockfish.js](https://github.com/nmrugg/stockfish.js) (GPL-3.0)
