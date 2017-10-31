Case 1: 如果是含有next(parent)指针，相当于找两个链表的相交点
```ts
function FindIntersection(headA, headB) {
  var p = headA;
  var q = headB;
  var lenA = 0;
  var lenB = 0;
  
  while(p!=null) {
    p = p.next;
    lenA++;
  }

  while(q!=null) {
    q = q.next;
    lenB++;
  }

  if (lenA > lenB) {
    var counter = lenA - lenB;
    p = headA;
    while (counter > 0) {
      p = p.next;
      counter--;
    }
  }
  else {
    var counter = lenB - lenA;
    q = headB;
    while (counter > 0) {
      q = q.next;
      counter--;
    }    
  }

  while(p!=q) {
    p = p.next;
    q = q.next;
  }

  return p;
}
```

case 2: 先找到根节点，然后dfs
```ts
function findLowestAncestor(root, p, q) {
  if (root == null || root === p || root === q) {
    return root;
  }

  var left = findLowestAncestor(root.left, p, q);
  var right = findLowestAncestor(root.right, p, q);

  if (left && right) return root;
  if (right) return right;
  return left;
} 

```

case 3: Iterative

```ts
// Use HashMap to store (node, ancestor)
// level traverse to update the map, until find p and q
// Use set to find the common ancestor


    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if(root == null)return root;
        Map<TreeNode, TreeNode> map = new HashMap<TreeNode, TreeNode>();//<node, ancestor>
        Queue<TreeNode> queue = new LinkedList<TreeNode>();
        map.put(root, null);
        queue.offer(root);
        //find p & q (|| in not condition)
        while(!map.containsKey(p) || !map.containsKey(q)){
            TreeNode cur = queue.poll();
            if(cur.left != null){
                map.put(cur.left, cur);
                queue.offer(cur.left);
            }
            if(cur.right != null){
                map.put(cur.right, cur);
                queue.offer(cur.right);
            }
        }
        //find common ancestor by storing one node and its all ancestors in the set
        Set<TreeNode> set = new HashSet<TreeNode>();
        while(p != null){//add p and ancestors till root
            set.add(p);
            p = map.get(p);
        }
        while(!set.contains(q)){
            q = map.get(q);
        }
        return q;
    }
}
```