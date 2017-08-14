Week 1 Monday, 8/14/17
Intro and Review 
- ADTs: List, classes, Linked lists 
- simple types: primitive
- structured types(like containers): arrays, class objects, structs
- class is the blueprint to instances of objects, should have one purpose(single responsibility)


Recursion 
- If you are calling a version of yourself, it is recursive 
- large problem broken down into smaller identical problems
- 2 requirements: need a base case(stopping case), recursive step(a reducible step, calling yourself) 
- 
//exponent recursive 
int exp(int x, int n) {
   if (n == 0)
      return 1; 
   else {
      return x * exp(x, n-1);
   } 
}

//fibonacci
int fib(int n) {
   if (n == 0)
      return 0;
   else if(n == 1)
      return 1; 
   else
      return fib(n-1) + fib(n-2);
}

