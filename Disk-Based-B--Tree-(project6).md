# **Project 6**

>## **1. Log 관련 함수 및 구조체**

* ##  Log 구조체
```c
typedef struct log_t{
	int log_size;
	int64_t LSN;
	int64_t prev_LSN;
	int trx_id;
	int type;
	int table_id;
	int64_t pagenum;
	int offset;
	int data_len;
	char old_image[120];
	char new_image[120];
	int64_t next_undo_LSN;
}log_t;
```
`extern log_t* log_buffer;`

log의 형태는 명세에 나와 있는 것과 같이 3가지로 되어있습니다. buffer로 운영하기 위해 가장 큰 형태인 compensate log record를 기본 log_t 구조체로 만들었습니다. 
<br><br>

* ##  Log make 함수

해당 함수는 3가지 형태에 따라 나누어서 구현하였습니다. 먼저 BEGIN/COMMIT/ROLLBACK log make 함수, UPDATE log make 함수, COMPENSATE log make 함수로 구현하였습니다. COMPENSATE log make 함수의 경우 Next Undo LSN을 찾는 함수를 호출하여 COMPENSATE log에 해당하는 UPDATE log의 LSN을 찾습니다. 
<br><br>

* ##  flush 함수
```c
void flush(){
	log_t* buf;
	for(int i = flushed_log;i<total_log;i++){
		if(log_buffer[i].type == UPDATE){
			buf = &log_buffer[i];
			write(log_fd,buf,288);
		}
		else if(log_buffer[i].type == COMPENSATE){
			buf = &log_buffer[i];
			write(log_fd,buf,296);
		}
		else{
			buf = &log_buffer[i];
			write(log_fd,buf,28);
		}
	}
}
```

flush 함수의 경우 page eviction이나 trx이 commit될 때 작동합니다. log file에 작성시 해당 log의 type에 따라 크기만큼 file에 write해줍니다. 
<br><br>

* ##  rollback 함수
```c
void rollback(int trx_id){
	for(int i = 0; i<total_log; i++){
		if(log_buffer[i].trx_id == trx_id && log_buffer[i].type == UPDATE){
			make_log_com(trx_id,COMPENSATE,log_buffer[i].table_id,log_buffer[i].pagenum,log_buffer[i].offset,log_buffer[i].new_image,log_buffer[i].old_image);
			buffer_t* temp = buf_get(log_buffer[i].table_id,log_buffer[i].pagenum);
			int record = record_index(log_buffer[i].offset);
			strcpy(temp->frame.record[record].value,log_buffer[i].old_image);
			buf_put(temp);
		}
	}
}
```

rollback 함수는 trx_abort에서 호출하는 함수로 만약 해당 trx이 abort될 경우 지금까지 수행했던 update를 rollback 해주는 함수입니다. update 하나를 rollback 해줄 때 마다 compensate log를 생성해줍니다.
<br><br>

* ##  recovery 함수
 ```c
void recovery(int flag, int log_num){
	if(flag == 0){
		redo(-1);
		undo(-1);
	}
	else if(flag == 1){
		redo(log_num);
	}
	else if(flag ==2){
		redo(-1);
		undo(log_num);
	}
}

```
해당 함수는 recovery를 입력받은 flag와 log_num에 따라 redo,undo를 실행시켜주는 함수입니다. flag가 0일 경우 정상적인 recovery를 수행하고, flag가 1인 경우는 주어진 log_num만큼 redo를 수행하고 마지막으로 flag가 2일 경우는 redo를 전부 수행 후 undo를 log_num만큼 수행해줍니다.
rollback 함수는 trx_abort에서 호출하는 함수로 만약 해당 trx이 abort될 경우 지금까지 수행했던 update를 rollback 해주는 함수입니다. update 하나를 rollback 해줄 때 마다 compensate log를 생성해줍니다.
<br><br>

