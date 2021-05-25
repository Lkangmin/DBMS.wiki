# **MileStone 2**

>## **1. File.h (page 구조체)**

* ##  Record

```c
typedef struct{
	int64_t key;
	char value[120];
}Record;
```
<br>

* ##  Entry (internal node의 entry)

```c
typedef struct{
	int64_t key;
	pagenum_t page_offset;
}Entry;
```

<br>

* ##  Header Page 

```c
typedef struct {
	pagenum_t free_page_num;
	pagenum_t root_page_num;
	pagenum_t page_num;
	char reserved[4072];
}HeaderPage;
```
<br>

* ##  Free Page

```c
typedef struct {
	pagenum_t next_free_page_num;
	char notused[4088];
} FreePage;
```

<br>

* ##  Internal or Leaf page

```c
typedef struct {

	pagenum_t parent_page_num;
	int is_leaf;
	int key_num;
	char reserved[104];		

	union{
		pagenum_t right_sibling_page_num;
		pagenum_t left_most_num;
	};

	union{		
		Record record[31];
		Entry entry[248];
	};
}page_t;

```

page_t의 경우 leaf page와 internal page가 공유하는 변수가 있기에 union을 이용하여 하나의 구조체로 묶었습니다. 모든 구조체들은 project2 명세에 있는 그대로 구현하였습니다.

<br><br>


>## **2. File.c  (File Manager API)**

* ##  file_alloc_page
```c
pagenum_t file_alloc_page(){
	HeaderPage headerpage;
	FreePage freepage;
	pagenum_t pagenum;

	file_read_page(0,(page_t*)head_page_p);
	pagenum = head_page_p->free_page_num;
	if(pagenum != 0){
		file_read_page(pagenum,(page_t*)(&freepage));
		head_page_p->free_page_num = freepage.next_free_page_num;
		file_write_page(0,(page_t*)head_page_p);
	}
	else
	{
		pagenum = head_page_p->page_num;
		head_page_p->page_num++;
		file_write_page(0,(page_t*)head_page_p);
	}
	return pagenum;
}
```

기본적으로 header page에서 free page number를 통해 새로운 page를 할당해주는 함수입니다. free page 
number가 0이거나 0이 아닌 두가지 경우로 나뉘어 작동합니다. 먼저 free page number 0인 경우 free page가 없기 때문에 마지막 page 다음 번호에 새로운 page를 만들어 return 하였습니다. 그리고 free page number가 0이 아닌 경우에는 가용할 수 있는 free page가 있기 때문에 현재 head page가 가르치고 있는 free page의 page number를 연결을 끊고 return 해줍니다.

<br>

* ##  file_free_page
```c
void file_free_page(pagenum_t pagenum){
	FreePage new_free;
	pagenum_t next_free_num;

	file_read_page(0,(page_t*)head_page_p);
	next_free_num = head_page_p->free_page_num;
	head_page_p->free_page_num=pagenum;
	file_write_page(0,(page_t*)head_page_p);

	new_free.next_free_page_num = next_free_num;
	file_write_page(pagenum,(page_t*)(&new_free));
}
```
받은 page number에 해당하는 page를 free page list에 추가시켜주는 함수입니다. 받은 page number를 header page가 가르키는 free page number에 넣고, 기존에 있던 free page number는 방금 넣어진 free page number의 next free page number에 넣어주어 free page list를 관리합니다.

<br>

* ##  file_read_page
```c
void file_read_page(pagenum_t pagenum, page_t* dest){
	pread(fd,dest,PAGE_SIZE,PAGE_SIZE*pagenum);
}
```
file로 부터 page의 data를 읽어오는 함수입니다. leaf/internal page의 구조체 page_t의 포인터를 기본형으로 갖고 있어 header page나 free page를 읽는 경우에는 (page_t*)로 형변환을 해줘야 했습니다.

<br>

* ##  file_write_page
```c
void file_write_page(pagenum_t pagenum,const page_t* src){
	int flag = pwrite(fd,src,PAGE_SIZE,PAGE_SIZE*pagenum);
	if(flag!=PAGE_SIZE){
		printf("Fail write page\n");
		exit(1);
	}
}
```
memory에 있는 page의 data를 file에 써주는 함수입니다. file read page 함수와 동일하게 page_t의 포인터를 기본형으로 갖고 있어 header page나 free page를 쓸 경우 (page_t*)로 형변환을 해줘야 했습니다.


<br><br>


>## **3. db API**

* ##  open table
```c
int open_table(char* pathname){
    
    fd = open(pathname, O_RDWR|O_CREAT|O_SYNC, S_IRWXG|S_IRWXU|S_IRWXO);
    if(!fd) return -1;

    head_page_p = (HeaderPage*)malloc(sizeof(HeaderPage));
    file_read_page(0,(page_t*)head_page_p);
    if(head_page_p->page_num==0){
    	head_page_p->free_page_num = 0;
    	head_page_p->root_page_num = 0;
    	head_page_p->page_num = 1;
    	if(pwrite(fd,head_page_p,PAGE_SIZE,0) != PAGE_SIZE){
	    	printf("Fail write head\n");
	    	exit(1);
    	}
    }
    return fd;
}
```
open table 같은 경우 pathname에 해당하는 file을 여는 함수입니다. 만약 pathname을 가진 file이 없다면 새로운 file을 생성해줍니다. 파일을 열고 header page가 할당이 안되어있다면 새로 할당해줍니다. 

<br>

