# **Project 4**

>## **1. Hash 관련 함수 및 구조체**

* ##  Hash 구조체
```c
typedef struct hash_t{
	int table_id;
	int64_t key;
	struct hash_t* next_h;
	lock_t* head;
	lock_t* tail;
}hash_t;
```
`hash_t* hash_table[SIZE];`

기본 hash table entry 구조는 명세에 나와있는 table id, record id(key)와 lock_t 포인터인 head,tail을 갖고 있고 chaining hash table을 구현하기 위해 hash 구조체 포인터 next_h를 갖고 있습니다. 크기가 100인 hash table entry 포인터를 가진 hash_table 변수를 만들었습니다.
<br><br>



* ##  Hash 함수
```c
int64_t hash_f(int64_t key){
	return key%SIZE;
}
```

hash 함수로 SIZE는 100으로 설정하였습니다.
<br><br>



* ##  Hash insert 함수
```c
hash_t* hash_insert(int table_id, int64_t key){
	int64_t hash_key = hash_f(key);
	if(hash_table[hash_key] == NULL){
		hash_table[hash_key] = (hash_t*)malloc(sizeof(hash_t));
		hash_table[hash_key]->table_id = table_id;
		hash_table[hash_key]->key = key;
		hash_table[hash_key]->next_h = NULL;
		hash_table[hash_key]->head = (lock_t*)malloc(sizeof(lock_t));
		hash_table[hash_key]->tail = (lock_t*)malloc(sizeof(lock_t));
		hash_table[hash_key]->head->prev_p = NULL;
		hash_table[hash_key]->head->next_p = hash_table[hash_key]->tail;
		hash_table[hash_key]->tail->prev_p = hash_table[hash_key]->head;
		hash_table[hash_key]->tail->next_p = NULL;
		return hash_table[hash_key];
	}
	else{
		hash_t* temp = (hash_t*)malloc(sizeof(hash_t));
		temp->table_id = table_id;
		temp->key = key;
		temp->next_h = hash_table[hash_key];
		temp->head = (lock_t*)malloc(sizeof(lock_t));
		temp->tail = (lock_t*)malloc(sizeof(lock_t));
		temp->head->prev_p = NULL;
		temp->head->next_p = temp->tail;
		temp->tail->prev_p = temp->head;
		temp->tail->next_p = NULL;
		hash_table[hash_key] = temp;
		return temp;
	}
}
```
hash table에 hash table entry를 insert하는 함수입니다. 두 가지 경우로 나뉘어 작동합니다. 먼저 해당 키를 hashing하여 hashing한 key에 해당하는 hash table이 비어있을 경우 해당 공간에 새로운 hash table entry를 할당해주고 초기화 시켜줍니다. 만약 hashing한 key에 해당하는 hash table이 비어있지 않다면 원래 있던 hash table entry를 next_h로 가르키는 새로운 hash table entry를 생성해줍니다.
<br><br>


* ##  Hash insert 함수
```c
hash_t* hash_find(int table_id, int64_t key){
	int64_t hash_key = hash_f(key);
	if(hash_table[hash_key]==NULL)
		return NULL;
	
	if(hash_table[hash_key]->key == key && hash_table[hash_key]->table_id == table_id)
		return hash_table[hash_key];
	else{
		hash_t* temp = hash_table[hash_key];
		while(temp->next_h){
			if(temp->next_h->key == key && temp->next_h->table_id == table_id)
				return temp->next_h;
			temp = temp->next_h;
		}
	}
	return NULL;
}
```
hash table에서 인자로 받은 key를 갖는 hash table entry를 찾는 함수입니다. 해당하는 key를 가지는 hash table entry가 없는 경우 NULL을 반환해주고 해당하는 key와 table id가 일치하면 해당 hash table entry를 반환해줍니다. 마지막으로 해당 hash table entry가 아닌 경우 순회하면서 key와 table id가 일치하는 hash table entry를 찾아 반환해줍니다.

<br><br><br><br>


>## **2. Lock 관련 함수 및 구조체**

