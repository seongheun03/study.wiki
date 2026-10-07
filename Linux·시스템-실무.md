### Linux
운영체제의 커널을 중심으로 하는 오픈소스 운영체제 계열  
```
사용자
 ↓
Shell / 응용 프로그램
 ↓
System Call
 ↓
Linux Kernel
 ↓
Hardware
```

### Shell
사용자와 운영체제 사이에서 명령을 해석하고 실행해주는 프로그램  
ls  
cd Projects   
mkdir test  
rm file.txt  
이런 명령을 입력하면 Shell이 해석해서 적절한 작업을 수행  

대표적인 Shell  
bash  
zsh   
sh 

### 기본 Linux 명령 
pwd 현재 위치 출력  
ls 현재 디렉터리의 파일/디렉터리 확인  
ls -a 숨김 파일까지 보기  
ls -l 자세한 정보 보기  
ls -la 둘을 같이  
cd 디렉터리 이동 ex) cd Projects  
cd .. 한 단계 위  
cd ~ 홈 디렉터리   
mkdir 디렉터리 만듦  
rm 파일 삭제  
rm -r 디렉터리와 내부 파일까지 삭제  

### Linux의 "모든 것은 파일"
Linux에서 매우 중요한 개념  
일반 파일뿐만 아니라  
디렉터리  
장치  
파이프   
소켓  
등도 파일 인터페이스를 통해 다뤄지는 경우가 많음  

### Linux 파일 권한
ls -l 결과가  
-rwxr-xr--  
처럼 나온다고 하면  
- 일반 파일이라는 의미
그 다음 9개가 권한
rwx  -> 소유자  
r-x  -> 그룹  
r--  -> 기타 사용자  

권한의 의미  
r → read  
w → write  
x → execute   

숫자로 표현하면  
r = 4  
w = 2   
x = 1  

rwx = 4 + 2 + 1 = 7  
r-x = 4 + 0 + 1 = 5  
r-- = 4  

따라서 rwxr-xr-- 는 754  

### chmod
권한 변경  
ex)  
chmod 755 script.sh  

소유자 → rwx  
그룹   → r-x  
기타   → r-x  
으로 변경됨  

### 프로세스 확인
ps 또는 ps aux  
실행 중인 프로세스 정보를 볼 수 있음  
top이나 htop으로 실시간 상태를 볼 수도 있음  

### 환경 변수
프로그램 실행에 필요한 환경 정보를 저장하는 변수  
대표적으로  
PATH   
HOME  
USER  
등이 있음    

### PATH 
사용자가 gcc 라고 입력했을 때 시스템이 여러 디렉터리를 찾아서 gcc 실행 파일을 찾는 데 활용하는 환경 변수  
예를 들어 PATH에  
/usr/bin  
/usr/local/bin  
등이 들어 있을 수 있음  

그래서 현재 디렉터리에 있는 프로그램을 실행할 때는  
./program  
이라고 쓰는 경우가 있음  
. 은 현재 디렉터리를 의미  

### 파일 디스크립터(File Descriptor)
Linux에서 파일을 열면 운영체제가 그 파일을 식별하기 위한 정수 번호를 프로세스에 줌   
이것을 파일 디스크립터, FD라고 함  

ex)  
int fd = open("test.txt", O_RDONLY);  
open()이 성공하면  
fd = 3  
같은 값이 반환될 수 있음  

프로그램은 이후 이 fd를 이용해서 파일을 읽고 씀  

### 표준 파일 디스크립터
프로세스가 시작될 때 기본적으로 사용하는 세 가지  
0 → stdin  
1 → stdout  
2 → stderr  

stdin  
표준 입력  
보통 키보드에서 들어오는 입력  

stdout  
표준 출력  
보통 터미널 화면에 정상적인 출력이 표시  

stderr  
표준 오류 출력  
오류 메시지를 출력하는 데 사용  

stdout과 stderr를 나누는 이유  
예를 들어 프로그램이  
정상 결과  
오류 메시지  
를 둘 다 출력한다고 하면   

