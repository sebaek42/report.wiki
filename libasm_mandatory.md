# Mandatory part 
> 어셈블리 언어로 ft_strlen, ft_strcpy, ft_strcmp, ft_write, ft_read, ft_strdup 을 만들어야 한다.

## 공통 부분
레지스터 종류: rax, rbx, rcx, rdx, rsi, rdi, rsp, rbp
> rax: 데이터 전송 및 연산 후의 결과 값을 잠시 저장!곱셈이나 나눗셈엔 반드시 사용해야함
<br> rbx: 메모리에 저장되어 있는 데이터의 주소를 저장하거나 전송 및 연산에 사용된다.
<br> rcx: 반복문이나 문자 스트링 같은 명령어를 수행할 때 반복횟수 저장하는 카운터로 사용되기도, 전송 및 연산에 사용되기도함.
<br> rdx: rax와 함께 곱셈이나 나눗셈 등 일부 명령에 필수적으로 사용되기도 하고 기타 연산 및 전송에 사용된다.
<br> rsi: 번지의 간접지정에 사용된다. 문자열 처리 명령에 있어서는 메모리로부터 데이터를 전송하기 위한 출발지 주소 지정에 사용된다. 예) cmp BYTE [rsi + rcx], 0  
<br> rdi: 번지의 간접 지정에 사용된다. 문자열 처리 명령에 있어서는 레지스터나 메모리로부터 메모리로 데이터를 전송하거나 비교할 때 목적지 주소를 지정할 때 사용한다.
<br> rsp: 스택 내에 가장 최근에 저장된 데이터의 주소를 가리킨다.
<br> rbp: rsp대신 스택 내 데이터를 액세스할 때 사용한다. 혹은 다른 영역의 데이터를 간접 지정하거나 전송 및 연산에도 사용한다.

1비트 레지스터: CF(carry flag) SF(sign flag) ZF(zero flag) OF(overflow flag)
<br>
<br> 점프 커맨드: jmp, je, jne, js, jns, jg, jge, jl, jle, ja, jb
> jmp: 무조건 분기
<br> je(jump if equal): cmp로 두 값을 비교했을때 같다면 원하는 레이블로 점프하는 명령어
<br> jne(jump if not equal): cmp로 두 값을 비교했을때 같지않다면 원하는 레이블로 점프하는 명령어
<br> js(jump if signed): SF가 1(음수)로 세팅되어있다면 점프
<br> jns(jump if not signed): SF가 0(양수)이면 점프
<br> jg(jump if greater): 부호있는 비교에 따르는 점프. cmp r1, r2 시 r1 > r2 면 점프
<br> jge(jump if greater or equal): 부호있는 비교에 따르는 점프. cmp r1, r2 시 r1 >= r2 면 점프
<br> jl(jump if less): 부호있는 비교에 따르는 점프. cmp r1, r2 시 r1 < r2 면 점프
<br> jle(jump if less or equal): 부호있는 비교에 따르는 점프. cmp r1, r2 시 r1 <= r2 면 점프
<br> ja(jump if above): 부호없는 비교에 따르는 점프. cmp r1, r2 시 r1 > r2 면 점프
<br> jb(jump if below): 부호없는 비교에 따르는 점프. cmp r1, r2 시 r1 < r2 면 점프

오퍼랜드: push, pop, mov, add, sub, inc, dec, and, xor, mul, div
>push, pop: 스택에 넣었다가 빼기. pop [reg] 으로 레지스터에 스택의 값을 저장해줄 수 있음.
<br>rbp같은 예약된 레지스터를 사용하려면 사용전에 스택에 푸시해 놓음으로 다 사용후 나중에 기존의 값을 pop해주는게 필요함
<br>mov [reg], [value]
<br>add [dest], [value]
<br>sub [dest], [value]
<br>inc [reg]
<br>dec [reg]
<br>and [dest], [reg]
<br>xor [dest], [reg]
<br>mul [reg] ; reg = reg * rax
<br>div [reg] ; reg = reg / rax

함수: call, syscall
> jump 는 해당 위치로 가라. call은 해당 위치로 갔다가 다시 돌아와라! 여기서 해당위치는 직접만든 레이블(?)
<br> syscall 은 이미 정의된 함수 호출! 정의된 레지스터에 매개변수값이 저장된다. 이건 일일이 외우지 못하므로 정리된 표를 참고해야 한다. ```https://cccding.tistory.com/7```
<hr>

>```section .text```
<br>```global``` [_파일명]
<br>[_파일명:]
<br>```[명령어] [레지스터]``` 혹은 ```[명령어] [레지스터], [레지스터]```
<hr>

## ft_strlen
> int ft_strlen(char \*str) : str 문자열의 길이 반환

<br>```section.text```
<br>```global _ft_strlen```
<br>
<br>```_ft_strlen:```
<br>``` xor rax, rax``` rax레지스터 값 0으로 초기화 
<br>``` jmp compare``` compare 레이블로 점프
<br>```increment:``` increment 레이블
<br>``` inc rax``` rax의 값 1증가
<br>```compare:``` compare 레이블
<br>``` cmp BYTE [rdi + rax], 0``` rdi + rax 의 값을 메모리 주소로 써서 해당 주소에 위치한 값을 바이트단위로 0과 비교
<br>``` jne increment``` cmp한 결과 0과 같다면 밑으로 내려감. 0이 아니라면 increment레이블로 점프
<br>```done:```
<br>``` ret``` ft_strlen 호출한 부분으로 리턴

## ft_strcmp
>int ft_strcmp(char const *s1, char const *s2) : s1과 s2문자열 비교, s1 크면 1 작으면 -1 같으면 0 리턴

