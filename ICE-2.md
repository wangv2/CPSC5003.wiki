**QUESTIONS**

1. What is Big-O of the following functions?


a)  int countOnes (int[] list) {
       int total = 0;
       for (int element : list) {
          if (element == 1)
             total += 1
       }
       return total
   }


b)  void functionOne (int n, int m) {
       for(int i = 0; i <= n; i++) {
          System.out.println(i);
       }
       for(int j = 0; j <= m; j++) { 
          System.out.println(j);
       }
    }


What is the Big-O of binary search? Explain why? Is this the case for both the iterative and recursive solution?


**MY ANSWERS**

1a)  

int total = 0 --> 1

for loop --> n

1 + n 

= O(n)



1b) 

for loop --> n 

for loop -->  m 

Depends if n or if m is bigger. If m > n then O(m). If n > m then O(n). 

If we don't know then O(m+n)



2) 

O(log^n)

The binary search algorithm halves the size of the array during each iteration, until there is an array of 1 element.  This pattern follows a logarithmic curve where the array size gets closer and closer to 1, until the search value is found or not.  This is the case for the iterative and recursive solution.

