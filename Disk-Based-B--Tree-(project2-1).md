# **MileStone 1**

>## **1. Possible call path of the insert/delete oerpation**

* ## Insert

&nbsp; main 함수에서 insert 호출 과정

```c
        case 'i':
            scanf("%d", &input);
            root = insert(root, input, input);
            print_tree(root);
            break;
```

&nbsp; bpt.c로 넘어와 insert 함수 호출 

```c
node * insert( node * root, int key, int value )
```

<br><br>
**B+ Tree의 insert에서는 총 4가지 경우로 나누어 집니다.**
<br><br>

&nbsp;1) insert 하려는 key가 존재하는 경우

```c
    if (find(root, key, false) != NULL)
        return root;
```

&nbsp;find 함수를 호출하여 Tree에 insert 하려는 key와 동일한 key가 존재하는 지 확인하고 존재한다면, root를 return합니다.

```c
    pointer = make_record(value);
```
&nbsp;만약 존재하지 않는다면, make_record 함수를 통해 value를 갖는 record를 만들어줍니다. 
<br><br>

&nbsp;2) 아직 Tree가 존재하지 않는 경우

```c
    if (root == NULL) 
        return start_new_tree(key, pointer);
```
&nbsp;tree가 비어있는 경우 start_new_tree함수를 통해 새로운 tree를 만들어줍니다.

```c
 leaf = find_leaf(root, key, false);
```
&nbsp;만약 tree가 이미 존재하는 경우는 find_leaf 함수를 통해 key가 insert될 leaf 노드를 찾습니다. <br><br>

&nbsp;3) leaf 노드에 key가 들어갈 자리가 있는 경우

```c
    if (leaf->num_keys < order - 1) {
        leaf = insert_into_leaf(leaf, key, pointer);
        return root;
    }
```
&nbsp;leaf 노드에 order-1 보다 적게 key들이 존재할 경우, insert_into_leaf 함수를 호출하여 key와 record를 insert하고 root를 return 합니다. <br><br>


&nbsp;4) leaf 노드에 key가 들어갈 자리가 없는 경우

```c
return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```
&nbsp;leaf 노드에 order-1 만큼 key들이 존재할 경우,  insert_into_leaf_after_splitting 함수를 통해 split을 한 후에 key를 insert합니다.
<br><br><br>


* ## Delete

&nbsp; main 함수에서 delete 호출 과정

```c
        case 'd':
            scanf("%d", &input);
            root = delete(root, input);
            print_tree(root);
            break;
```

&nbsp; bpt.c로 넘어와 insert 함수 호출 

```c
node * delete(node * root, int key)
```

&nbsp; delete 함수에서 먼저 delete 하려는 record와 leaf 노드를 찾습니다.

```c
    key_record = find(root, key, false);
    key_leaf = find_leaf(root, key, false);
```

&nbsp; 만약 record나 leaf 노드 중 하나라도 NULL이라면 root를 return하고 끝냅니다.

```c
    if (key_record != NULL && key_leaf != NULL) {
        root = delete_entry(root, key_leaf, key, key_record);
        free(key_record);
    }
    return root;
```

<br><br>
**하지만 둘 다 NULL이 아니라면, delete_entry 함수를 호출하여 3가지 경우로 나뉘어 delete를 진행하게 됩니다.**
<br><br>

&nbsp;1) root에서 delete가 발생한 경우

```c
    if (n == root) 
        return adjust_root(root);
```

&nbsp;delete할 노드가 root이면, adust_root 함수를 호출합니다. adjust_root 함수는 3가지로 나누어 작동합니다. 첫번째로 root가 비어있지 않다면 바로 return합니다. 두번째로 root가 비어있고 leaf 노드도 비어있다면 tree가 존재하지 않기 때문에 root를 free해주고 NULL을 return합니다. 마지막으로 root가 비어있고 leaf 노드가 존재한다면 root를 free해주고 첫번째 자식을 새로운 root로 return합니다.

<br><br>
&nbsp;**root가 아닌 노드에서 delete가 일어날 경우, 삭제 후 노드가 유지될 수 있는 최소 key 개수를 min_keys로 설정합니다.**
<br><br>

&nbsp;2) delete 이후, 노드가 가진 key의 개수가 min_keys보다 많을 경우

```c
    if (n->num_keys >= min_keys)
        return root;
```

&nbsp;root를 return합니다.
<br><br>

&nbsp;3) delete 이후, 노드가 가진 key의 개수가 min_keys보다 적을 경우

```c
    /* Coalescence. */

    if (neighbor->num_keys + n->num_keys < capacity)
        return coalesce_nodes(root, n, neighbor, neighbor_index, k_prime);

    /* Redistribution. */

    else
        return redistribute_nodes(root, n, neighbor, neighbor_index, k_prime_index, k_prime);
```

&nbsp;이웃된 노드와 merge를 할 수 있다면, coalesce_nodes 함수를 통해 이웃된 노드와 merge를 합니다. 하지만 merge가 불가능한 경우는 redistribution_nodes 함수를 호출하여 다시 indexing을 해줍니다.
<br><br><br><br><br>


>## **2. Detail flow of the structure modification (split,merge)**

* ## Split

&nbsp; insert 시, leaf노드에 key가 들어갈 자리가 없는 경우 split가 처음으로 발생합니다.

```c
    return insert_into_leaf_after_splitting(root, leaf, key, pointer);
```

&nbsp; insert_into_leaf_after_splitting 함수에서 split이 진행되며, split으로 인해 상위 노드에 key를 insert하는 과정이 필요하게 되었고, insert_into_parent 함수를 통해 수행됩니다.

