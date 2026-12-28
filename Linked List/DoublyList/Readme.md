
# Pop front
## Explaination
This code removes and deletes the front node if the list isn't valid.
## Intuition
## Algorithm 
## Complexity
# Push back
## Explanation 
This code allocates a new node with data set to val , next and previous implicitly Null if head is null sets head = tail = newNode making it the only node. if the head doesn't equal to null then it links new node backward to current tail links current tail forward to new node updates tail to the new end .
## Intuition 
## Algorithm 
## Complexity 
# Push front 
## Explanation 
For non-empty lists, push_front links the new node: newNode->next = head, then head->prev = newNode, and updates head = newNode to shift the start. This preserves the doubly linked property, allowing reverse traversal if implemented.
## Intuition 
## Algorithm 
## Complexity 
