Concepts

* Recursion -  a method of solving a computational problem where the solution depends on solutions to smaller instances of the same problem. Recursion solves such recursive problems by using functions that call themselves from within their own code.

* Base condition - In a recursive function, the solution to the base case is provided and the solution of the bigger problem is expressed in terms of smaller problems. The role of the base condition is to stop a recursive function from executing endlessly – once a pre-specified base condition is met, the function knows it’s time to exit.

* Function Stack -  a call stack is a stack data structure that stores information about the active functions of a computer program that need to be called.

* Recursion Tree - Recursion tree method is used to solve recurrence relations. Generally, these recurrence relations follow the divide and conquer approach to solve a problem, for example T(n) = T(n-1) + T(n-2) + k, is a recurrence relation as problem size 'n' is dividing into problems of size n-1 and n-2. can be solved with recursion tree method.

## BackTracking - 


Backtracking can be thought of as a selective tree/graph traversal method. The tree is a way of representing some initial starting position (the parent node) and a final goal state (one of the leaves). Backtracking allows us to deal with situations in which a raw brute-force approach would explode into an impossible number of choices to consider. Backtracking is a sort of refined brute force. At each node, we eliminate choices that are obviously not possible and proceed to recursively check only those that have potential.

Initially, we start the backtracking from one possible option and if the problem is solved with that selected option then we return the solution else we backtrack and select another option from the remaining available options. There also might be a case where none of the options will give you the solution and hence we understand that backtracking won’t give any solution to that particular problem. We can also say that backtracking is a form of recursion. This is because the process of finding the solution from the various option available is repeated recursively until we don’t find the solution or we reach the final state. So we can conclude that backtracking at every step eliminates those choices that cannot give us the solution and proceeds to those choices that have the potential of taking us to the solution.

In recursion, the function calls itself until it reaches a base case. In backtracking, we use recursion to explore all the possibilities until we get the best result for the problem.

**The most important and starting point of backtracking problem is creating decision tree. For each value we create branches of possible solutions.**

#### Types

* Tail Recursion
The recursive call statement is last statement of the function.

* Head Recursion
The recursive call statement is first statement of the function.

* Tree Recursion

One function can lead to more than 1 recursion call.

* Multiple Recursion call

in 1 function call we have more than 1 recursion call. It results in exponential time complexity. If 2 recursion calls -> Math.pow(2, n)

* Nested Recursion

* Indirect Recursion

## Two ways of writing Recursive function.

* Parameterised

```java
// To avoid saving the sum in global variable during recursive function call.
// It can be passed as parameter.
int f(n, sum) 
```

* Functional

If we have to return the solution instead of just printing them.
```java
if (n == 0) {
    return 0;
}
f(n) = n + f(n - 1);
```

### Sub-sequences - Which follows an order of the parent array

Two types -

* contiguous - Sub-Array can only be contiguous 
* non contiguous 

For array [3,1,2]

[3], [2], [1], [3,1], [1,2] are contiguous sub-sequences

[3,2] is a non contiguous sub-sequence

[2,3] is not a valid sub-sequence as order has not been maintained

Q -> Print all sub-sequences

```java
public static void main(String[] args) {
	List<Integer> originalList = new ArrayList<>();
	originalList.add(3);
	originalList.add(1);
	originalList.add(2);
	printSubsequences(0, originalList, new ArrayList<>());
}

/**
 * All subsequences are like branching by either picking or not picking an item as we go 
 * 
 * @param start
 * @param originalList
 * @param tempList
 */
public static void printSubsequences(int start, List<Integer> originalList, List<Integer> tempList) {
	if (start >= originalList.size()) {
		System.out.println(tempList.toString());
		return;
	}
	// take or pick the particular index in the subsequence
	tempList.add(originalList.get(start));
	printSubsequences(start + 1, originalList, tempList);
	
	// don't take or pick the particular index in the subsequence
	tempList.remove(tempList.size() - 1);
	printSubsequences(start + 1, originalList, tempList);
}
```

Modified Question? - Print only 1 subsequence where sum is equal to k.

**Whenever we need just 1 answer we can modify base case to return the answer or true. We proceed if return is null or false.**


Modified Question? - Print count of subsequences where sum is equal to k.

**Whenever we need the count, just change the structure**
```java
static int function() {
  base case;
    return 1; -- If Condition Satisfies
  else
    return 0; -- If Condition is not Satisfied
  // for 2 branches 
  l = function();
  r = function();
  return l + r;
  
  // for multiple branches
  s = 0;
  for (i -> n) {
    s+= function();
  }
  return s;
}
```