* ##  redo 함수
```c
void redo(int log_num){
	log_t* temp = (log_t*)malloc(sizeof(log_t));
//	fprintf(logmsg_fd, "[ANALYSIS] Analysis pass start\n");
//	fprintf(logmsg_fd, "[REDO] Redo pass start\n");
	while(pread(log_fd,temp,296,cur_LSN) > 0){
		flushed_log++;
		if(temp->type == BEGIN){
			loser_list[loser_num] = temp->trx_id;
			loser_num++;
			make_log_default(temp->trx_id,BEGIN);
			//fprintf(logmsg_fd, "LSN %llu [BEGIN] Transaction id %d\n",,temp->trx_id);
		}
		else if(temp->type == UPDATE){
			char datafile[100];
			sprintf(datafile,"DATA%d",temp->table_id);
			file_open_table(datafile);
			buffer_t* buf = buf_get(temp->table_id,temp->pagenum);
			int record = record_index(temp->offset);
			make_log_update(temp->trx_id,UPDATE,temp->table_id,temp->pagenum,temp->offset,temp->old_image,temp->new_image);
			//fprintf(logmsg_fd, "LSN %llu [UPDATE] Transaction id %d\n",,temp->trx_id);
			if(buf->frame.page_LSN < temp->LSN){
				buf->frame.page_LSN = temp->LSN;
				strcpy(buf->frame.record[record].value,temp->new_image);
			}
			buf_put(buf);
		}
		else if(temp->type == COMPENSATE){
			char datafile[100];
			sprintf(datafile,"DATA%d",temp->table_id);
			file_open_table(datafile);
			buffer_t* buf = buf_get(temp->table_id,temp->pagenum);
			int record = record_index(temp->offset);
			make_log_com(temp->trx_id,COMPENSATE,temp->table_id,temp->pagenum,temp->offset,temp->new_image,temp->old_image);
			if(buf->frame.page_LSN < temp->LSN){
				buf->frame.page_LSN = temp->LSN;
				strcpy(buf->frame.record[record].value,temp->old_image);
			}
			buf_put(buf);
		}
		else if(temp->type == COMMIT || temp->type == ROLLBACK){
			for(int i = 0;i<loser_num;i++){
				if(loser_list[i] == temp->trx_id){
					loser_list[i] = loser_list[loser_num-1];
					loser_num--;
				}
			}
			make_log_default(temp->trx_id,temp->type);/*
			if(temp->type == COMMIT)
				fprintf(logmsg_fd, "LSN %llu [COMMIT] Transaction id %d\n",t_LSN,temp->trx_id);
			else
				fprintf(logmsg_fd, "LSN %llu [ROLLBACK] Transaction id %d\n",t_LSN,temp->trx_id);*/
		}
		memset(temp,0,sizeof(log_t));
		if(log_num != -1){
			if(log_num == total_log)
				break;
		}
	}
}
```

redo 함수는 log 파일을 읽어와 log의 맨 처음 부터 crash가 발생한 지점까지 log를 다시 실행하는 함수 입니다. log를 하나씩 읽어와 해당하는 타입에 맞게 log를 만들어주고 type의 행동을 수행합니다. 또한 UPDATE나 COMPENSATE의 경우 page LSN과 해당 log의 LSN을 비교하여 작동을 수행할지 결정하는 consider redo를 사용하였습니다. 저의 디자인 같은 경우 loser를 redo에서 판단합니다. begin을 수행한 trx을 모두 loser list에 집어넣고 commit log나 rollback log가 있는 trx인 경우 loser list에서 제외시킵니다. 그렇게 하면 loser list에는 commit,abort를 완전히 끝내지 못한 loser trx만이 존재합니다. 
<br><br>

* ##  undo 함수
```c
void undo(int log_num){
	int undo_cnt=0;
//	fprintf(logmsg_fd, "[UNDO] undo pass start\n");
	for(int i = total_log-1;i>=0;i++){
		for(int j=0;j<loser_num;j++){
			if(log_buffer[i].trx_id == loser_list[j]){
				if(log_buffer[i].type == UPDATE && !have_com(log_buffer[i].LSN)){
					buffer_t* buf = buf_get(log_buffer[i].table_id,log_buffer[i].pagenum);
					int record = record_index(log_buffer[i].offset);
				//	fprintf(logmsg_fd, "LSN %llu [CLR] Undo Transaction id %d\n",make_log_com(log_buffer[i].trx_id,COMPENSATE,log_buffer[i].table_id,log_buffer[i].pagenum,log_buffer[i].offset,log_buffer[i].new_image,log_buffer[i].old_image),log_buffer[i].trx_id);
					if(buf->frame.page_LSN >= log_buffer[i].LSN){
						buf->frame.page_LSN = log_buffer[i].LSN;
						strcpy(buf->frame.record[record].value,log_buffer[i].old_image);
					}
					buf_put(buf);
					undo_cnt++;
				}
			}
		}
		if(log_num != -1){
			if(log_num == undo_cnt)
				break;
		}
	}
}
```

undo 함수는 redo가 모두 끝난 후에 loser list에 포함 되어 있는 trx들의 log를 undo하는 함수입니다. 만약 해당 하는 trx이 abort일 경우 compensate를 갖고 있는 경우가 있으며 compensate는 update와 상쇄되게 됩니다. 이를 이용하여 좀 더 수월한 undo를 할 수 있습니다.
<br><br><br>

>## **2. 고찰**

 * ##  생각해 볼 것
1. 이론적으로는 알고 있다고 생각했지만 실제로 구현하는 경우 어떻게 구현을 해야할지 많이 고민하였습니다. 일단 기능이 작동하는 것에 목적을 두었기 때문에 next undo LSN을 어떻게 효율적으로 사용할 지와 prev LSN, log size를 사용할 지 생각하지 못한 점이 아쉽습니다. 현재 가장 navie한 linear search를 많이 사용하였는데 이는 기능 저하의 가장 큰 원인이라고 생각합니다. 
