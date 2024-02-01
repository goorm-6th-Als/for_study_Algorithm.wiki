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

# 05-2 명령어 병령 처리 기법

<details>

# 명령처 병렬 처리 기법

명령어 병렬 처리 기법은 CPU가 명령어를 동시에 처리하는 방법을 의미한다

명령어 병렬 처리 기법은 명령어 **파이프 라이닝**, **슈퍼스칼라**, **비순차적 명령어 처리** 등이 있다.

---

# 파이프 라이닝

## 명령어가 처리되는 과정

1. 명령어 인출(Instruction Fetch): 명령어 주소를 계산하고 그 주소에 가서 명령어를 가져옴
2. 명령어 해석(Instruction Decode): 어떻게 수행, 행위, 동작시킬지 결정
3. 명령어 실행(Execute Instruction): 연산을 수행
4. 결과 저장(Write Back):  연산 결과를 어디에 저장할 것인지에 대한 동작을 수행

전공책에 따라 처리되는 과정이 다를 수 있습니다.

각 단계가 겹치지만 않으면 CPU는 **각 단계를 통시에 실행 할 수 있다**

<img width="699" alt="스크린샷 2024-02-01 오전 9 14 32" src="https://github.com/goorm-study-ALs/for_study_Algorithm/assets/53739820/b031e023-dbec-4d78-a8c7-3cd84101d4b6">


이러한 모습이 공장 생산 라인과 같이 명령어들을 명령어 파이프라인에 넣고 동시에 처리하는 기법을 명령어 **파이프라이닝** 이라고 한다.

파이프라이닝에서 성능 향상에 실패하는 경우를 파이프라인 위험이라고 한다.

파이프라인 위험에는 **데이터 위험**, **제어 위험**, **구조적 위험** 세 가지가 있다.

- 데이터 위험은 명령어 강 **데이터 의존성**에 의해 발생한다.

- 제어 위험은 주로 분기 등으로 인해 **프로그램 카운터의 갑작스러운 변화**에 의해 발생한다.

- 구조적 위험은 명령어들의 서로 같은 메모리에 접근하때 발생한다. 자원 위험이라고도 불린다.

# 슈퍼스칼라

CPU 내부에 여러 개의 명령어 파이프라인을 포함한 구조를 슈퍼스칼라라고 한다.

파이프라인이 늘어났다고 해서 CPU의 처리 속도가 빨라지지는 않는다.

파이프라인이 증가하는 만큼 위험도 증가하기 때문이다.

<img width="688" alt="스크린샷 2024-02-01 오전 9 16 15" src="https://github.com/goorm-study-ALs/for_study_Algorithm/assets/53739820/9a2414c3-d882-47b1-a21a-0a86297bd945">

# 슈퍼파이프라인

파이프 라인의 한 단계를 세분화 하여 한 클록 당 여러 명령어를 수 할수 있습니다.

![슈퍼파이프라인](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FMkQeV%2FbtrdDxc6B3z%2FAl80JTQ13IFnqNKkwKdcok%2Fimg.png)

# 슈퍼파이프라인 슈퍼스칼라

![슈퍼파이프라인 슈퍼스칼라](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fb3X3Vs%2FbtrdERWyBwW%2FvB8gleNzvyZIhr3jxxbkz1%2Fimg.png)

# 비순차적 명령어 처리

비순차적 명령어 처리는 명령어의 순서가 순처적으로 이루어지지 않는 처리 방법을 뜻합니다.
```
m(1) <- 100
m(2) <- 300
m(3) <- m(1)+m(2)
m(4) <- 100
m(5) <- 200
```
```
m(1) <- 100
m(2) <- 300
m(4) <- 100
m(5) <- 200
m(3) <- m(1)+m(2)
```

위와 같이 명령어가 이동을 하면 m1과 m2의 명령어가 다 처리하는 동안 기다리지 않고, 다른 명령어를 실행시킬 수 있다.

CPU는 어떤 명령어가 데이터 의존성을 가지는 지 판단을 할수 있을 경우, 사용이 가능한 처리 방식이다.

### 이미지 출처
- Ardor IT's Devlog](https://ardor-dev.tistory.com/29#google_vignette)`
</detail>
