## 13-1 교착 상태란

<details>

### 교착상태 🚗🚓🚕
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/f0185c0b-860c-4225-a041-2f99cf67332d)
* 이미지 처럼 일어나지 않을 사건을 기다리며 무한히 대기하는 현상을 뜻합니다. <br>

* 완벽하진 않지만 비슷한 예시를 들자면 👀
  * 진수 : 다영님이 과제 끝나면 나도 과제 시작해야지
  * 현빈 : 진수님이 끝내면 나도 시작해야지,
  * 수연 : 현빈님이 끝내고 깃에 올리면 그때 시작해야지,
  * 준수 : 수연님이 끝내면 참고해서 시작해야지
  * 다영 : 준수님이 과제 끝내면 참고해서 과제 끝내야지.. 
  * 수지 : 나는 나만의 길을 간다. ⛏

위 예시에선 아무도 과제를 하지 않게되는 **교착상태**가 일어나게 됩니다.
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/ce7a89cd-e282-4053-b026-d41ff07bb3d7)

---

### 서로 자원을 원하는 상황 => 교착상태 🚨
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/c5fc94f2-a992-4540-bd09-aa28f91c1aec)

---

### 자원 할당 그래프 💬 <br>

다양한 상황에서 이 같은 교착 상태가 발생하는데 어떤 상황에서 교착 상태인지 판단하기 어렵습니다. <br>
자연어도 어려운데 코드로 작성되어 있으면 더 판단이 어렵습니다. <br>
_**방금 저희 팀원 이미지 예시로 이해가 편하지 않았나요?**_ <br>
그래서 우리는 이 처럼 교착상태를 확인하려구 그래프를 그립니다. <br>
이를 **자원 할당 그래프**라고 합니다.

<br>

### 표현 방법

1. 프로세스는 원으로, 자원의 종류는 사각형으로 표현한다. <br>
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/189ce441-cd15-4f95-b817-1e9a69ca3037)
2. 사용할 수 있는 자원의 개수를 자원 사각형에 점으로 표기한다. <br>
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/ab10d0f4-eaf8-477e-aff2-991b956402cb)
3. 프로세스가 자원을 할당 받아 사용중이라면 자원에서 프로세스를 향해 화살표를 표기한다. <br>
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/bf03a440-92d5-44d7-a641-e6704fc589ee)
4. 프로세스가 어떤 자원을 기다리고 있다면 프로세스에서 자원으로 화살표 표기. <br>
![image](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/96505736/e5795afc-e144-45ba-818f-8a637f98aa0d)

* 앞서 저희 팀원 예시를 이미지화 한것처럼 확인할 수 있습니다. <br>
* 그럼 이제 그래프 그리는 법은 알았는데 그럼 어떻게 교착 상태를 판단하느냐? <br>

### 교착 상태가 발생하는 4가지 조건 🔍

1. **상호배제**　  :　한 프로세스가 사용하는 자원을 다른 프로세스가 사용할 수 없는 상태.
2. **점유와 대기** :　자원을 할당 받은 상태에서 다른 자원을 할당 받기를 기다리는 상태.
3. **비선점** 　　 :　어떤 프로세스도 다른 프로세스의 자원을 강제로 못 뺏는 상태.
4. **원형 대기**　 :　프로세스들이 원의 형태로 자원을 대기하는 상태.

* 위 네가지 모두 만족하면 교착 상태가 발생할 수 있습니다.

</details>