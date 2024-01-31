# 05‐1 빠른 CPU를 위한 설계 기법
<details>
# 1. 클럭

- 컴퓨터 부품들은 '클럭(Clock) 신호(Hz단위)'에 맞춰 움직임.

ex) 클럭의 "똑딱똑딱" 주기에 맞춰 레지스터에서 다른 레지스터로 데이터가 이동하거나, ALU에서 연산이 수행되거나, CPU가 명령어를 읽음.

- CPU는 '명령어 사이클' 흐름에 맞춰 명령어를 실행.


* Hz :  1초에 클럭이 반복되는 횟수

ex) 클럭이 1초에 100번 반복 => 100Hz 

ex) 4.9GHz => 클럭이 1초에 49억번 반복


- 클럭을 필요 이상으로 높이면 발열이 심해짐 

- 클럭 속도 이외에 성능향상은 코어수를 늘리거나 스레드 수를 늘림



***
# 2. 코어 

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fq5LTp%2Fbtsq5XiD4WP%2FW0AOg9wAtwCKlJiZBbRz1k%2Fimg.png)

- 명령어를 (해석, 인출, 실행)하는 하드웨어 부품
- 코어가 하나면 싱글코어, 여러개면 멀티코어 CPU 또는 멀티코어 프로세서 라고 함.
- 연산속도는 코어수에 꼭 비례하지는 않음.

***

# 3. 스레드 

- 명령어 실행 흐름의 단위
- CPU에서 사용하는 개념 : 하드웨어적 스레드 
- 프로그램에서 사용하는 개념 : 소프트웨어적 스레드 



## 3-1. 하드웨어적 스레드

- 하나의 코어가 동시에 처리하는 명령어 단위
- 논리 프로세서라고도 부름 
- 하나의 코어가 여러개의 명령어를 동시에 처리할 수 있는 CPU를 멀티 스레드 (프로세스, CPU)라고 함

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FXDfed%2FbtsqZ1NzW8x%2FiUKwrUgVe5QHmzvOA0Ikk1%2Fimg.png)
ex)하나의 코어가 동시에 하나의 명령어 처리 = 1코어 1스레드 CPU


## 3-2. 멀티스레드 프로세서
- 하나의 코어로 여러 명령어를 동시 처리
- 멀티 스레드 프로세서의 핵심 : 레지스터

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FehGlzA%2FbtsqZDseKyi%2FRYeXlKs4ijQNZ73DbnUCG0%2Fimg.png)


## 3-3. 소프트웨어적 스레드
- 하나의 프로그램에서 독립적으로 실행되는 단위
- 프로그램 언어나 운영체제에서의 스레드

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbJxvMl%2FbtsqZuI55UR%2F9RfnI2SP94yn7AmiDN2kN1%2Fimg.png)


ex) 워드 프로그램에서 사용자로부터 입력받은 내용을 화면에 보여줌 + 내용이 맞춤법에 맞는지 검사 + 수시로 저장 
-> 이 기능들을 각각의 스레드로 만들면 동시에 실행 가능.

+) 1코어 1스레드 CPU(하드웨어적 스레드)도 소프트웨어적 스레드를 멀티 스레드로 만들 수 있음


***

- 코어 : 명령어를 실행할 수 있는 '하드웨어 부품'
- 스레드 : '명령어를 실행하는 단위'
- 멀티코어 프로세서 : 하나의 CPU에 (명령어를 실행할 수 있는)코어가 두개 이상 있는 CPU
- 멀티스레드 프로세서 : 하나의 코어에서 명령어를 동시에 여러개 실행할 수 있는 CPU
</details>