* ##  Lock 구조체
```c
struct lock_t {
	/* NO PAIN, NO GAIN. */
	struct lock_t* prev_p;
	struct lock_t* next_p;
	hash_t* sent_p;
	pthread_cond_t cond;
};
```
lock 구조체는 명세에 있는 대로 condition 변수인 cond, 더블 링크드리스트 형태로 유지하기 위해 필요한 포인터 prev_p, next_p와 hash table entry를 가르키는 sentinel pointer sent_p를 가지고 있습니다.
<br><br>


 * ##  init_lock_table 함수
```c
int init_lock_table()
{
	pthread_mutex_init(&lock_table_latch,NULL);
	return 0;
}
```
init lock table 함수는 lock table 구현에 필요한 구조체를 초기화 시켜주는 함수입니다. hash table의 경우 초기화가 필요없어 mutex인 lock_table_latch만 초기화시켜주었습니다. 
<br><br>


 * ##  lock_acquire 함수
```c
lock_t* lock_acquire(int table_id, int64_t key)
{
	pthread_mutex_lock(&lock_table_latch);
	hash_t* hash_entry = hash_find(table_id,key);
	if(hash_entry == NULL)
		hash_entry = hash_insert(table_id,key);

	lock_t* new_lock = (lock_t*)malloc(sizeof(lock_t));
	pthread_cond_init(&new_lock->cond,NULL);
	new_lock->sent_p = hash_entry;
	hash_entry->head->next_p->prev_p = new_lock;
	new_lock->next_p = hash_entry->head->next_p;
	hash_entry->head->next_p = new_lock;
	new_lock->prev_p = hash_entry->head;
	if(new_lock->next_p != hash_entry->tail){
		pthread_cond_wait(&new_lock->cond,&lock_table_latch);
	}
	pthread_mutex_unlock(&lock_table_latch);
	return new_lock;
}
```
lock acquire 함수는 새로운 lock object를 생성해 인자로 받은 key를 갖고 있는 hash table entry의 lock list에 추가 시키는 함수입니다. 먼저 인자로 받은 key를 가지는 hash table entry를 hash_find함수로 찾고 없다면 insert를 이용해 새로 만들어줍니다. 그 후에 새로운 lock object를 생성시켜 hash table entry에 추가시켜줍니다. 저의 디자인은 head에 계속 추가시켜주는 방식으로 만약 lock object의 다음 object가 tail이면 전임자가 없는 경우이기 때문에 그대로 lock_acquire함수를 빠져나갑니다. 하지만 다음 object가 tail이 아니라면 전임자가 있는 경우이기 때문에 pthread_cond_wait함수를 호출하여 전임자를 기다립니다.

<br><br>


 * ##  lock_release 함수
```c
int
lock_release(lock_t* lock_obj)
{
	pthread_mutex_lock(&lock_table_latch);
	lock_obj->prev_p->next_p = lock_obj->next_p;
	lock_obj->next_p->prev_p = lock_obj->prev_p;
	pthread_cond_signal(&lock_obj->prev_p->cond);
	free(lock_obj);
	pthread_mutex_unlock(&lock_table_latch);
	return 0;
}

```
lock release 함수는 인자로 받은 lock object를 lock list로부터 삭제하는 함수입니다. 먼저 인자로 받은 lock object를 lock list에서 제거하고 prev lock object를 깨워줍니다. 만약 자고 있는 lock object가 있다면 wake시킬 것 입니다. 

<br><br><br>

>## **3. 검증**

 * ##  unittest_lock_table.c 실행 결과
![image](uploads/840905fea14e3aafe5b6fb6734e1074d/image.png)

이상없이 결과가 나온것을 알 수 있었습니다.

<br><br><br>

>## **4. 고찰**

 * ##  생각해 볼 것
1. 해쉬를 구현할 때 separate chaining 기법을 이용하였는데 이 기법이 아닌 double hashing등 다양한 기법들도 시도해보고 가장 적절한 방법을 찾았으면 지금보다 더 좋은 코드가 나왔을 것 같습니다.

2. 현재 주어진 unittest code만 test를 해보았기 때문에 어떠한 결함이 있는지 파악하지 못한 점이 아쉽습니다. 