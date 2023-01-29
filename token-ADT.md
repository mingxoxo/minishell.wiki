# token ADT

### 프로그래밍 언어에서 token이란?
- 문법적으로 더 이상 나눌 수 없는 기본적인 언어 요소
- 예를 들어 하나의 키워드나 연산자 또는 구두점 등이 토큰이 될 수 있다.
> 출처: https://badstorage.tistory.com/29

-----
## 구조체 정보

```c
typedef struct s_token
{
	t_ttype	type;
	char	*str;
}	t_token;
```

-  `enum e_token_type` ( `t_ttype` )  정보
```c
typedef enum e_token_type
{
	T_WORD,     // space 문자와 아래 문자들을 제외한 모든 문자
	T_PIPE,     // |
	T_IO,       // <<, <, >>, >
	T_PAREN,    // (, )
	T_OPER      // &&, ||
	T_QUOTE,    // ", '
	T_SPACE,
	T_DOLLER,   // $
	T_ENVP
}	t_ttype;
```

<br>


## token ADT 생성 및 연결 리스트 추가

```c
#include "token.h"

static t_error	make_token(char *line, t_ttype type, size_t len, t_list **lst)
```

**설명**

- token 구조체는 생성될 때 `libft`에 구현되어 있는 연결리스트 node의 `content`에 저장된다.
- 위의 노드는 연결리스트 `lst`에 `tail`과 연결된다.
- `tokenization` 내부 함수에서만 사용되기 때문에 `static`으로 선언되었다.

**인자**

- `line` : token으로 분리되어야 하는 문자열의 시작 주소 포인터
- `type` : 분리될 token type
- `len` : `line`의 시작 주소부터 끝 주소까지의 길이
- `lst` : token 구조체가 담긴 노드를 연결 할 연결 리스트 header

**반환값**

- token 생성 및 리스트 추가에 성공했다면 0(SCS) 반환
- 함수 실행 도중 malloc 에러가 발생하면 -2(ERROR) 반환

**사용예시**

```c
t_list	*lst;
char 	*line = "ls -al | wc -l";

make_token(line, T_WORD, 2, &lst);
make_token(line + 7, T_PIPE, 1, &lst);
```


<br>


## token ADT 해제

```c
#include "token.h"

void	del_t_token(void *content);
```

**설명**

- `t_token` 자료형이 연결리스트 node의 멤버 변수 `void *content` 안에 저장되어 있다. 
- 함수 내부에서 `t_token` 자료형으로 형 변환
- `t_token` 구조체 멤버 변수 `str` 메모리 해제 후 `content` 해제


**사용예시**

```c
t_list	*lst;

ft_lstclear(&lst, del_t_token);
```

---------------
+ tokenization 과정을 진행할 때 어떻게 활용하는지에 대해 다른 페이지에 작성 예정