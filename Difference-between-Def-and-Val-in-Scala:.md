Difference between Def and Val in Scala:-
=========================================

There is a big difference between Def and val in scala. Actually functions in scala are first class citizen means they can be used any where in the program.

e.g:
1  Def func (a:Int,b:Int) = loop
2. val func(a:Int ,b:Int) = loop

while using val the right side of the assignment will be calculated immediately where as while using Def it will calculate only when the function will be called.
