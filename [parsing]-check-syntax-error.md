# [parsing] 1-2.check syntax error

> `check_syntax.c`, `check_type.c`

Assignees: [@jeongmin](https://github.com/mingxoxo) <br>
관련 PR: [#44](https://github.com/mingxoxo/minishell/pull/44)

---------

token으로 이루어진 단방향 연결리스트는 이후 이진 트리 형태로 변경한다. <br>
이진 트리 형태로 변경하기 전에 syntax error를 검사한다.

### 검사 기준

1. 괄호가 올바른 짝을 이루고 있는가?
    - `)(` , `(()` , `)()` , `))` 와 같은 경우는 올바르지 않음
    - error message: `minishell: syntax error: invalid parenthesis pair`

2. redirection( `T_IO` ) 뒤에 file명( `T_WORD` )이 입력되었는가?
    - error message: `minishell: syntax error: redirection file does not exist`

3. 괄호 chunk가 `&&`, `||` 의 앞 또는 뒤에 위치하는가?
    - 괄호 앞 뒤는 괄호를 하나의 chunk로 보고 검사를 진행한다.
    - `(( cmd ))` , `()` , `(())` 와 같은 경우는 올바르지 않음
    - error message : `minishell: syntax error: invalid parenthesis position`

4. dsv( `&&`, `||`, `|` )라면 dsv 기준 왼쪽 오른쪽에 cmd가 입력되었는가?
    - error message
        - `minishell: syntax error: &&`
        - `minishell: syntax error: ||`
        - `minishell: syntax error: |`

5. cmd가 하나 이상 들어왔는가?
    - 스페이스만 들어왔을 경우, 또는 redirection만 입력될 경우는 올바르지 않음
    - error message : `minishell: syntax error: command not found`
    
---------

각 기준은 번호 순서대로 우선순위를 가진다. <br>
따라서 먼저 검사되는 기준에 부합하지 않을 경우, 그에 해당하는 에러 메시지를 출력하고 새로운 입력을 받게 된다.

subject에서 요구하는 괄호는 &&, || 의 우선순위를 표현하는 것에 의의가 있다고 생각해서 3번에 대한 검사 기준을 설정해두었다.

그리고 bash에서는 cmd가 존재하지 않는 redirection만 들어온 입력의 경우에도 실행되지만, 우리의 minishell에서는 syntax error로 처리했다.