둘을 같은 통로로 보내면 처리하기 불편함  
따라서 출력 방향도 각각 따로 바꿀 수 있음  

### 리다이렉션(Redirection)
터미널의 기본 입출력 방향을 다른 곳으로 바꾸는 것  
```
>
```
표준 출력을 파일로 보냄  

echo hello > out.txt  
터미널 화면으로 나오던 결과가 out.txt에 저장  
그리고 >는 기존 파일 내용이 있으면 덮어씀  
```
>>
```
파일의 뒤에 추가  
echo hello >> out.txt   
기존 내용은 유지하고 뒤에 추가  

### 입력 리다이렉션 
프로그램의 표준 입력을 파일에서 받도록 할 수 있음  
program < input.txt  
원래 키보드에서 입력받던 것을  
```
input.txt
 ↓
stdin
 ↓
program
```
형태로 바꿈  

### stderr 리다이렉션
표준 오류는 FD가 2 따라서   
program 2> error.txt  
라고 하면  
stderr → error.txt    
로 보낼 수 있음  
stdout은 그대로 터미널에 남음  

### stdout + stderr
둘 다 파일로 보내고 싶으면 셸 문법을 사용할 수 있음  
대표적인 형태  
program > result.txt 2> error.txt  
그러면  
stdout → result.txt  
stderr → error.txt  
가 됨  

둘을 하나의 파일로 합치는 형태  
program > all.txt 2>&1   
의미는  
stdout → all.txt  
stderr → stdout이 가리키는 곳  
이므로 결과적으로 둘 다 all.txt로 감  

### 파이프 |
한 프로그램의 표준 출력을 다른 프로그램의 표준 입력으로 연결  
ls | grep txt  
```
ls
 ↓ stdout
파이프
 ↓ stdin
grep txt
```
즉 ls의 결과가 화면에 바로 나오는 것이 아니라 grep으로 전달  
```
프로그램 A
   ↓ stdout
  pipe
   ↓ stdin
프로그램 B
```

>  → 파일로   
|  → 다른 프로그램으로  

### fork()
Linux에서 하나의 프로세스가 새로운 프로세스를 생성할 때 대표적으로 fork()를 사용  
pid_t pid = fork();  
fork()가 호출되면 기존 프로세스를 기반으로 자식 프로세스가 생성  

fork의 반환값
  
부모 프로세스
자식 프로세스의 PID를 반환받음  

자식 프로세스  
0을 반환받음  

실패  
-1을 반환할 수 있음  

즉   
```
if (pid == 0) {
    // child
}
else if (pid > 0) {
    // parent
}
else {
    // error
}
```

fork 후 코드  
ex)  
```
printf("A\n");

fork();

printf("B\n");
```
fork() 이후에는 부모와 자식이 각각 뒤의 코드를 실행  
따라서  
A  
B  
B  
처럼 출력  

### exec()
exec() 계열 함수는   
현재 프로세스에서 실행 중인 프로그램을 다른 프로그램으로 교체하는 역할  
예를 들어 셸이 ls를 실행  
```
Shell
 ↓
fork()
 ↓
Child Process
 ↓
exec()
 ↓
ls 프로그램 실행
```
이런 구조를 생각할 수 있음  

exec()는 새로운 프로세스를 만드는 함수가 아니라, 현재 프로세스의 프로그램 이미지를 다른 프로그램으로 바꾸는 것  

### wait()
부모가 자식 프로세스가 끝날 때까지 기다릴 수도 있음  
wait(NULL);  
```
부모
 ↓
wait()
 ↓
자식 실행
 ↓
자식 종료
 ↓
부모 계속 실행
```
이런 식  

### 좀비 프로세스
자식 프로세스가 종료됐는데 부모가 종료 상태를 수거하지 않으면 좀비 프로세스(Zombie Process) 상태가 될 수 있음  
```
자식 종료
 ↓
종료 정보가 남아 있음
 ↓
부모가 wait() 등으로 수거하지 않음
 ↓
Zombie
```
실행은 끝났지만 종료 상태 등의 정보가 프로세스 테이블에 남아 있는 상태  

