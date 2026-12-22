# Tabuleiro de Xadrez

Demonstração inicial usando [chessboard-element](https://www.npmjs.com/package/chessboard-element), um Web Component que renderiza um tabuleiro de xadrez.

## Executar

Abra `index.html` em um servidor estático local ou publique o repositório em uma hospedagem estática. O componente é carregado pelo CDN do unpkg.

## Recursos incluídos

- Posição inicial com as 32 peças.
- Movimentação visual por arraste (`draggable-pieces`).
- Botão para voltar à posição inicial.
- Botão para inverter a orientação.
- Botão para limpar o tabuleiro.
- Layout responsivo e tema escuro ao redor do tabuleiro.

## Limitação importante

O `chessboard-element` cuida da apresentação e interação visual do tabuleiro. Ele **não** valida movimentos legais, turnos, xeque, xeque-mate ou regras especiais. Para isso, integre uma biblioteca de regras como `chess.js` ou um motor de xadrez.

## Licença

O `chessboard-element` é distribuído sob licença MIT. Consulte a licença e os detalhes no [repositório original](https://github.com/justinfagnani/chessboard-element).
