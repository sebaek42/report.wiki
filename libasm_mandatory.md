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
>int ft_strcmp(char const *s1, char const *s2) : s1과 s2문자열 비교, s1 크면 1 작으면 -1 같으면 0 리턴section .text

```global _ft_strcmp```
<br>
<br>```_ft_strcmp:```
<br>　　　　　```xor　　　　　rcx, rcx```　　　　　　　　　　　　　;rcx = 0 으로 세팅. i 의 역할
<br>　　　　　```xor　　　　　rdx, rdx```　　　　　　　　　　　　　;rdx = 0으로 세팅. 1바이트인 dl로 사용하기 전에 0으로 초기화.
<br>　　　　　```cmp	　　　　　rdi, 0```　　　　　　　　　　　　　　;매개변수s1 char*가 널포인터인지
<br>　　　　　```jz	　　　　　check_null```
<br>　　　　　```cmp	　　　　　rsi, 0```　　　　　　　　　　　　　;매개변수 s2 char*가 널포인터인지
<br>　　　　　```jz	　　　　　check_null```
<br>　　　　　```jmp	　　　　　check```　　　　　　　　　　　　　　　;하나씩 비교시작
<br>```check_null:```
<br>　　　　　```cmp	　　　　　rdi, rsi```　　　　　　　　　　　　　;rdi랑 rsi비교! 둘 중 하나는 0이라서 넘어온거니까 BYTE[]비교 필요 없음.
<br>　　　　　```jz	　　　　　equal```
<br>　　　　　```jg	　　　　　greater```
<br>　　　　　```jmp	　　　　　smaller```
<br>```greater:```
<br>　　　　　```mov	　　　　　rax, 1```
<br>　　　　　```ret```
<br>```smaller:```
<br>　　　　　```mov	　　　　　rax, -1```
<br>　　　　　```ret```
<br>```equal:```
<br>　　　　　```mov	　　　　　rax, 0```
<br>　　　　　```ret```
<br>```check:```
<br>　　　　　```cmp	　　　　　BYTE [rdi + rcx], 0```　　　　　　　;BYTE [rdi + rcx] 와 0 비교. 즉, s1[i] == 0 인지 봄.
<br>　　　　　```je	　　　　　last_char```　　　　　　　　　　　　　;0이라면 s2와의 비교를위해last_char 레이블로 이동
<br>　　　　　```cmp	　　　　　BYTE [rsi + rcx], 0```　　　　　　　;BYTE [rsi + rcx] 와 0 비교. 즉, s2[i] == 0 인지 봄.
<br>　　　　　```je	　　　　　last_char```　　　　　　　　　　　　　;0이라면 s1과의 비교를위해last_char 레이블로 이동
<br>　　　　　```jmp	　　　　　compare	```　　　　　　　　　　　　　　;둘다 각자 값이 있다면 그 둘 값을 비교하기 위해 compare레이블로 이동.
<br>```last_char:```
<br>　　　　　```mov	　　　　　dl, BYTE [rdi + rcx]```　　　　　　;rdx레지스터의 1바이트 형태인 dl로 char형 비교 실시. 일단 s1[i]의 값을 dl에 담아줌.
<br>　　　　　```sub	　　　　　dl, BYTE [rsi + rcx]```　　　　　　;dl안에 있는 s1[i] 의 값을 s2[i] 의 값을 빼서 그 결과를 dl에 담아줌
<br>　　　　　```cmp	　　　　　dl, 0```　　　　　　　　　　　　　;값이 같다면 0일 것임! 0과 비교해봄
<br>　　　　　```jz	　　　　　equal```
<br>　　　　　```jg	　　　　　greater```
<br>　　　　　```jl	　　　　　smaller```
<br>```compare:```
<br>　　　　　```mov	　　　　　dl, BYTE [rsi + rcx]```　　　　　　　;rdx레지스터의 8비트 버젼 = 1바이트 =  char 버전으로 s2[i]의 내용을 담아줌
<br>　　　　　```cmp	　　　　　BYTE [rdi + rcx], dl```　　　　　　　;s1[i]와 dl에 있는 s2[i]의 값을 비교!
<br>　　　　　```jne	　　　　　last_char```　　　　　　　　　　　　　;두 내용이 다르다면 last_char로 이동
<br>　　　　　```inc	　　　　　rcx```　　　　　　　　　　　　　　　　　;두 내용이 같으면 i의 값 +1
<br>　　　　　```jmp	　　　　　check```　　　　　　　　　　　　　　　　;check레이블로 가서 각각 0을 만났는지 확인하고 돌아오게끔점프~