### 고아 프로세스
반대로 자식이 살아 있는데 부모가 먼저 종료하는 경우  
자식은 고아 프로세스(Orphan Process)가 됨  
Linux에서는 이후 적절한 다른 프로세스가 그 자식의 새로운 부모 역할을 맡음  

### 시그널(Signal)
프로세스에 전달되는 비동기적인 이벤트 알림/소프트웨어 인터럽트의 일종  
ex)  
```
프로세스
   ↑
 SIGTERM
 SIGKILL
 SIGINT
```
같은 신호를 받을 수 있음  

 SIGINT
보통 터미널에서  
Ctrl + C  
를 누를 때 발생  
프로세스에게 인터럽트를 요청하는 용도로 사용  

SIGTERM  
프로세스에게  
정상적으로 종료해 달라  
라고 요청하는 대표적인 시그널  
프로세스가 처리할 수 있음  

SIGKILL  
프로세스를 강제로 종료  

중요한 점  
SIGKILL은 일반적인 방식으로 프로세스가 처리하거나 무시할 수 없음  

대표 명령  
kill -9 PID  
여기서 9가 SIGKILL  

### GCC
GNU Compiler Collection  
C 프로그램을 컴파일할 때 대표적으로 사용  
hello.c 가 있으면  
gcc hello.c -o hello  
하면 hello라는 실행 파일을 만들 수 있음  
실행 -> ./hello  

-c 옵션  
gcc -c hello.c  하면  
hello.o 가 만들어 짐  
-c는 링크하지 않고 컴파일 단계까지만 수행하는 옵션이라고 이해  

여러 파일을 컴파일하는 경우  
main.c  
my_sum.c  
가 있으면  

각각 컴파일  
gcc -c main.c  
gcc -c my_sum.c  

둘을 연결  
gcc -o app main.o my_sum.o  

### 컴파일과 링크
컴파일
```
소스 코드
   ↓
오브젝트 파일 
```

링크
```
오브젝트 파일
+
라이브러리
 ↓
실행 파일
```

### 정적 라이브러리
정적 라이브러리는 대표적으로  
libxxx.a 형태를 사용  

예를 들어  
```
my_sum.o
   ↓
libsum.a
```
라는 라이브러리가 있으면  

프로그램이 my_sum()을 사용한다면  
gcc main.o -L. -lsum -o app  

처럼 링크할 수 있음  

```
-L.    → 현재 디렉터리에서 라이브러리 검색
-lsum  → libsum.a 또는 관련 라이브러리 사용
```

### 동적 라이브러리
동적 라이브러리는 보통  
libxxx.so 형태  

ex)  
libcal.so  
프로그램이 실행될 때 이 라이브러리를 필요로 할 수 있음  
```
main.o
  +
libcal.so
  ↓
실행 파일

실행
  ↓
libcal.so 필요
```
정적 라이브러리와 달리 라이브러리 코드가 실행 파일에 완전히 복사되는 방식이 아니라   
실행 시 공유 라이브러리를 로드해서 사용하는 구조  

### 정적 vs 동적 라이브러리
```
정적
.c
 ↓
.o
 ↓
libsum.a
 ↓
링크
 ↓
실행 파일에 필요한 코드 포함
```

```
동적
.c
 ↓
.o
 ↓
libsum.so
 ↓
실행 파일
 ↓
실행할 때 .so 연결
```

### Make와 Makefile
소스 파일이 많아지면 매번  
gcc -c main.c  
gcc -c my_sum.c  
gcc -o app main.o my_sum.o  
를 직접 입력하기 불편함   
-> make 사용  
Makefile에 빌드 방법을 적어놓고 make만 실행  


ex)  
Makefile  
```
app: main.o my_sum.o
	gcc -o app main.o my_sum.o

main.o: main.c
	gcc -c main.c

my_sum.o: my_sum.c
	gcc -c my_sum.c

clean:
	rm -f *.o app
```
