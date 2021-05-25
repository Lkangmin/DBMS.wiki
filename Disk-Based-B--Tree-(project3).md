# **Project 3**

>## **1. buffer_manager.h (buffer 관련 구조체)**

* ##  Buffer
```c
typedef struct buffer_t{
	union{
		page_t frame;
		HeaderPage head_p;
		FreePage free_p;
	};
	int table_id;
	pagenum_t page_num;
	int is_dirty;
	int is_pinned;
	struct buffer_t *next;
	struct buffer_t *prev;
}buffer_t;
```

buffer_t의 경우 명세에 있는 구성요소외에 먼저 page틀을 보면 어떤 page 종류인지 정해지지 않았기 때문에 union을 이용하여 구현하였습니다. LRU의 관리를 위해 buffer_t* next,prev를 구현하였습니다.
<br>

* ##  LRU list
```c
typedef struct {
	buffer_t* head;
	buffer_t* tail;	
}LRU_list;
```
LRU list는 head와 tail을 이용하여 관리하였습니다. 
<br><br><br>

>## **2. buffer_manager.c (명세에 있는 함수)**

* ##  init_db
```c
int init_db(int num_buf){

	buf_pool = (buffer_t*)malloc(sizeof(buffer_t)*num_buf);
	
	if(buf_pool == NULL) return 1;

	file_num = 0;
	buf_size = num_buf;
	lru_list.head = (buffer_t*)malloc(sizeof(buffer_t));
	lru_list.tail = (buffer_t*)malloc(sizeof(buffer_t));
	lru_list.head->is_pinned = 1;
	lru_list.tail->is_pinned = 1;
	lru_list.head->next = lru_list.tail;
	lru_list.head->prev = lru_list.tail;
	lru_list.tail->next = lru_list.head;
	lru_list.tail->prev = lru_list.head;

	for(int i=0;i<num_buf;i++)
		buf_pool[i].table_id = -1;

	for(int i=0;i<11;i++)
		fd_table[i]=-1;

	return 0;
}
```
인자로 전달받은 num_buf의 크기만큼 buffer를 buffer pool에 할당해주는 함수입니다. 또한 저는 LRU list, 할당된 buffer들의 table id, file 개수, file descriptor table을 초기화 시켰습니다. 


* ##  close_table
```c
int close_table(int table_id){
	for(int i=0;i<buf_size;i++){
		if(buf_pool[i].table_id == fd_table[table_id]){
			if(buf_pool[i].is_dirty)
				file_write_page(fd_table[table_id],buf_pool[i].page_num,&buf_pool[i].frame);
			memset(&buf_pool[i].frame,0,sizeof(page_t));
			buf_pool[i].table_id = -1;
			buf_pool[i].page_num = -1;
			buf_pool[i].is_dirty = 0;
			buf_pool[i].is_pinned = 0;
			buf_pool[i].prev->next = buf_pool[i].next;
			buf_pool[i].next->prev = buf_pool[i].prev;
			buf_pool[i].next = NULL;
			buf_pool[i].prev = NULL;
		}
	}
	return 0;
}
```
close_table 함수는 buffer에 기록된 내용을 disk에 write back 함수입니다. 인자로 받은 table id에 해당하는 buffer를 검사하면서 상태가 dirty인 경우 disk에 write back해줍니다. 그 후에 그 buffer를 LRU list에서 연결을 끊어주고 내용을 모두 초기화 시켜줍니다.

<br>

* ##  shutdown_db
```c
int shutdown_db(){
	for(int i=1;i<=file_num;i++){
		close_table(i);
		close(fd_table[i]);
	}
	free(lru_list.head);
	free(lru_list.tail);
	free(buf_pool);
	return 0;
}
```
buffer에 있는 모든 page를 file에 write_back하고 buffer pool을 free시켜주고 끝내는 함수입니다. write_back은 close table을 이용하여 해주었습니다. 그 후에 buffer pool과 LRU list의 head,tail을 free시켜줍니다.

<br><br><br>

>## **3. buffer_manager.c (추가한 함수)**
Buffer manager layer는 기존의 Index manager layer와 File manager layer의 사이에 들어가는 layer입니다. 따라서 기존에 index manager layer에서 사용하던 file manager 함수들을 모두 buffer manager 함수로 바꿔줘야 합니다. 따라서 명세에 있는 buffer 함수이외에도 다음과 같은 함수들이 필요합니다.