* ##  db_find
```c
int db_find(int64_t key, char * ret_val){
    pagenum_t page_num;
    page_t* leaf_page = make_node();
    int i;

    if(fd==-1) exit(1);

    file_read_page(0,(page_t*)head_page_p);
    page_num = find_leaf(head_page_p->root_page_num,key,0);
    if(page_num == 0) {
        free(leaf_page);
        return 1;
    }
    file_read_page(page_num,leaf_page);
    for(i=0;i<leaf_page->key_num;i++){
        if(leaf_page->record[i].key == key){
            strcpy(ret_val,leaf_page->record[i].value);
            free(leaf_page);
            return 0;
        }
    }
    free(leaf_page);
    return 1;
}

```
db_find는 받은 key에 해당하는 page를 찾고 찾는다면 해당 page가 갖고 있는 value를 ret_val에 저장시킨 함수입니다. db_find의 경우 먼저 open_table로 파일이 열려있는 상태인지 확인이 필요하기 때문에 열린 파일의 table id를 이용하여 확인을 해야하지만 이번 과제에서는 파일이 하나인 가정이기 때문에 file descriptor를 통해 확인하였습니다. 그 후 find_leaf 함수를 통해 찾은 page number 값이 0인 경우, 받은 key와 match하는 leaf가 없는 경우에 non zero 값인 1을 return합니다. key에 해당하는 leaf page를 찾았으면 0을 return 해줍니다.

<br>

* ##  db_insert
```c
int db_insert(int64_t key, char * value){
    Record* record;
    pagenum_t page_num,n_root,leaf_num;
    page_t* leaf_page;
    char ret_val[120];

    if(fd==-1) exit(1);

    // case 1
    if(db_find(key,ret_val)==0) return 1;

    //case 2    
    file_read_page(0,(page_t*)head_page_p);
    if(head_page_p->root_page_num == 0){
        n_root = start_new_tree(key,value);
        head_page_p->root_page_num = n_root;
        file_write_page(0,(page_t*)head_page_p);
        return 0;
    }

      record = make_record(key,value);
      leaf_page = make_leaf();
      file_read_page(0,(page_t*)head_page_p);
      leaf_num = find_leaf(head_page_p->root_page_num,key,0);
      file_read_page(leaf_num,leaf_page);
      //case 3
      if(leaf_page->key_num < LEAF_ORDER -1 ){
        insert_into_leaf(leaf_num,record);
        free(record);
        free(leaf_page);
        return 0;
      }
      
      //case4
      insert_into_leaf_after_splitting(leaf_num,leaf_page,record);
      free(record);
      free(leaf_page);
      return 0;
}
```
insert의 경우 기존에 있던 memory based b+ tree의 insert와 크게 달라지지 않았습니다. node가 아닌 page로 바꾸어주고 page의 변경이 일어나거나 정보가 필요할 경우 file_read_page, file_write_page 함수를 사용해 주거나 return 값이 필요없어져 많은 함수들을 void형으로 바꾸어주었습니다. 기본적인 insert case는 mile stone 1에서 말했듯이 4가지로 나뉘어 작동하게 됩니다.

<br>

* ##  db_delete
```c
int db_delete(int64_t key){
    page_t leaf_page;
    pagenum_t leaf_num;

    if(fd==-1) exit(1);

    if(db_find(key,NULL)!=0) return 1;

    file_read_page(0,(page_t*)head_page_p);
    leaf_num = find_leaf(head_page_p->root_page_num,key,0);
    delete_entry(leaf_num,key);

    return 0;
}

```
delete의 경우 delayed merge를 구현하지 못하고 db_delete의 틀만 작성하였습니다.


<br><br>


>## **4. Btc.c**

* ##  구조 변화
기존의 memory based b+ tree의 구조같은 경우 node*를 이용하여 관리하여 어느 node*에 접근하기 비교적 간단했습니다. 하지만 disk based b+ tree로 전환하면서 node*가 아닌 page를 써야했고 이 과정에서 많은 변화가 필요했습니다. 먼저 page는 disk에 저장이 되어있기 때문에 해당 page를 사용하려면 page를 읽어오는 I/O가 필요했고 page의 data가 변경된다면 disk에 써주는 I/O도 필요했습니다. 또한 page를 전달하려면 page 자체뿐만 아니라 page의 number도 전달해야하므로 더 복잡해졌습니다. 예를 들어, split 관련된 함수를 보면 기존의 함수의 인자보다 2~3개 더 많은 인자를 전달하는 형식으로 바뀌었습니다. 

<br><br>


>## **5. 결론**

* ##  고쳐야 할점
1. open_table을 구현할 때 다른 db api와 다르게 file.c에 구현하였습니다. db api는 index layer보다 상위 layer에 존재해야 합니다. 하지만 open_table같은 경우 index layer보다 낮은 file manager layer에  구현하였습니다. 이는 open을 꼭 open table에서 해야한다는 잘못된 생각으로 구현되었습니다. 간단한 해결방안으로는  새로운 file manager api를 이용하여 open을 담당하는 함수를 구현하여 open table을 상위 layer에서 구현하면 된다고 생각합니다.

2. disk based b+ tree로 바꾸면서 node*가 아닌 page로 바뀌어 많은 인자가 생겼고 또한 각 page의 구성요소도 기존에 비해 많아졌습니다. 하지만 저는 명세에 있는 이름을 그대로 사용하였고 새로 만들어주는 변수의 명도 규칙이 없이 설정하였습니다. 이는 복잡한 split 코드를 구현할 때 다음 함수로 인자를 넘겨주거나 인자를 받는 경우 한번에 파악하기 힘들었고 다시 검토할 때도 읽기 힘들었습니다. 다음 project 구현시 변수명을 통일해주고 최대한 간결한 변수명을 정하는 방향으로 구현할 것입니다.