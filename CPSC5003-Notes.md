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
- Examples: 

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


Binary Search 
- the array must be ordered, 
- example of iterative binary search solution below (recursive version for hw):

int binarySearch(int[] arr, int key) {
   int low = 0; 
   int high = arr.length -1; 
   int middle;

   while(low <= high) {
      middle = (low + high) / 2; 
      if (arr [mid] == key)
         return mid;
      else if (arr[mid] < key)
         low = mid +1;
      else 
         high = mid-1;
   }
   return -1; 
}

-----------------------------------------------------------------------------------------------------------------------
WEEK 1, Tuesday, 8/15/17

Linked lists 
- Nodes can be singly linked or doubly linked
- In addition, each node can point to two nodes for a binary search tree 
- If the node is not pointing to anything, then it is pointing to null 
- the "head" in a linked list is called the "root" in a BST

BST and recursion 
public class Node {
   private int value; 
   private Node left; 
   private Node right; 

   public Node(int value) {
      this.value = value; 
      left = null; 
      right = null;
   } 
} 

-- different class--

public class BST {
   private Node root; 

   public BST() {
      root = null; 
   }

   public boolean search(int x) {
      search(x, root); 
   } 

   public boolean search(int x, Node tree) {
      if (tree == null)
         return false; //it is not in the tree or the tree is empty
      else if (tree.value == x) 
         return true; 
      else if (tree.value > x) 
         return search (x, tree.left); 
      else            //tree.value < x
         return search(x, tree.right);
   }

}

traversal (3 types)
- pre order- CLR
- post order- LCR
- in order- LRC 
- 
- 

