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

Make는 단순히 명령어를 저장해놓는 것만이 아니라 변경된 파일만 다시 빌드    
Make = 빌드 과정을 자동화하고 필요한 부분만 다시 빌드하도록 도움  

make clean  
빌드 과정에서 생성된 파일을 삭제하기 위한 규칙을 보통 만들어 놓음  
```
clean:  
	rm -f *.o app  
```
make clean 하면  

main.o  
my_sum.o  
app  
등을 삭제  

소스 파일 .c 자체를 삭제하는 것이 아니라 빌드 결과물을 정리하는 용도로 사용하는 게 일반적  

### 로그(Log)
프로그램이나 시스템에서 발생한 이벤트와 상태를 기록한 정보  
ex)  
2026-10-07 13:10:02 login success  
2026-10-07 13:11:15 database connection failed  
2026-10-07 13:12:01 server started  

로그를 남기면  
```
문제 발생
   ↓
로그 확인
   ↓
원인 추적
```
을 할 수 있음  

로그의 종류  
예를 들어 서버에서 접속 기록, 에러 기록, 인증 기록, 시스템 상태  
등을 기록할 수 있음  

### 서버(Server)
서버는 특별한 컴퓨터라는 뜻이라기보다  
다른 프로그램이나 클라이언트의 요청을 받아 서비스를 제공하는 역할을 하는 프로그램/시스템을 의미  
```
클라이언트
    ↓ 요청
서버
    ↓
데이터 처리
    ↓
응답
```
웹 서버라면  
```
브라우저
   ↓ HTTP Request
웹 서버
   ↓
HTTP Response
```

### 서버와 클라이언트
이 둘은 역할에 따른 개념  

Client  
→ 서비스를 요청  

Server   
→ 서비스를 제공  

ex)  
Android 앱 → Client  
백엔드 서버 → Server  
DB 서버 → Server  

하나의 컴퓨터가 상황에 따라 서버와 클라이언트 역할을 모두 할 수도 있음   

### 가상화(Virtualization)
하나의 물리적인 컴퓨터 자원을 여러 개의 가상 컴퓨터처럼 나눠서 사용하는 기술  
```
물리 서버
├── VM 1
├── VM 2
└── VM 3
```
각 VM은 자신만의 운영체제를 실행할 수 있음  
중간에 Hypervisor라는 계층이 가상 머신과 하드웨어 자원을 관리  

### 가상 머신(VM)
VM은 말 그대로 가상으로 만들어진 컴퓨터  
```
Windows
   ↓
Virtual Machine
   ↓
Ubuntu
```
하나의 PC에서 Windows와 Ubuntu를 각각 독립적인 환경처럼 실행할 수 있음  
각 VM마다 운영체제 전체가 들어갈 수 있음 -> 비교적 무거움  

### 컨테이너
애플리케이션과 실행에 필요한 환경을 묶어서 격리된 환경에서 실행하는 기술  
```
물리 컴퓨터
    ↓
Host OS
    ↓
Container Runtime
    ↓
┌────────┐ ┌────────┐
│ App A  │ │ App B  │
└────────┘ └────────┘
```
VM  
→ 각각 별도의 Guest OS  

Container  
→ Host OS의 커널을 공유하면서 프로세스를 격리  


  | VM | Container
-- | -- | --
OS | VM마다 Guest OS | 커널 공유
무게 | 상대적으로 무거움 | 상대적으로 가벼움
시작 속도 | 상대적으로 느림 | 빠른 편
격리 | 강한 편 | 프로세스 수준의 격리

"OS 전체를 가상화" → VM  
"애플리케이션 실행 환경을 격리" → Container  

### 클라우드 컴퓨팅
클라우드는 서버나 저장공간 등의 IT 자원을 네트워크를 통해 필요할 때 사용하는 방식  

### IaaS / PaaS / SaaS
+ IaaS  
Infrastructure as a Service  
서버, 저장공간, 네트워크 같은 인프라를 제공  
ex) 가상 서버, 스토리지, 네트워크  
+ PaaS  
Platform as a Service  
개발자가 애플리케이션을 만들고 실행할 수 있는 플랫폼/환경을 제공  
운영체제나 런타임 같은 것을 서비스 제공자가 관리하고 개발자는 애플리케이션 개발에 집중할 수 있음  
+ SaaS  
Software as a Service  
완성된 소프트웨어를 서비스로 제공   
ex) 웹 기반 이메일, 온라인 문서 서비스, 온라인 협업 프로그램   

IaaS → 서버를 빌림  
PaaS → 개발 환경을 빌림  
SaaS → 프로그램을 사용함  

### REST API
앱과 서버가 데이터를 주고받을 때 API를 사용할 수 있음  
```
Android 앱
   ↓
GET /users/10
   ↓
서버
   ↓
JSON
   ↓
Android 앱
```
REST는 웹의 HTTP 특성을 활용해서 리소스를 URI로 표현하고 HTTP 메서드 등으로 조작하는 방식  
ex)  
```
GET    /users/10
→ 사용자 조회

POST   /users
→ 사용자 생성

PUT    /users/10
→ 사용자 정보 수정/교체

DELETE /users/10
→ 사용자 삭제
```

### REST에서 리소스
REST에서는 무엇을 다루는지가 중요  
ex)  
/users  
/products  
/orders  
이런 것이 리소스를 나타내는 URI가 될 수 있음  

동작은 HTTP 메서드로 표현  
GET    → 조회  
POST   → 생성  
PUT    → 수정/교체  
DELETE → 삭제  

URI       → 무엇을 대상으로 하는가  
HTTP Method → 무엇을 하려는가  