```c
node * insert_into_parent(node * root, node * left, int key, node * right)
```
<br><br>


&nbsp;**insert_into_parent 함수는 총 3가지 경우로 나뉘어 수행됩니다.**
<br><br>

&nbsp;1) root를 split하는 경우

```c
    if (parent == NULL)
        return insert_into_new_root(left, key, right);
```

split을 해야하는 노드가 root인 경우, insert_into_new_root 함수를 통해 split된 두 개의 노드를 child로 갖는 새로운 root 노드를 return 합니다.
<br><br>

&nbsp;**root가 아닌 노드에서 split이 일어날 경우**
<br><br>

&nbsp;2) split 없이 insert하는 경우

```c
    if (parent->num_keys < order - 1)
        return insert_into_node(root, parent, left_index, key, right);
```

&nbsp;parent의 key개수가 order-1보다 작은 경우에 parent에 자리가 남아있어 insert_into_node 함수를 통해 insert를 수행합니다.
<br><br>

&nbsp;3) split 후에 insert하는 경우

```c
    return insert_into_node_after_splitting(root, parent, left_index, key, right);
```

&nbsp;parent의 key개수가 order-1보다 큰 경우이기에 parent에 남는 자리가 없어 insert_into_node_after_splitting 함수를 통해 split 후에 insert를 수행합니다.
<br><br><br>


* ## Merge

&nbsp; delete 시, 이웃된 node와 merge가 가능할 때 coalesce_nodes 함수를 통해 발생합니다.

```c
    /* Coalescence. */

    if (neighbor->num_keys + n->num_keys < capacity)
        return coalesce_nodes(root, n, neighbor, neighbor_index, k_prime);
```

&nbsp; coalesce_nodes 함수에서는 merge가 2가지 경우로 진행됩니다.
<br><br>

&nbsp;1) leaf node가 아닐경우

```c
    /* Case:  nonleaf node.
     * Append k_prime and the following pointer.
     * Append all pointers and keys from the neighbor.
     */

    if (!n->is_leaf) 
```
<br>

&nbsp;2) leaf node일 경우
```c
/* In a leaf, append the keys and pointers of
     * n to the neighbor.
     * Set the neighbor's last pointer to point to
     * what had been n's right neighbor.
     */

    else 
```
<br><br><br><br>


>## **3. (Naïve) designs or required changes for building on-disk b+tree**

* ### Implement 4 commands

&nbsp;1) int open_table (char *pathname);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
data file이 존재한다면, pathname을 이용하여 data file을 open할 것입니다. 만약 data file 존재하지 않는다면, data file을 생성할 것입니다. 만약 open에 성공한다면 unique table id를 return 해주고, 실패했다면 음수를 return 해줍니다. 

&nbsp;2) int db_insert (int64_t key, char * value);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
해당 key와 value를 tree의 정확한 위치에 insert해줍니다. 성공했다면 0을 return하고, 실패했다면 0이 아닌 수를 return 해줍니다.

&nbsp;3) int db_find (int64_t key, char * ret_val);<br>&nbsp;&nbsp;&nbsp;&nbsp;
tree에서 해당 record를 찾아 0을 return 해줍니다. 실패시 0이 아닌 수를 return 해줍니다. 

&nbsp;4) int db_delete (int64_t key);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
tree에서 해당 key를 찾아 delete 해줍니다. 성공했다면 0을 return하고, 실패했다면 0이 아닌 수를 return 해줍니다.
<br><br><br>


* ### 4 type of page

&nbsp;1) Header page
<br>&nbsp;&nbsp;&nbsp;&nbsp;
data file의 첫번째 page로 metadata를 포함하고 있습니다. free page number, root page number, number of pages를 포함하고 있습니다.

&nbsp;2) Free page
<br>&nbsp;&nbsp;&nbsp;&nbsp;
비어있는 page로 free page list로 관리되며 next free page number를 포함하고 있습니다.

&nbsp;3) Leaf page
<br>&nbsp;&nbsp;&nbsp;&nbsp;
record를 포함하고 있는 page로 page header, right sibling page number를 포함하고 있습니다.

&nbsp;4) Internal page
<br>&nbsp;&nbsp;&nbsp;&nbsp;
leaf page와 유사하지만 record를 포함하지 않고, leaf나 다른 internal page의 number를 포함하고 있습니다. 
<br><br><br>


* ### File manager API

&nbsp;1) pagenum_t file_alloc_page();
<br>&nbsp;&nbsp;&nbsp;&nbsp;
header page에서 free page number를 이용하여 새로운 page를 할당합니다. 그 후에 header page의 number of page를 1 늘려줍니다.

&nbsp;2) void file_free_page(pagenum_t pagenum);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
header page의 number of page를 1 줄여주고, pagenum에 해당하는 page를 free page list에 추가시켜줍니다.

&nbsp;3) void file_read_page(pagenum_t pagenum, page_t* dest);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
pagenum에 해당하는 page를 일시적으로 memory상에 올립니다. 이 때 해당 page는 dest에 저장시킵니다.

&nbsp;4) void file_write_page(pagenum_t pagenum, const page_t* src);
<br>&nbsp;&nbsp;&nbsp;&nbsp;
file_read_page 함수를 통해 page를 memory상에 올리고 insert,delete 등의 operation 수행으로 page 내부가 변했을 경우에 disk에도 반영을 하기 위해 쓰이는 함수입니다.
<br><br><br>


* ### Delayed merge

&nbsp;원래 있는 B+ tree의 split과 merge를 사용하게 되면 성능저하가 발생할 수 있습니다. 이를 해결하기 위해 page 안의 모든 key가 delete될 때까지 merge를 하지 않는 delayed merge를 사용해야 합니다.
