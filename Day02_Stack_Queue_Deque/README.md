# Day 02: `std::stack`, `std::queue`, `std::deque` (선형 자료구조)

## 🎯 학습 목표
1. LIFO(`stack`)와 FIFO(`queue`), 양방향 입출력(`deque`)의 기본 멤버 함수와 시간 복잡도를 익힌다.
2. 괄호 유효성 검사(VPS), 원형 큐 회전 시뮬레이션 패턴을 숙달한다.
3. **KOI 핵심 기법:** **단조 스택(Monotonic Stack)**을 이용해 $O(N^2)$ 탐색을 $O(N)$으로 최적화한다.

---

## ⚡ 핵심 문법 치트시트

| 컨테이너 | 주요 멤버 함수 | 시간 복잡도 |
| :--- | :--- | :--- |
| **`stack<T>`** | `push(x)`, `pop()`, `top()`, `size()`, `empty()` | 모두 $O(1)$ |
| **`queue<T>`** | `push(x)`, `pop()`, `front()`, `back()`, `size()`, `empty()` | 모두 $O(1)$ |
| **`deque<T>`** | `push_front(x)`, `push_back(x)`, `pop_front()`, `pop_back()`, `front()`, `back()`, `d[i]` | 모두 $O(1)$ |

> **🚨 런타임 에러 주의:** 비어 있는 컨테이너에서 `.top()`, `.front()`, `.pop()`을 호출하면 즉시 런타임 에러(Segfault)가 발생합니다. 반드시 `!s.empty()` 조건을 먼저 확인하세요.

---

## 🏆 KOI 실전 필수 코드 패턴

### 1. 단조 스택 (Monotonic Stack) - 오큰수 / 탑 (BOJ 2493, 17298)
자신보다 크거나 작은 가장 가까운 원소를 찾을 때, 필요 없어진 원소를 스택에서 `pop()`하여 각 원소가 최대 1번씩만 들어가고 나오게 만듭니다 ($O(N)$).

```cpp
// 오른쪽에 있으면서 자신보다 큰 가장 가까운 수(오큰수) 찾기
int n; cin >> n;
vector<int> a(n), ans(n, -1);
stack<int> st; // 값이 아닌 '인덱스'를 저장하는 것이 핵심!

for (int i = 0; i < n; ++i) {
    cin >> a[i];
    while (!st.empty() && a[st.top()] < a[i]) {
        ans[st.top()] = a[i];
        st.pop();
    }
    st.push(i);
}
```

### 2. 원형 큐 시뮬레이션 (BOJ 11866)
`K-1`번 앞에서 빼서 뒤로 다시 넣고(`q.push(q.front()); q.pop();`), `K`번째 원소를 제거합니다.
```cpp
for (int i = 0; i < k - 1; ++i) {
    q.push(q.front());
    q.pop();
}
cout << q.front();
q.pop();
```
