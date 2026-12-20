# Day 03: `std::priority_queue` (우선순위 큐 / 힙)

## 🎯 학습 목표
1. 최대 힙(Max Heap)과 최소 힙(Min Heap)의 선언 문법을 정확히 암기한다.
2. 구조체(`struct cmp`)를 활용한 커스텀 정렬 우선순위 큐를 작성할 수 있다.
3. **KOI 핵심 기법:** 정렬 + 힙 결합 그리디(보석 도둑, 강의실 배정)와 두 개의 힙(가운데를 말해요) 패턴을 익힌다.

---

## ⚡ 핵심 문법 치트시트

| 용도 | 선언 문법 | 시간 복잡도 |
| :--- | :--- | :--- |
| **최대 힙 (기본값)** | `priority_queue<int> pq;` | 삽입/삭제 $O(\log N)$, 조회(`top`) $O(1)$ |
| **최소 힙** | `priority_queue<int, vector<int>, greater<int>> pq;` | 삽입/삭제 $O(\log N)$, 조회(`top`) $O(1)$ |
| **커스텀 비교 힙** | `priority_queue<T, vector<T>, cmp> pq;` | 삽입/삭제 $O(\log N)$ |

---

## 🏆 KOI 실전 필수 코드 패턴

### 1. 사용자 정의 비교 구조체 (`struct cmp`) (BOJ 11286)
⚠️ **`std::sort`와 부등호 방향이 반대**입니다! `operator()`가 `true`를 반환할 때 `a`가 `b`보다 **뒤로(아래로)** 밀려납니다. 즉, **`b`가 우선순위가 높을 조건**을 적습니다.

```cpp
struct cmp {
    bool operator()(int a, int b) {
        if (abs(a) != abs(b)) return abs(a) > abs(b); // 절댓값이 작은 것이 top
        return a > b; // 절댓값이 같다면 실제 값이 작은 것이 top
    }
};
priority_queue<int, vector<int>, cmp> pq;
```

### 2. 두 개의 힙으로 실시간 중앙값 구하기 (BOJ 1655)
* `max_pq` (왼쪽 절반, 작은 수들 중 최댓값)와 `min_pq` (오른쪽 절반, 큰 수들 중 최솟값)를 유지합니다.
* **규칙 1:** `max_pq.size() == min_pq.size()` 이면 `max_pq`에 삽입, 아니면 `min_pq`에 삽입.
* **규칙 2:** `max_pq.top() > min_pq.top()` 이면 두 `top` 원소를 서로 교환.
* 항상 `max_pq.top()`이 현재까지의 중앙값이 됩니다.

---

## ⚠️ 자주 하는 실수 체크
* **정수 오버플로우:** 카드 정렬하기(1715), 파일 합치기 3(13975)처럼 원소를 계속 합치는 문제에서는 누적 합이 `int` 범위($2 \times 10^9$)를 초과하므로 반드시 `long long`을 사용하세요.