* ##  buf_get
```c
buffer_t* buf_get(int table_id, pagenum_t page_num){

	int i,cnt;
	buffer_t* temp;

	//해당 buf 있는지 확인
	for(i=0;i<buf_size;i++){
		if(buf_pool[i].table_id == table_id && buf_pool[i].page_num == page_num){
			buf_pool[i].is_pinned=1;
			return &buf_pool[i];
		}
	}
	//pool full인지 확인
	for(cnt=0;cnt<buf_size;cnt++){
		if(buf_pool[cnt].table_id==-1) break;
	}

	//pool full이 아닐때
	if(cnt<buf_size){
		file_read_page(table_id,page_num,&buf_pool[cnt].frame);

		buf_pool[cnt].table_id = table_id;
		buf_pool[cnt].page_num = page_num;
		buf_pool[cnt].is_dirty = 0;
		buf_pool[cnt].is_pinned = 1;
		lru_list.head->next->prev = &buf_pool[cnt];
		buf_pool[cnt].next = lru_list.head->next;
	 	lru_list.head->next = &buf_pool[cnt];
		buf_pool[cnt].prev = lru_list.head;
		return &buf_pool[cnt];
	}
	temp = lru_list.tail->prev;
	while(1){
		if(!temp->is_pinned){

			if(temp->is_dirty)
				file_write_page(temp->table_id,temp->page_num,&temp->frame);

			file_read_page(table_id,page_num,&temp->frame);
			temp->table_id = table_id;
			temp->page_num = page_num;
			temp->is_dirty = 0;
			temp->is_pinned = 1;
			break;
		}
		temp = temp->prev;
	}
	return temp;
}

```
인자로 받은 page_num에 해당하는 page를 buffer에 올리는 함수입니다. 기본적으로 인자로 받은 table id와 pagenum을 갖고 있는 buffer가 있는지 확인해주고 있다면 그 buffer의 주소를 반환해줍니다. 없다면 먼저 buffer pool이 full인지 확인해주고 full이 아니라면 새로운 buffer를 만들고 LRU list에 추가시켜준 다음 주소를 반환해줍니다. 마지막으로 buffer pool이 full이라면 buffer replace가 발생해야 합니다. replace의 policy는 LRU policy를 따릅니다. LRU list의 tail에서 부터 unpin 상태인 buffer를 찾아 dirty인 상태면 disk에 write back해준 후에 buffer를 replace 해줍니다.

<br>

* ##  buf_put
```c
void buf_put(buffer_t* temp){
	temp->is_pinned = 0;
	temp->is_dirty = 1;
}
```
인자로 받은 buffer의 내용이 변경되었고 사용이 끝나 unpin과 dirty 상태로 만들어주는 함수입니다.

<br>

* ##  buf_alloc
```c
pagenum_t buf_alloc(int table_id){
	buffer_t *header,*temp;
	pagenum_t ret;

	header = buf_get(table_id,0);
	ret = header->head_p.free_page_num;
  
  	if(ret != 0){
  		temp = buf_get(table_id,ret);
  		header->head_p.free_page_num = temp->free_p.next_free_page_num;
  		buf_put(temp);
  	}
  	else{
  		ret = header->head_p.page_num;
  		header->head_p.page_num++;
  	}
  	buf_put(header);
  	return ret;
}
```
기존의 file_alloc_page 함수를 buffer layer에서 사용하는 함수입니다. 내부적으로는 free page가 존재한다면 free page를 buffer에 할당해주고 없다면 빈 page를 하나 만들어 buffer에 할당해줍니다.

<br>

* ##  buf_free
```c
void buf_free(int table_id,pagenum_t page_num){
	buffer_t *header;
	FreePage new_free;
	
	header = buf_get(table_id,0);
	new_free.next_free_page_num = header->head_p.free_page_num;
	header->head_p.free_page_num = page_num;
	buf_put(header);
	file_write_page(table_id,page_num,(page_t*)(&new_free));
}
```
기존의 file_free_page 함수를 buffer layer에서 사용하는 함수입니다. 내부적으로는 인자로 받은 pagenum에 해당하는 page를 free page로 바꾸어줍니다.

<br><br><br>

>## **4. 검증**
결과를 편하게 확인하기 위해 LEAF ORDER는 7, INTERNAL ORDER는 4로 설정하였습니다.

* ##  disk 에 저장확인
![image](uploads/96e408d60a286320af161b337252a655/image.png)
<br>
(buffer size는 1000으로 설정하였습니다.)<br>
disk에 저장이 되는 것을 확인할 수 있었습니다.

<br>
<br>

* ##  buffer의 replace 확인
![image](uploads/8040b1aec5840afb5a5475b38f416c41/image.png)
![image](uploads/05c91ca675b6364f2f1d6c0f9bac7020/image.png)
<br>
(편의상 buffer size는 4로 설정하였습니다.)<br>
사진과 같이 buffer pool이 full인 경우 tail부터 순회하여 unpin인 buffer를 replace하는 것을 확인할 수 있었습니다. 

<br>

* ##  속도
속도는 사진으로 확인하기 어려워 글로 작성합니다. buffer size가 충분하다고 가정하고 10000개의 data를 insert했을 때, 기존의 project2보다 훨씬 빠른 속도를 보여주었습니다.

<br><br><br>

>## **4. 고찰**

* ##  기존 project에서 변경된 함수

- open table<br>
open table의 경우 file 마다 table id를 1부터 부여해주고 만약 close하고 다시 open 했을 때 같은 id를 반환합니다. 또한 table id는 10을 초과할 수 없습니다.

* ##  고쳐야 할 점
1. buf alloc 함수나 buf free함수를 buffer layer서 모두 구현하는 것이 아닌 file alloc, file free 함수를 이용하여 구현하였다면 이상적인 디자인에 부합했을 거라고 생각합니다.
2. buffer를 찾을 경우 hash 함수를 이용하면 좀 더 빠른 search가 가능한데 구현하지 못한 점이 아쉽습니다.
3. open table을 상위 layer에 구현할 생각을 가지고 index layer에 open table을 작성했지만 index,buffer layer에 있는 open table 함수는 껍데기 함수로 구현하였습니다. 이는 layer를 나누어 함수를 구현했다 보기 어렵다고 생각합니다. file_open_table의 기능을 세분화하여 각 layer에 할당해주는 방식으로 구현하는 것이 이상적인 디자인이라고 생각합니다.
