# Detect Cycle 
# Brute force 
## Explanation 
In this problem we need to find and print the position of cycle. We declare two pointers slow and fast . Slow pointer advances one step and fast pointer advance two steps at a time as long as the fast and it's next aren't null If slow pointer meets the fast pointer then the cycle exist.
## Intuition 
## Algorithm 
## Complexity 
# ______________________
# Optimised 
## Explanation 
The working of this code is same as the previous the optimisation made is that this code declares bool isCycle = false upfront and sets it properly on collision
## Intuition 
## Algorithm 
## Complexity 
Time complexity : O(N)

Space complexity : O(1)
