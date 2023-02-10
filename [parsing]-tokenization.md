# [parsing] 1-1.tokenization
> `token.c` `arr.c` `libft/lst*.c`

Assignees: [@jeongmin](https://github.com/mingxoxo) <br>
관련 PR : [#33](https://github.com/mingxoxo/minishell/pull/33)
 
---------

**토큰화** (tokenization)는 입력으로 받아온 문자열 형태의 데이터를 **해석할 수 있는 token**으로 만드는 과정이다.

아래의 구조체 struct s_token을 사용하여 토큰화를 진행하였다.
token 구조체는 생성될 때 `libft`에 구현된 연결리스트 `node`의 `content`에 저장된다.

## 구조체 정보

```c
typedef struct s_token
{
	t_ttype	type;
	char	*str;
}	t_token;
```

- `enum e_token_type` ( `t_ttype` ) 정보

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

처음에는 `enum e_token_type`에서 실제로 사용될 수 있는 `token`에 대한 정보만 남겨두려고 했는데 <br>
코드를 작성하다 보니 이후에 쓰이는 경우가 생겨 필요한 모든 `token type`을 추가해서 총 9개가 되었다.

구조체를 활용하는 부분은 [이곳](https://github.com/mingxoxo/minishell/wiki/token-ADT)에 자세히 작성해두었다.

<br>

## 구현 과정

토큰화를 진행할 때 구조체 리스트를 어떤 방법으로 생성할 지에 대해 굉장히 고민이 많았다. 팀원과 함께 같이 상의하면서 배열을 활용하기로 했다.<br>
입력 문자열 `str`과 동일한 크기의 `int` 배열 `arr`을 사용하여 각 문자에 해당하는 `token type`을 매기는 방식이다. 

<br>

**토큰화 과정 예시**

처음에는 어떤 식으로 구현해야 할지 감이 잡히지 않아서, bash 메뉴얼과 이미 하신 다른 분들의 parsing 과정 아이디어를 많이 찾아보았다.<br>
token type을 나누는 과정을 조금 참고하여 아래 그림과 같이 type을 매기도록 진행하였다.

<img src="https://user-images.githubusercontent.com/44529556/218168172-562f4f55-ddb5-4350-ad8b-b6926671234c.jpg" width="500">

<br>
<br>

token type을 매길 때 사용하는 함수는 이후에 재사용하기 때문에 함수 포인터를 활용했다.

<br>

검사하는 token에 대한 정보들은 다음과 같이 Norm을 고려하여 const 배열로 선언해주었다. symbol에서 작성된 순서대로 우선순위가 높다. 여기서는 `“`이 우선순위가 가장 높게 되어있다.

cust_idx에서 십의 자리는 `enum e_token_type` 에 정의된 type을 의미하고, 일의 자리는 symbol의 길이 확인용으로 아래와 같이 사용하였다.

```c
const char	symbol[12][3] = {"\"", "\'", "&&", "||", "(", ")", \
				 "<<", "<", ">>", ">", "|", " "};
const int	cust_idx[] = {50, 52, 41, 43, 30, 32, \
			      21, 22, 23, 24, 10, 60};
// len = cust_idx % 10 % 2 + 1;
```

<br>

배열을 cust_idx에 맞게 다 채우고 나면 따옴표 처리를 진행했다. 따옴표로 감싸는 문자열에 대해서는 해석되지 않도록 모두 `T_WORD` type으로 채워주었다.

<br>

그리고 나서 만들어진 `int` 배열을 바탕으로 단방향 연결리스트를 만들어준다. <br>
만들 때 단방향 연결리스트의 `head`를 생성해두어서 `head`는 있고 `tail`은 없는 구조로 되어있다.

단방향 연결리스트의 각 `node`의 `token` 정보는 앞에서 본 구조체 형태처럼 `type`과 그에 해당하는 문자열(`str`)이 동적할당되어 들어있게 된다.