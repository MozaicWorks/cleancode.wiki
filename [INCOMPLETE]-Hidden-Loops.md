Sometimes, the loops are hidden in the code. Here's an example.

## TicTacToe example

Let's assume you need to compute the winner of a TicTacToe board. The board is 3x3, it contains x, 0 and empty spaces. The result can be one of: X wins, 0 wins, draw or game not finished.

The easiest way to implement the algorithm is through a series of _if_ statements

~~~~~
Result winner(Board board){
    if(board.anyLineFilledWith('x') || board.anyColumnFilledWith('x') || board.anyDiagonalFilledWith('x')) return Result.XWins;
    if(board.anyLineFilledWith('0') || board.anyColumnFilledWith('0') || board.anyDiagonalFilledWith('0')) return Result.0Wins;
    if(board.notFilledYet()) return Result.GameNotOverYet;
    return Result.Draw;
}
~~~~~

[Groovy](https://github.com/MozaicWorks/cleancode/blob/master/groovy/hidden-loops/ticTacToeWinner.groovy)

## Issues

This code has a few issues. 
First, there's code similarity. All statements have the following structure:

~~~~~
if(condition) return Result.[AResult]
~~~~~

This is a potential changeability risk. We can imagine a situation when a feature request will involve changing all similar if statements.

Second, there's a potential violation of Open Closed Principle. If we add a 3D board for example, we need to add a Board3D class but also add more if statements. But why should the winner() method depend on the board's topology?

## First step: removing similarity

A simple way to remove similarity exists: replace the conditions inside the _if(...)_ statements with rule classes applied on the board structure.

~~~~~
Result winner(Board board){
    if(xWinsRule.matchesFor(board)) return Result.XWins;
    if(0WinsRule.matchesFor(board)) return Result.0Wins;
    if(notGameOverRule.matchesFor(board)) return Result.GameNotOverYet;
    return Result.Draw;
}
~~~~~

## Second step: making the loop explicit

This hasn't completely solved the similarity, so we need a second step. We have a list of rules that apply on the same structure, with their corresponding result. A data structure can solve this:

~~~~~
Map<Rule, Result> rulesToResult = new HashMap<Rule, Result>();
rulesToResult.put(new XWinsRule(), result: Result.XWins);
rulesToResult.put(new OWinsRule(), result: Result.OWins);
rulesToResult.put(new NotOverGameRule(), result: Result.GameNotOverYet);
rulesToResult.put(new DefaultRule(), result: Result.Draw);
~~~~~

resulting in code like this:

~~~~~
Result winner(Board board, Map<Rule, Result> rulesToResult){
    for(Rule rule in rulesToResult.keys()){
        if(rule.applies(board) return rulesToResult[rule];
    }
}
~~~~~

The order of the rules is very important. It's very easy to mix it up, so make sure you test it thoroughly (you have unit tests, don't you?).

## Third step: Refactor _for_ statement

As we've seen in the Simple loops page, we can easily replace this _for_ loop with a functional construct:

~~~~~
Result winner(Board board, Map<Rule, Result> rulesToResult){
    Entry<Rule, Result> firstItemWhoseRuleMatches = rulesToResults.find{ ruleToResult->(ruleToResult.key.matchesFor(board)) }
    return firstItemWhoseRuleMatches.value
}
~~~~~

[Groovy](https://github.com/MozaicWorks/cleancode/blob/master/groovy/hidden-loops/ticTacToeWinner.groovy)

## (Optional) Fourth step: Make rules configurable

The rules can be now created in the entry point of the application and injected wherever they're needed. This allows a large amount of control on the behavior of the program. It allows turning from a TicTacToe implementation into a TicTacToe game engine with customizable rules.

The next step, if needed, is to extract the rules into a configuration file or a configuration DSL. It's not mandatory, but the refactoring has opened up this option.

## Conclusion

We removed similarity and the Open Closed Principle violation by exposing the hidden loop and refactoring it. The resulting code allows us to add a new board and/or adjust the rules without changing the _winner()_ method. We can throw almost any change or feature to this codebase; as long as the need to compute a winner exists, this  method can remain unchanged. One last thing to worry about when programming.