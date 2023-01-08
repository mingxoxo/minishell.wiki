# 환경변수 관리 ADT

## 구조체 정보

```c
typedef struct s_enode
{
	char			*key;
	char			*value;
	struct s_enode	*prev;
	struct s_enode	*next;
}					t_enode;

typedef struct s_envp
{
	struct s_enode	*head;
	int				cnt;
}					t_envp;
```

## 환경변수 구조체 초기화

```c
#include <ds_envp.h>

void	init_envp(t_envp *envp);
```

**사용예시**

```c
t_envp	envp;

init_envp(&envp);
```

## 환경변수 등록, 수정

```c
#include <ds_envp.h>

bool	set_key_value(t_envp *envp, char *key, char *value);
```

**설명**

- 환경변수에 key, value를 등록
    - 해당 key를 가진 환경변수가 없다면 새로 등록
    - 해당 key를 가진 환경변수가 있다면 기존 value를 free로 해제하고 새로운 value를 설정

**반환값**

- 환경변수 설정에 성공했다면 1(true) 반환
- 함수 실행 도중 malloc 에러가 발생하면 0(false) 반환

**사용예시**

```c
t_envp	envp;

set_key_value(&envp, "PATH", "/jeongmin/path");
set_key_value(&envp, "ABC", "abc");
```

## 환경변수 검색

```c
#include <ds_envp.h>

t_enode	*search_key_enode(t_envp *envp, char *key);
```

**설명**

- key에 해당하는 enode를 찾아서 반환

**반환값**

- key에 해당하는 노드를 찾으면 해당 노드의 포인터값 반환
- 찾지 못했다면 NULL 포인터 반환

## 환경변수 삭제

```c
#include <ds_envp.h>

void	del_key_enode(t_envp *envp, char *key, void (*del)(void *));
```

**설명**

- 해당 key에 해당하는 노드 삭제
- 만약 해당하는 노드가 없다면, 에러 메시지 출력

## 환경변수 구조체 해제

```c
#include <ds_envp.h>

void	clear_enode(t_envp *envp, void (*del)(void *));
```

**설명**

- envp 안에 있는 모든 노드 삭제
- del에 키와 값을 삭제할 함수 지정

**사용예시**

```c
t_envp	envp;

clear_enode(&envp, NULL);
clear_enode(&envp, free);
```