Sometimes, the loops are hidden in the code. Here's an example.

## TicTacToe example

Let's assume you need to compute the winner of a TicTacToe board. The board is 3x3, it contains x, 0 and empty spaces. The result can be one of: X wins, 0 wins, draw or game not finished.

The easiest way to implement the algorithm is through a series of _if_ statements

~~~~~
Result winner(Board board){
    if(board.notFilledYet) return Result.GameNotOverYet;
    if(board.anyLineFilledWith('x') || board.anyColumnFilledWith('x') || board.anyDiagonalFilledWith('x')) return Result.XWins;
    if(board.anyLineFilledWith('0') || board.anyColumnFilledWith('0') || board.anyDiagonalFilledWith('0')) return Result.0Wins;
    return Result.Draw;
}
~~~~~

[TODO]