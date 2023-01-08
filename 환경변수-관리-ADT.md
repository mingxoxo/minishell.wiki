# 환경변수 관리 ADT

## 구조체 정보

```c
typedef struct s_enode
{
	char		*key;
	char		*value;
	struct s_enode	*prev;
	struct s_enode	*next;
}			t_enode;

typedef struct s_envp
{
	struct s_enode	*head;
	int		cnt;
	char		**arr;
}			t_envp;
```

<br>

## 환경변수 구조체 초기화

```c
#include <ds_envp.h>

t_error	init_envp(t_envp *envp, char **arr);
```

**사용예시**

```c
int main(int argc, char **argv, char **envp)
{
	t_envp	my_envp;

	init_envp(&my_envp, envp);
}
```

<br>

## 환경변수 등록, 수정

### 1. key, value 형태
```c
#include <ds_envp.h>

t_error	set_env(t_envp *envp, char *ori_key, char *ori_value);
```

**설명**

- `ori_key`, `ori_value` 를 ft_strdup 함수를 통해 새로운 메모리로 할당
- 할당받은 `key`, `value`를 인자로 한 `set_key_value` 함수를 내부에서 호출하여 환경변수 등록
    - 해당 key를 가진 환경변수가 없다면 새로 등록
    - 해당 key를 가진 환경변수가 있다면 기존 value를 free로 해제하고 새로운 value를 설정
- 이후 `refresh_arr` 함수를 통해 arr 갱신

**반환값**

- 환경변수 설정에 성공했다면 0(SCS) 반환
- 함수 실행 도중 malloc 에러가 발생하면 -2(ERROR) 반환

### 2. export 형태 ("[key]=[value]")
```c
#include <ds_envp.h>

t_error	set_export(t_envp *envp, char *line);
```

**설명**

- export 문자열 형태의 `line`이 들어오면 `key`, `value`를 파싱해 새로운 메모리로 할당
- 할당받은 `key`, `value`를 인자로 한 `set_key_value` 함수를 내부에서 호출하여 환경변수 등록
    - 해당 key를 가진 환경변수가 없다면 새로 등록
    - 해당 key를 가진 환경변수가 있다면 기존 value를 free로 해제하고 새로운 value를 설정
- 이후 `refresh_arr` 함수를 통해 arr 갱신

**반환값**

- 환경변수 설정에 성공했다면 0(SCS) 반환
- `line`안에 `=`이 포함되지 않은 경우 `key`, `value`를 찾을 수 없기 때문에 실패로 -1(FAIL) 반환
- 함수 실행 도중 malloc 에러가 발생하면 -2(ERROR) 반환


**사용예시**

```c
t_envp	envp;

set_env(&envp, "PATH", "/jeongmin/path");
set_env(&envp, "ABC", "abc");
set_export(&envp, "PATH=/jeongmin/path");
set_env(&envp, "ABC=abc");
```

<br>

## 환경변수 검색

### 1. 특정 `key`에 해당하는 `enode` 검색

```c
#include <ds_envp.h>

t_enode	*search_key_enode(t_envp *envp, char *key);
```

**설명**

- `key`에 해당하는 `enode`를 찾아서 반환

**반환값**

- `key`에 해당하는 노드를 찾으면 해당 노드의 포인터값 반환
- 찾지 못했다면 `NULL` 포인터 반환

### 2. 특정 `key`에 해당하는 `value` 검색

```c
#include <ds_envp.h>

char	*search_key_value(t_envp *envp, char *key);
```

**설명**

- `key`에 해당하는 `value`를 찾아서 반환

**반환값**

- `key`에 해당하는 노드를 찾으면 해당 `value`가 저장된 문자열 포인터값 반환
- 찾지 못했다면 `NULL` 포인터 반환

<br>

## 환경변수 삭제

```c
#include <ds_envp.h>

t_error	del_key_enode(t_envp *envp, char *key);
```

**설명**

- 해당 key에 해당하는 노드 삭제
- 만약 해당하는 노드가 없다면, -1(FAIL) 반환
- 이후 `refresh_arr` 함수를 통해 arr 갱신

<br>

## 환경변수 구조체 해제

```c
#include <ds_envp.h>

void	clear_envp(t_envp *envp);
```

**설명**

- `envp` 안에 있는 모든 노드 삭제
- `envp` 구조체 멤버 변수 2차원 배열 `arr`에 할당된 메모리 해제

**사용예시**

```c
t_envp	envp;

clear_envp(&envp);
```