## ft_strcpy
> char	　　　\*ft_strcpy(char \*dst, char const \*src) : src의 내용을 dst포인터들이 가리키도록하는 함수

```section .text```
<br>```global _ft_strcpy```
<br>
<br>```_ft_strcpy:```
<br>　　　　　```xor	　　　　　rcx, rcx```　　　　　　　　　;initialize rcx 0, which will work as 'i'
<br>　　　　　```xor	　　　　　rdx, rdx```　　　　　　　　　;initialize rdx 0, will be used register dl which is 1byte(char)
<br>　　　　　```cmp	　　　　　rsi, 0```　　　　　　　　　　;see if rsi is 0, which is checking src if it is null pointer
<br>　　　　　```jz	　　　　　return```　　　　　　　　　　;if it is null pointer, jump to label return
<br>　　　　　```jmp	　　　　　copy```	　　　　　　　　　　　;if it is not, jump to copy label
<br>```increase:```
<br>　　　　　```inc	　　　　　rcx```
<br>```copy:```
<br>　　　　　```mov	　　　　　dl, BYTE [rsi + rcx]```
<br>　　　　　```mov	　　　　　BYTE [rdi + rcx], dl```
<br>　　　　　```cmp	　　　　　dl, 0```
<br>　　　　　```jnz	　　　　　increase```
<br>```return:```
<br>　　　　　```mov	　　　　　rax, rdi```　　　　　　　　　;return value is char pointer of dest, which is rdi
<br>　　　　　```ret```

## ft_write
>ssize_t　　ft_write(int fd, void const *buf, size_t nbyte);
write의 경우 rax값을 불러올 syscall 번호로 지정해준 뒤, syscall 을 사용해서 write를 호출한다. 또한, 오류가 존재하는 경우 errno에 오류 번호를 저장하고 -1을 리턴 해야한다. 
<br>errno에 대한 포인터는 int * __error(void) 함수 (어셈블리에선 extern ___error) 을 통해 받아올 수 있다. 해당 주소값은 call ___error 시 rax에 담기게 된다.

<br>```global _ft_write```
<br>```extern ___error```
<br>```section .text```
<br>
<br>```_ft_write:```
<br>　　　　　```mov　　　　　　　　rax, 0x2000004```　　　　　　　　;syscall number + 0x2000000 to the rax(write = 4)
<br>　　　　　```syscall```　　　　　　　　　　　　　　　　　　　　　　;call write. args passed to rdi(fd), rsi(src), rdx(len)
<br>　　　　　```jc　　　　　　　　error```	　　　　　　　　　　　　　;jump if carry flag = 1. error is transmitted from syscall with carry flag. and rax contains the errno code.
<br>　　　　　```ret```
<br>```error:```
<br>　　　　　```push　　　　　　　　rax```　　　　　　　　　　　　　　;put value of rax to stack(which is errno code)
<br>　　　　　```call　　　　　　　　___error```　　　　　　　　　　　;rax now contains address value of errno
<br>　　　　　```pop　　　　　　　　r8```　　　　　　　　　　　　　　　;put errno code(which was in stack) to r8
<br>　　　　　```mov　　　　　　　　[rax], r8```　　　　　　　　　　　;put r8(errono code) to address of rax(address of errno)
<br>　　　　　```mov　　　　　　　　rax, -1```　　　　　　　　　　　　;put -1 to rax. because write is failed so the program must return -1
<br>　　　　　```ret```

## ft_read
>ssize_t　　ft_read(int fd, void *buf, size_t nbyte);　　
<br>read의경우, rax에 read에 해당하는 시스템콜 넘버인 0x2000003을 넣어준뒤, syscall을 통해 호출할 수 있다. <br>오류 발생시 C플래그가 1로 세팅되고 rax에 errono가 담기게 된다. <br>에러시 리턴값은 -1 이여야 하기 때문에 해당 값을 errono값에 넣어주고 rax에 -1을 담아 리턴할 수 있게끔 작성하는게 포인트.

