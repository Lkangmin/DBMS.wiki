# **Project 5**

>## **1. Trx 관련 함수 및 구조체**

* ##  Trx 구조체
```c
typedef struct trx_t{
	int trx_id;
	lock_t* need_lock;
	struct trx_t* next;
}trx_t;
```
`trx_t* trx_table[SIZE];`
`extern pthread_mutex_t trx_manager_latch;`

기본 trx는 자기 자신의 id(unique id)와 해당 trx가 갖고 있는 lock object를 단일 linked list 형태로 갖고 있으며 마지막으로 다음 trx를 가르키는 trx pointer가 있습니다. 그리고 trx 전체를 관리하기 위한 trx_table을 만들었고, trx_table에 접근할 때 걸 trx_manager_latch mutex를 만들었습니다.
<br><br>


* ##  trx_begin 함수
```c
int trx_begin(){
	pthread_mutex_lock(&trx_manager_latch);
	int new_id = ++count;
	int hash_key = new_id%SIZE;
	if(trx_table[hash_key]==NULL){
		trx_table[hash_key] = (trx_t*)malloc(sizeof(trx_t));
		trx_table[hash_key]->trx_id = new_id;
		trx_table[hash_key]->need_lock = NULL;
		trx_table[hash_key]->next = NULL;
	}
	else{
		trx_t* temp = (trx_t*)malloc(sizeof(trx_t));
		temp->trx_id = new_id;
		temp->need_lock = NULL;
		temp->next = trx_table[hash_key];
		trx_table[hash_key] = temp;
	}
	pthread_mutex_unlock(&trx_manager_latch); 
	return new_id;
}
```
trx를 시작하기 전에 실행해주는 함수로 새로운 trx를 만들어주며 해당 trx를 trx_table에 넣어준 후 마지막으로 새로 만들어진 trx의 id를 반환해줍니다.
<br><br>



* ##  trx_find 함수
```c
trx_t* trx_find(int trx_id){
	int hash_key = trx_id%SIZE;
	if(trx_table[hash_key]->trx_id == trx_id)
		return trx_table[hash_key];
	else{
		trx_t* temp = trx_table[hash_key];
		while(temp->next){
			if(temp->next->trx_id == trx_id)
				return temp->next;
			temp = temp->next;
		}
	}
	return NULL;
}
```
trx_find 함수는 주어진 trx_id에 해당하는 trx를 반환해주는 함수입니다. trx_table이 hash table의 형태를 갖고 있기 때문에 만들어준 함수입니다.
<br><br>



* ##  trx_commit 함수
```c
int trx_commit(int trx_id){
	pthread_mutex_lock(&trx_manager_latch);
	trx_t* now;
	int hash_key = trx_id%SIZE;	
	if(trx_table[hash_key]->trx_id == trx_id){
		now = trx_table[hash_key];
		trx_table[hash_key] = now->next;
	}else{
		trx_t* temp = trx_table[hash_key];
		while(temp->next){
			if(temp->next->trx_id == trx_id){
				now = temp->next;
				temp->next = now->next;
				break;
			}
			temp = temp->next;
		}
	}
	pthread_mutex_unlock(&trx_manager_latch);
	lock_t* clear = now->need_lock;
	while(clear){
		lock_t* next_lock = clear->next_lock_p;
		lock_release(clear);
		clear = next_lock;
	}
	free(now);
	return trx_id;
}
```
trx를 끝낼 때 사용하는 함수입니다. 주어진 id에 해당하는 trx를 찾고 그 후에 trx에 연결되어 있는 모든 lock object들을 lock release 함수를 통해 free합니다. 마지막으로 trx도 free해줍니다.
<br><br>



* ##  trx_abort 함수
```c
int trx_abort(int trx_id){
	pthread_mutex_lock(&trx_manager_latch);
	trx_t* now = trx_find(trx_id);
	lock_t* clear = now->need_lock;
	while(clear){
		lock_t* temp = clear;
		if(clear->lock_mode == EXCLUSIVE){
			buffer_t* buf = buf_get(clear->sent_p->table_id,clear->pagenum);
			for(int i=0;i<buf->frame.key_num;i++){
				if(buf->frame.record[i].key == clear->sent_p->key){
					strcpy(buf->frame.record[i].value,clear->old_value);
				}
			}
			buf_put(buf);
		}
		clear = clear->next_lock_p;
		lock_release(temp);
	}	
	free(now);
	pthread_mutex_unlock(&trx_manager_latch);
	return 0;
}
```
deadlock이 발생할 경우 해당 주어진 id를 가진 trx를 abort 시키는 함수입니다. 만약 release 시키려는 lock이 exclusive일 경우에는 undo를 해주어야 하기 때문에 해당 lock object에 저장되어 있는 예전 data를 undo 해주고 난 후에 release 해줍니다.
<br><br><br><br>


>## **2. Lock 관련 함수 및 구조체**

* ##  lock 구조체
```c
struct lock_t{
	lock_t* prev;
	lock_t* next;
	hash_t* sent_p;
	pthread_cond_t cond;
	int lock_mode;
	lock_t* next_lock_p;
	int owner_trx_id;
	int state; // 0:acquired 1:wait
	pagenum_t pagenum;
	char old_value[120];
};
```
`extern pthread_mutex_t lock_table_latch;`

