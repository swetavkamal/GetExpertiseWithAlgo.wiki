# Learning Depth First search  

Code Location : 
https://github.com/swetavkamal/GetExpertiseWithAlgo/blob/master/DepthFirstSearchQ/MediumLC366# 


## Medium Level Questions 

LC - 366 
1. Given a binary tree, collect a tree's nodes as if you were doing this: Collect and remove all leaves, repeat until the tree is empty.
Example:

Input: [1,2,3,4,5]
  
          1
         / \
        2   3
       / \     
      4   5    

Output: [[4,5,3],[2],[1]]

## Running code 
    class Solution {
    List<List<Integer>> output= new ArrayList<List<Integer>>();
    public List<List<Integer>> findLeaves(TreeNode root) {

        if(root==null)
            return output;

        dfs(root);
        return output;
        
    }

    private int dfs(TreeNode root)
    {
        if(root==null)
            return -1;

        int ldepth=dfs(root.left);
        int rdepth=dfs(root.right);

        int level=  Math.max(ldepth,rdepth)+1;
        
        if (output.size() <= level)
            output.add(new ArrayList<>());
        output.get(level).add(root.val);
        return level;
      

       
    }
}
`



Explanation :
Leaves are those nodes of the Binary Tree which does not have right and left node. In this case, We will be using DFS. We will start the traversal from node 1 to it's left node 2 and then to 4 now the left node of 4 is null. So we will check the right node of 4 which is again null.

We have the base case where if node is null, then return "-1".
In this case, left(4)= -1 and right(-1) = -1
So we will return Math.max(left(4), right(4))+1 = 0
Make level =0 and add for at the 0 position of list. Similarly for node 5, You would have level = 0 . When you move up, left(2)=0 , right(2)=0 
So level(2) = Math.max(left(2),right(2))+1 = 1

Pictorial representation of the solution

![LeetCode366](https://user-images.githubusercontent.com/17762040/84956942-19d22c80-b0f2-11ea-84f8-59fa9bbd93a3.png)



