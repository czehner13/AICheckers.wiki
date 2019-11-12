Welcome to the AICheckers wiki!

## - Structure
***
Separate files out on functionality, template, and main?

### <p>Sample Functions:</p>
***
`MinMax(node, depth, maximizingPlayer){
 if depth = 0 or node.child = NULL{
  return Heuristic;
 }
 if maxmizingPlayer{
  bestValue = -999;
  for each node.child{
   value = MinMax(child,depth-1,false);
   bestValue = max(bestValue, value);
  }
   return bestValue;
 } else {
  bestValue = 999;
  for each node.child{
    MinMax(child, depth-1, true);
    bestValue = min(bestValue, value);
  }
 return bestValue;
 }
}`

`
AlphaBetaPrune(node, depth, a, b, maximizingPlayer){
 if depth = 0 or node.child = NULL{
  return Heuristic;
 }
 if maxmizingPlayer{
  for each node.child{
   a = max(a, AlphaBetaPrune(child, depth-1, a, b, False));
   if a>=b { break; }
  }
  return a;
 } else {
  for each node.child{
    b = min(b, AlphaBetaPrune(child, depth-1, a, b, True));
    if a>=b { break; }
  }
 return b;
 }
}
`

## - Display - ??
*** Text? Can we find a sample gui from somewhere?

## - 