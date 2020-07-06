# Assembly(asm) 어셈블리
asm is a low-level programming language for a computer, or other programmable device. 
<br/>Each assembly language is specific to particular computer architecture.
<br/>Assembly language may also be called symbolic machine code.
<br>
<br/>ams은 로우레벨 프로그래밍 언어로, 컴퓨터 혹은 프로그램 가능한 장치에 사용가능하다.
<br/>컴퓨터 구조에 따라 지원가능한 어셈블리언어가 다르다
<br/>어셈블리 언어는 '심볼릭 머신 코드' 라고도 불리운다.<hr>
# Mandatory Part 필수 요소
<br/> 1. library 명은 libasm.a 로 지정.

> ar rc ($NAME) ($OBJS) 에 NAME은 libasm.a 인 것 
<br/> 
<br/> 2. 내가 만든 함수들을 사용하는 main도 포함해서 제출할 것.
<br/>
<br/> 3. 다음의 함수들을 asm으로 제작할것.

> ft_strlen : 문자열의 길이 리턴하는 함수
<br/> ft_strcpy : dst, src를 받고 src의 문자열을 \0을 끝으로 dst에 카피해서 dst를 리턴하는 함수 
<br/> ft_strcmp : s1, s2를 받고 두 문자열을 비교해서 같으면 달라질때 s1 - s2한 값을 리턴. 같으면 0
<br/> ft_write : 값을 써넣을 fd값, 쓸 값의 출처가 될 주소(char \*), 쓸 바이트 수 
<br/> ft_read : 값을 읽어올 fd값, 읽어온 값을 채워넣을 주소(char \*), 읽을 바이트 수
<br/> ft_strdup : 문자열 s1을 받고 동적할당하여 그 값과 동일한 새로운 문자열을 만들어 리턴하는 함수 

<br/> 4. syscall 도중 인터럽트 발생시 에러처리를 적절히 해줄 것
<br>
<br/> 5. errno 값을 적절히 세팅해 줄 것
<br>
<br/> 6. 따라서 extern ___error를 사용할 수 있음.<hr/>

# Bonus Part 보너스 파트
<br>링크드 리스트 함수들

>ft_atoi_base
<br/>ft_list_size
<br/>ft_list_sort
<br/>ft_list_remove_if

<br>