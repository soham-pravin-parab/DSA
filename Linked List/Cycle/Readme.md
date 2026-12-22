
# Linked List Cycle (Leetcode 144)
## Explaination
In this problem we are given the head of a Linked List we have to return true if there is a cycle or false if there isn't . A cycle exist if a node can be reached again by continuously following the next pointer for this we declare two pointers that is slow and fast the slow pointer moves by one node and the fast moves by two nodes if they both meet we return true.
## Intiution
## Algorithm
## Complexity 
Time complexity : O(n) 

Space complexity : O(1)

# Linked List Detect Cycle (Leetcode 142)
# Brute Force
## Explaination
In this problem we need to find and print the position of cycle. We declare two pointers slow and fast . Slow pointer advances one step and fast pointer advance two steps at a time as long as the fast and it's next aren't null If slow pointer meets the fast pointer then the cycle exist. 
## Intuition 
## Algorithm 
## Complexity 

# Optimised
## Explaination
The working of this code is same as the previous the optimisation made is that this code declares bool isCycle = false upfront and sets it properly on collision
## Intuition 
## Algorithm 
## Complexity 
Time complexity : O(N)

Space complexity : O(1)
