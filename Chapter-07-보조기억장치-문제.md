# 작성자 : 강준수

***
Q1. 다음 중 공부를 제대로 한 사람(들)은 누구 일까요?

```
현빈 : 플래시 메모리의 가장 작은 단위는 cell이고, cell들이 모여 page, page가 모여 plane, plane이 모여 block, block이 모여 die가 구성됩니다.
수연 : 플래시 메모리에서 읽기, 쓰기, 삭제는 page 단위에서 이루어집니다.
다영 : 하드 디스크에서 데이터가 저장되는 요소는 헤드 입니다.
진수 : 플래시 메모리에서 유효한 페이지들만 새 블록으로 복사하여 기존 블록을 삭제하는 방식으로 쓰레기 값을 정리하는데, 이를 가비지 컬렉션이라고 합니다.
수지 : 하드 디스크의 데이터 접근 시간은 크게 탐색 시간, 회전 지연, 전송 시간으로 나뉩니다.
```
<details>
<summary>
정답
</summary>
진수, 수지

플래시 메모리의 단위는 cell -> page -> block -> plane -> die 입니다.   
플래시 메모리에서 읽기, 쓰기는 페이지 단위, 삭제는 블록 단위로 이루어집니다.    
하드 디스크에서 데이터가 저장되는 요소는 플래터 입니다.   

</details>


***

Q2. 다음 그림에서 1~6의 빈칸을 채워주세요.

```
TLC, 짧다, 길다, 비싸다, 싸다, SLC, QLC
```
<img width="447" alt="image" src="https://github.com/goorm-study-ALs/for_study_Algorithm/assets/108870712/7010c198-4d10-4bc7-8174-403612560ec8">

<details>
<summary>
정답
</summary>
<img width="455" alt="image" src="https://github.com/goorm-study-ALs/for_study_Algorithm/assets/108870712/f0c5781a-74e1-469e-8cd6-f389aff0c213">


</details>

***
Q3. 다음 빈칸을 채워주세요.
1. (      )란 데이터의 안전성, 높은 성능을 위해 여러개의 물리적 보조기억장치를 하나의 논리적 보조기억장치 처럼 사용하는 기술입니다.
2. RAID( )에선 오류를 검출하고 복구 하기 위한 (        )용도의 저장 장치를 '따로' 사용합니다.


<details>
<summary>
정답
</summary>
RAID, 4, 페리티

</details>

***


Q4. 다음 RAID와 관한 설명 중 옳은 것은?
```
1. RAID0은 데이터를 단순히 병렬적으로 분산하여 저장하는 방식입니다.
2. RAID7은 서로 다른 두개의 패리티를 두는 방식입니다.
3. RAID를 구성하면 보조기억장치를 영구히 사용할 수 있습니다.
4. RAID3는 페리티를 분산하여 저장하는 방식입니다.
```
<details>
<summary>
정답
</summary>
1.

RAID6는 서로 다른 두개의 패리티를 두는 방식입니다.

RAID를 구성해도 보조기억장치는 수명이 유한하기 떄문에 영구히 사용할 수는 없습니다.   

RAID 5는 페리티를 분산하여 저장하는 방식입니다.

</details>

***

Q5. 다음은 어떤 RAID 레벨에 대한 그림일까요?
```
RAID 0,RAID 1, RAID 2 , RAID 3, RAID 4, RAID 5, RAID 6
```

![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/108870712/cfb3389e-0742-482c-a670-78338a7024f6)

<details>
<summary>
정답
</summary>
RAID 5

</details>
