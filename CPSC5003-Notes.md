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

------------------------------------------------------------------------------------------------------------------------
WEEK 1, Wednesday, 8/16/17

BINARY SEARCH TREES 
- Preorder(C - print, L - recursively L, R - recursively R)
- Inorder(LCR)
- Postorder (LRC)
- root should defined in BST class and should be hidden(not accessible to public)
- stopping condition is when we hit null (if null, then stop, OR as long as it is not null, keep going)

PREORDER
public void preorder() {
   preorder(root); 
}

private void preorder(Node tree) {
   if (tree !=null) { 
      S.O.P(tree.value);
      preorder(tree.left);
      preorder(tree.right);
   }
}

INORDER 
public void inorder() {
   inorder(root); 
}

private void inorder(Node tree) {
   if (tree !=null) { 
      inorder(tree.left);
      S.O.P(tree.value);
      inorder(tree.right);
   }
}

FIND MIN (go all the way to the left)
int findMin(Node tree) {
   if (tree.left == null) 
      return tree.value;
   return findMin(tree.left);
}

REMOVAL
situations to consider
- remove from 1 element list
- remove end of list (leaf) 
- the middle of the list... for the think of! 

- 1) find node that you need to delete by searching the tree 
- 2) maintain a node of the one that needs to be deleted and the parent 
- 3) case where it has two children OR case where node has 0 or 1 child 
- Find min of R subtree OR max of L subtree, delete node and find pointer(s)

public class BST {
   private Node root; 
   public BST() {
      root = null; 
   } 

   public void remove(int val) {             //iteratively!!! 
      //search 
      if (root != null) {
         Node parent = null; 
         Node currNode = root; 
         boolean found = false; 
         
         while (currNode != null && !found) {   
            if (currNode.value = val)
                found = true; 
            else if (currNode.value < val)
               parent = delNode;
               delNode = parent.value < val ? delNode.right : delNode.left;
            else 

         } 
         if (found) { //delete
            //check two children
            if (delNode.left && delNode.right) {
               Node pre = getInOrderPred(delNode);
               
               if (pred != null) {
                  // swap value or nodes? 
                  delNode.value = pred.value;
                  delNode = pred; 
               }
            }       
            //no children
            if (!delNode.left && !delNode.right) { 
               if (parent.left == null)
                  parent.left = null; 
               else 
                  parent.right = null; 
            }
               
            //one child 
            else {
               if(delNode.left == null) {
                  if (parent.left == null) 
                     parent.left = delNode.right;
                  else
                     paret.right = delNode.right; 
               }
               else {
                  if (parent.left = null)
                     parent.left = delNode.left;
                  else
                     parent.right = delNode.right;
               }
            }  
         }
      }
      //have a reference to parent
      //two child case? one child? zero children? 
   }
}

FIND IN ORDER PREDECESSOR
private Node getInOrderPred(Node tree)  {
   Node  currentNode = tree; 
   if (currentNode != null) 
      while (currentNode.right ! = null) 
         currentNode = currentNode.right; 
      return currentNode; 
   }
   return null;
} 

--------------------------------------------------------------------------------------------------------------------------
WEEK 2, Wednesday, 8/22/17
 

**MIDTERM OUTLINE**
- write a recursive algorithm, recursive tracing, big o like the quiz 3, short and sweet figure out T(n), BST - do a modification on the search/insert/or known function(given some parameters), what would the tree look like after insert/remove and traversal, expression BST question (similar to practice midterm)


HEAPS: (basic heap functionality) 
- Think of a printer queue with FIFO priority, but think about emergency room or VIP pass
- priority queue as an ADT
   - operations: insert, delete min/ delete max, find min


-Heap: 
   1. data structure for priority queues (focus of today) 
   2. memory space for dynamic allocation 
- A heap is like a Binary tree that is: complete and has heaping ordering 
- Complete: going top to bottom, and left to right
- min and max heaps 
- can be represented in an array
- A complete binary tree of height h, has between 2^(h-1) and (2^h)-1 nodes. 
- The height of a complete binary tree can be found by going all the way left (found in logn) 


- children of ith node are at: 
   - myArray[2*i+1]
   - myArray[2*i+2]
   - children are always one apart in a complete tree 


- parent of ith node is at: 
   - myArray[(i-1) / 2]
   - use integer division!


- minHeap algorithm
   - put value at end of array
   - compare with parents
   - compare with its parents 
   - if smaller, swap with parent
   - repeat until value is larger than parent 


- findMin
   - if minHeap, return array[0] 
   - O(1)


- Delete 
   - when you are deleting, you remove the min first in a minHeap, but the next item may not be the min 
   - move last item in array to front (replace min) 
   - percolate item down, and if larger, swap with SMALLEST child
   - repeat until item is smaller than both its children 


- complexity (worst case): 
   - insert: logn
   - findMin: logn
   - deleteMin: logn


Looking at the code... 

public class binaryMinHeap {

   private int[] data;  
   private int heapSize; 

//these methods should be indented once... 
//with array implementation, think about what if the array is full! 
public BinaryMinHeap(int size) {
   // create new array
   // set heapSize (we need to increment heapSize when insert and decrement with remove with array implementation) 
}

public int getMin() {
   // data at index zero 
}
 
public void removeMin() {
   // get last value in heap, copy value to index zero 
   // decrease heap size
   // (suggestion is to make a recursive helper function that allows you to get the move val to right place)
}

public boolean isEmpty() {
   // if heapSize == zero (we need to increment heapSize when insert and decrement with remove) 
}

public String toString() {
}

public void insert(int x) {
   // add to end of array
   // increase heap size
   // check with parent 
   // (suggestion is to make a recursive helper function that allows you to get the inserted val in right place)
}

//Make these private functions below! 
private getLeftChildIndex() {
   //look at array implementation slide! 
} 

private getRightChildIndex() {
   //look at array implementation slide! 
} 

private getParentIndex() {
   //look at array implementation slide! 
} 
} 

--------------------------------------------------------------------------------------------------------------------------
WEEK 3, Wednesday, 8/30/17 

HUFFMAN TREES

1) know the frequency for each character
2) construct a left node for every character that occurs at least once 
3) 
4) 

- priority queue order by frequency 
- min heap pp

class Node {
   Node left; 
   Node right; 
   char letter; 
   int frequency; 
} 

--------------------------------------------------------------------------------------------------------------------------
WEEK 4, Monday, 9/5/17 

- decipher the sorting codes (see which sort method and decipher what is happening in code) 
- merge sort , recursive break it down until it is a bunch of 1 item arrays, then sort the little arrays
- heap sort, 1) heapify O(n), 2) remove root until sorted 
- heapify : find the last parents, swap with largest child 
- recurrence relation is writing something in T(n) form 






