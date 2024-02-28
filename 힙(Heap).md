# 힙(Heap)
힙은 완전 이진 트리(Complete Binary Tree)의 일종으로, 부모 노드와 자식 노드 간에 특정한 조건을 만족하는 자료구조를 말한다.<br>
_완전 이진 트리란 부모 노드 밑에 자식 노드가 최대 2개까지 있고, 마지막 레벨을 제외한 모든 레벨에 노드가 완전히 채워져 있는 트리 구조를 말한다._
### [트리란?](https://github.com/goorm-study-ALs/for_study_Algorithm/wiki/%ED%8A%B8%EB%A6%AC(Tree))
![스크린샷 2024-02-28 110954](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/75283640/8bbc0e55-59be-4497-b0af-bae432e5d5ac)

## 힙의 종류
힙의 종류는 최대 힙(Max-Heap)과 최소 힙(Min-Heap)이 있다. <br>최대 힙은 모드 부모 노드가 그 자식 노드보다 크거나 같은 값을 갖는 특성을 가진다. 때문에 루트 노드는 전체 힙 중에서 가장 큰 값을 가진다.

![스크린샷 2024-02-28 111843](https://github.com/goorm-study-ALs/for_study_Algorithm/assets/75283640/cb09b7db-6c24-42a4-88dd-56d68a113a40)

반대로 최소 힙은 모든 부모 노드가 자식 노드보다 작거나 같다. 그리고 트리의 루트 노드는 전체 힙 중에서 가장 작은 값을 가진다.