lock 구조체의 경우 명세에 나와있는 구성요소 외에 lock object가 lock을 얻었는지 확인하는 state와 undo를 하기위해 pagenum,old_value를 추가시켰습니다. lock에 접근하기 위해서는 lock_table_latch를 mutex를 만들었습니다
<br><br>



* ##  init_lock_table 함수
```c
int init_lock_table(void){
	pthread_mutex_init(&lock_table_latch,NULL);
	return 0;		
}
```
lock_table_latch mutex를 초기화시켜줍니다.
<br><br>



* ##  lock_acquire 함수
 
해당 함수는 code길이가 길어 코드는 생략하였습니다. 먼저 해당 record의 lock이 없을 경우 새로운 lock을 걸었습니다. 그 후에 먼저 나의 trx이 먼저 걸어논 lock이 있는 지 확인하였습니다. 나의 trx이 걸어논 lock과 현재 걸려고 하는 lock은 S_S,X_X / SX / 나머지 로 나누어 처리하였습니다. 이후 다른 trx과의 conflict별로 case를 나누었습니다. 먼저 나와 tail 앞에 있는 lock이 둘다 S일 경우 앞에 있는 lock object가 lock을 acquire했다면 그대로 lock을 획득하지만 lock을 획득하지 않은 상황이라면 conflict로 취급하여 deadlock detect를 실행하였습니다. 나머지 SX XS XX의 경우는 모두 conflict이기 때문에 deadlock detect를 실행하였습니다.
<br><br>



* ##  lock_release 함수
```c
int lock_release(lock_t* lock_obj){
	pthread_mutex_lock(&lock_table_latch);
	if(lock_obj->lock_mode == SHARED){
		//  S 하나 남았을때
		if(lock_obj->sent_p->acquired_cnt == 1){
			lock_obj->prev->next = lock_obj->next;
			lock_obj->next->prev = lock_obj->prev;
			lock_obj->sent_p->acquired_cnt--;
			if(lock_obj->next != lock_obj->sent_p->tail){
				pthread_cond_signal(&lock_obj->next->cond);
			}
			free(lock_obj);
		}
		//  S 여러개 있을 경우
		else{
			lock_obj->prev->next = lock_obj->next;
			lock_obj->next->prev = lock_obj->prev;
			lock_obj->sent_p->acquired_cnt--;
			free(lock_obj);
		}
	}
	else{
		// case XS
		if(lock_obj->next->lock_mode == SHARED && lock_obj->next != lock_obj->sent_p->tail){
			lock_obj->prev->next = lock_obj->next;
			lock_obj->next->prev = lock_obj->prev;
			lock_obj->sent_p->acquired_cnt--;
			lock_t* temp = lock_obj->next;
			while(temp->lock_mode == SHARED){
				pthread_cond_signal(&temp->cond);
				temp = temp->next;
				if(temp == NULL) break;
			}
			free(lock_obj);

		}
		// case XX
		else{
			lock_obj->prev->next = lock_obj->next;
			lock_obj->next->prev = lock_obj->prev;
			lock_obj->sent_p->acquired_cnt--;
			if(lock_obj->next != lock_obj->sent_p->tail){
				pthread_cond_signal(&lock_obj->next->cond);
			}
			free(lock_obj);
		}
	}
	pthread_mutex_unlock(&lock_table_latch);
	return 0;
}
```
lock release 함수는 인자로 받은 lock object를 끝내는 함수입니다. 경우를 해당 object가 S일경우와 X일 경우로 나누었고 S일 경우에 같은 lock을 획득한 S의 수에 따라 처리하였습니다. 그리고 X일 경우에는 뒤에 S가 오는지 X가 오는지에 따라 나누어 처리하였습니다.

<br><br><br>

>## **3. 검증**

 * ## test 실행 결과
![image](uploads/0f0beb236a604a1c2735d325e73f310b/image.png)
주어진 test code는 문제 없이 실행되는 것을 확인 할 수 있었습니다. (success는 main 종료 직전에 만들어논 확인 printf 구문입니다.)
<br><br><br>

>## **4. 고찰**

 * ##  생각해 볼 것
1. deadlock detection을 완전히 구현하지 못하여 현재 모든 deadlock 상황을 해결하지 못해 아쉽습니다. 그래프를 이용하여 dfs,bfs를 사용하는 것이 가장 효율적이지만 구현하지 못해 아쉽습니다.
2. 원래 undo를 할 때는 log방식을 사용하는 것이 맞지만 지금 수준에서는 구현하기 힘들다고 생각되어 lock object에 기존 data를 넣어놓고 undo를 하는 방식으로 대체하였습니다.
3. buffer 에서 mutex를 걸경우 좀만 여유롭게 걸어도 바로 deadlock이 되는 상황이 많았습니다. 이를 통해 mutex는 실제로 사용 직전과 사용후에 바로 걸어야 deadlock이 발생하지 않는 것을 배웠습니다.