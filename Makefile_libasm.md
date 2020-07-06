# Makefile 
libasm은 어셈블리 언어로 작성한 .s 파일들을 소스로 라이브러리 파일을 만드는게 목적임.
<br>.s파일은 ```nasm -f macho64 [.s파일]``` 로 같은 이름의 .o파일을 만들 수 있음.
<br>libasm.a 라이브러리는 결국 .o 파일들을 ```ar rcs [libasm.a] [오브젝트파일들]``` 로 만들 수 있음.
<br>여기까지만 하면 목표는 끝. 근데 테스트해보기 위해 main 이 들어간 .c파일을 gcc해주는 것도 귀찮기 때문에!
<br>```gcc -Wall -Werror -Wextra -L. -lasm -o [실행파일명] [소스파일]``` 도 규칙을 정해준다.
<br> 
<br>```SRCS		=	ft_strlen.s ft_strcmp.s ft_strcpy.s ft_write.s ft_read.s ft_strdup.s```
>이번 소스는 .c 가 아닌 .s 파일들이다.

```OBJS		=	$(SRCS:.s=.o)```
>오프젝트는 소스들의 .s를 .o 로 바꾼것

```BONUS_SRCS	=	ft_atoi_base_bonus.s ft_list_size_bonus.s ft_list_push_front_bonus.s```
```                             ft_list_remove_if_bonus.s ft_list_sort_bonus.s```
>보너스 소스 따로 구분해주고

```BONUS_OBJS	=	$(BONUS_SRCS:.s=.o)```
> 오브젝트 역시 따로 구분

```NA			=	nasm```
>nasm으로 .s 파일을 .o 파일로 변환 시킬것임 

```NA_FLAGS	=	-f macho64```
> nasm 사용시 '-f' 로 어떤 포맷으로 변환시킬지 정할 수 있음! OS에 따라 다름. 우린 macho64 포맷을 사용함.

```FLAGS 		=	-Wall -Werror -Wextra```
> gcc 플래그 옵션

```NAME		=	libasm.a```
> ar rcs 로 빌드할 라이브러리의 이름은 libasm.a

```TEST		=	test```
> gcc로 만들 실행파일 test

```TEST_BONUS	=	test_bonus```
> gcc로 만들 실행파일 test_bonus

```%.o:			%.s```
<br>				```$(NA) $(NA_FLAGS) $<```
>.s와 같은 이름의 .o 확장자 파일을 만드는 규칙! nasm -f macho64 로 하되, 그 뒤에오는 $< 는 지금 들어온 %.s 파일 하나를 뜻함!
<br>즉, .s파일 하나당 그 이름과 해당하는 .o 파일이 생성되는것! 

```all:			$(NAME)```
> 우리의 목표는 $(NAME), 즉 libasm.a 를 완성하는것!

```$(NAME):		$(OBJS)```
<br>				```ar rcs $(NAME) $(OBJS)```
>ar rcs 로 라이브러리를 빌드할거야. 이름은 $(NAME) 즉 libasm.a 그리고 이를 구성할 오브젝트 파일들은 $(OBJS)야.

```clean:```
<br>				```rm -rf $(OBJS) $(BONUS_OBJS)```
>오브젝트 파일들과 보너스 오브젝트들을 제거

```fclean:			clean```
<br>				```rm -rf $(NAME) $(BONUS) $(TEST) $(TEST_BONUS)```
>생성된 라이브러리파일, 오브젝트, 보너스오브젝트, 테스트파일, 보너스테스트파일제거

```re:				fclean $(NAME)```
> 싹다 지우고 다시 빌드!

```test:			$(NAME)```
<br>				```gcc $(FLAGS) -L. -lasm -o $(TEST) main.c```
<br>				```./$(TEST) < Makefile```
>스크립트라고 보면됨.. 

```bonus:			$(OBJS) $(BONUS_OBJS)```
<br>				```ar rcs $(NAME) $(OBJS) $(BONUS_OBJS)```
>보너스 파일들 포함해서 라이브러리 만들기..ar rcs libasm .o파일들 보너스 .o파일들

```test_bonus:		bonus```
<br>				```gcc $(FLAGS) -L. -lasm -o $(TEST_BONUS) main_bonus.c```
<br>				```./$(TEST_BONUS)```
>

```.PHONY:			clean fclean re test bonus test_bonus```
>