<br>```global　_ft_read```
<br>```extern　___error```
<br>```section .text```
<br>
<br>```_ft_read:```
<br>　　　　　```mov　　　　rax, 0x2000003```　　　　　　　　;rax에 불러올 시스템콜 번호 부여
<br>　　　　　```syscall```　　　　　　　　　　　　　　　　　　;rax값을 주소로 시스템콜.
<br>　　　　　```jc　　　　　error```　　　　　　　　　　　　　;에러시 캐리플래그 1로 세팅됨. 에러체크
<br>　　　　　```ret```　　　　　　　　　　　　　　　　　　　　;에러가 없다면 그대로 리턴
<br>```error:```
<br>　　　　　```push　　　　rax```　　　　　　　　　　　　　　;rax엔 에러코드가 담긴상태. 이값을 스택에 저장해둠
<br>　　　　　```call　　　　___error```　　　　　　　　　　　;rax에 errono 주소값이 담김
<br>　　　　　```pop　　　　　r8```　　　　　　　　　　　　　　;스택에 있던 에러코드값을 r8에 임시저장
<br>　　　　　```mov　　　　　[rax] r8```　　　　　　　　　　;에러코드값을 errono의 주소값에 접근하여 담아줌
<br>　　　　　```mov　　　　　rax -1```　　　　　　　　　　　;리턴값은 -1이여야하기에 rax에 -1저장
<br>　　　　　```ret```

## ft_strdup
> char \*ft_strdup(char const \*s1);
<br>s1의 문자열을 복사해서 같은 내용의 새로운 문자열포인터를 반환!
<br>문자열의 길이를 재고, 잰 길이만큼 동적할당 해주고, 하나씩 값을 복사해주는 과정이 필요함.

<br>```global _ft_strdup```　　　　　　　　
<br>```extern _malloc```　　　　　　　　
<br>```section .text```　　　　　　　　
<br>　　　　　
<br>```_ft_strdup:```　　　　　　　　
<br>　　　　　```	cmp　　　　　　　　rdi, 0```　　　　　　　　				;들어온 매개변수가 빈문자열이라면 rax값 0 만들어주고 리턴
<br>　　　　　```	jz　　　　　　　　error```　　　　　　　　
<br>```strlen_start:
<br>　　　　　```	xor　　　　　　　　rcx, rcx```　　　　　　　　			;index 카운터 역할해줄 rcx 0으로 초기화
<br>　　　　　```	jmp　　　　　　　　strlen_compare```　　　　　　　　
<br>```strlen_increase:```　　　　　　　　
<br>　　　　　```	inc　　　　　　　　rcx```　　　　　　　　
<br>```strlen_compare:```　　　　　　　　
<br>　　　　　```	cmp　　　　　　　　BYTE [rdi + rcx], 0```　　　　　　　　	;0과 비교시 같으면 다음단계로. 아니면 카운터 증가
<br>　　　　　```	jne　　　　　　　　strlen_increase```　　　　　　　　
<br>```malloc_start:```　　　　　　　　
<br>　　　　　```	inc　　　　　　　　rcx```　　　　　　　　
<br>　　　　　```	push　　　　　　　　rdi```　　　　　　　　
<br>　　　　　```	mov　　　　　　　　rdi, rcx```　　　　　　　　
<br>　　　　　```	call　　　　　　　　_malloc```　　　　　　　　
<br>　　　　　```	cmp　　　　　　　　rax, 0```　　　　　　　　
<br>　　　　　```	jz　　　　　　　　error```　　　　　　　　
<br>　　　　　```	pop　　　　　　　　rsi```　　　　　　　　
<br>　　　　　```	mov　　　　　　　　rdi, rax```　　　　　　　　
<br>```strcpy_start:```　　　　　　　　
<br>　　　　　```	xor　　　　　　　　rcx, rcx```　　　　　　　　
<br>　　　　　```	xor　　　　　　　　rdx, rdx```　　　　　　　　
<br>　　　　　```	jmp　　　　　　　　strcpy_copy```　　　　　　　　
<br>```strcpy_increase:```　　　　　　　　
<br>　　　　　```	inc　　　　　　　　rcx```　　　　　　　　
<br>```strcpy_copy:```　　　　　　　　
<br>　　　　　```	mov　　　　　　　　dl, BYTE [rsi + rcx]```　　　　　　　　
<br>　　　　　```	mov　　　　　　　　BYTE [rdi + rcx], dl```　　　　　　　　
<br>　　　　　```	cmp　　　　　　　　dl, 0```　　　　　　　　
<br>　　　　　```	jnz　　　　　　　　strcpy_increase```　　　　　　　　
<br>　　　　　```	jmp　　　　　　　　return```　　　　　　　　
<br>```error:```　　　　　　　　
<br>　　　　　```	xor　　　　　　　　rax, rax```
<br>　　　　　``` ret```　　　　　　　　
<br>```return:```　　　　　　　　
<br>　　　　　```	mov　　　　　　　　rax, rdi```　　　　　　　　
<br>　　　　　```	ret```　　　　　　　　