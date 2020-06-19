## Code Location 

   https://github.com/swetavkamal/GetExpertiseWithAlgo/blob/master/DepthFirstSearchQ/MediumLC1448

## Question :

Given a binary tree root, a node X in the tree is named good if in the path from root to X there are no nodes with a value greater than X.

Return the number of good nodes in the binary tree.

        3
       / \
      1   4
     /   / \
    3   1   5



Input: root = [3,1,4,3,null,1,5]
Output: 4
Explanation: Nodes in blue are good.
Root Node (3) is always a good node.
Node 4 -> (3,4) is the maximum value in the path starting from the root.
Node 5 -> (3,4,5) is the maximum value in the path
Node 3 -> (3,1,3) is the maximum value in the path.


## Explanation 

  We will start with the root node and pass to helper function (root and it's val as Max Value) : dfs(3, 3)
  If (root current val > max val) increase count by 1
and if its left node is not null  call it's left node . Only thing to check is, if it's left val is greater than current max then max current value as left value max
Similarly for the right Node ..

if root is null -- return 

fn(3, 3) 
fn(1,3) == root val is less than max so no increase in count
fn(3,3) == root val is greater than or equal to max so increase count by 1
fn(null, 3) == return 

then go to right child of 3 which is 4 
since root.val >max count so max count =4 and call
fn( 3, 4) == root val is less than max

Diagrammatic representation : 
![Pictorial representation of solution]
(![LeetCode1448](https://user-images.githubusercontent.com/17762040/85178694-0e5c3e00-b277-11ea-83af-d24dcd79908a.png))
