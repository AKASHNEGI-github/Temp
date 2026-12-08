# Binary Tree 

- Method-1: Create Binary Tree without Recursion & given Root
```c++
#include <bits/stdc++.h>
using namespace std;

class  TreeNode
{
    public:
        int val;
        TreeNode* left;
        TreeNode* right;

    TreeNode(int val)
    {
        this->val = val;
        this->left = NULL;
        this->right = NULL;
    }

};

TreeNode* createBinaryTree() 
{
    int num;
    cout << "Enter value root: ";
    cin >> num;
    
    if(num == -1)
    {
        return NULL;
    }

    TreeNode* root = new TreeNode(num);
    queue<TreeNode*> q;
    q.push(root);
    
    while(!q.empty())
    {
        TreeNode* node = q.front();
        q.pop();
        if(node->val != -1)
        {
            int left;
            cout << "Enter value for left of " << node->val << " : ";
            cin >> left;
            node->left = new TreeNode(left);
            q.push(node->left);
            
            int right;
            cout << "Enter value for right of " << node->val << " : ";
            cin >> right;
            node->right = new TreeNode(right);
            q.push(node->right);
        }
    }
    return root;
}

int main()
{
    TreeNode* root = createBinaryTree(); // Method-1: Binary Tree without Recursion & given root
    return 0;
}
```

- Method-2: Create Binary Tree using Recursion
```c++
#include <bits/stdc++.h>
using namespace std;

class  TreeNode
{
    public:
        int val;
        TreeNode* left;
        TreeNode* right;

    TreeNode(int val)
    {
        this->val = val;
        this->left = NULL;
        this->right = NULL;
    }

};

TreeNode* createBinaryTreeRecursive() 
{
    int num;
    cin >> num;
    
    if(num == -1)
    {
        return NULL;
    }

    TreeNode* node = new TreeNode(num);
    cout << "Enter value for left of " << node->val << " : ";
    node->left = createBinaryTreeRecursive();
    cout << "Enter value for right of " << node->val << " : ";
    node->right = createBinaryTreeRecursive();
    return node;
}

int main()
{
    cout << "Enter value for root : ";
    TreeNode* root = createBinaryTreeRecursive(); // Method-2: Binary Tree using Recursion
    return 0;
}
```

- Method-3: Create Binary Tree using Array, without Recursion
```c++
#include <bits/stdc++.h>
using namespace std;

class  TreeNode
{
    public:
        int val;
        TreeNode* left;
        TreeNode* right;

    TreeNode(int val)
    {
        this->val = val;
        this->left = NULL;
        this->right = NULL;
    }

};

TreeNode* createBinaryTree(vector<int>& nums)
{
    if(nums.size() == 0 || nums[0] == -1)
    {
        return NULL;
    }
    TreeNode* root = new TreeNode(nums[0]);
    queue<TreeNode*> q;
    q.push(root);
    int i = 1;
    while(!q.empty() && i < nums.size())
    {
        TreeNode* curr = q.front();
        q.pop();
        // Left child
        if(i < nums.size() && nums[i] != -1)
        {
            root->left = new TreeNode(nums[i]);
            q.push(curr->left);
        }
        i++;
        // Left child
        if(i < nums.size() && nums[i] != -1)
        {
            root->right = new TreeNode(nums[i]);
            q.push(curr->right);
        }
        i++;
    }
    return root;
}

int main()
{
    vector<int> nums = {1,2,3,4,5,6,7};
    TreeNode* root1 = createBinaryTree(nums);
    return 0;
}
```

- Method-4: Create Binary Tree using Array, with Recursion
```c++
#include <bits/stdc++.h>
using namespace std;

class  TreeNode
{
    public:
        int val;
        TreeNode* left;
        TreeNode* right;

    TreeNode(int val)
    {
        this->val = val;
        this->left = NULL;
        this->right = NULL;
    }

};

TreeNode* createBinaryTree(vector<int>& nums, int i)
{
    if(i >= nums.size() || nums[i] == -1)
    {
        return NULL;
    }
    TreeNode* node = new TreeNode(nums[i]);
    node->left = createBinaryTree(nums, 2*i + 1);
    node->right = createBinaryTree(nums, 2*i + 2);
    return node;
}

int main()
{
    vector<int> nums = {1,2,3,4,5,6,7};
    TreeNode* root2 = createBinaryTree(nums, 0);
    return 0;
}
```
