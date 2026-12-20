# Day 05: `<algorithm>` 정렬 및 이분 탐색

## 🎯 학습 목표
1. 람다식(Lambda)을 이용한 다중 조건 커스텀 정렬과 `stable_sort`를 익힌다.
2. 정렬된 배열에서 `lower_bound`, `upper_bound`로 원소 위치와 개수를 $O(\log N)$에 구한다.
3. **KOI 핵심 기법:** `next_permutation` 완전탐색과 **매개 변수 탐색(Parametric Search)**을 정형화한다.

---

## ⚡ 핵심 문법 치트시트

| 함수 | 설명 | 시간 복잡도 |
| :--- | :--- | :--- |
| `sort(v.begin(), v.end(), cmp)` | 퀵/힙/삽입 정렬 하이브리드(Introsort) | $O(N \log N)$ |
| `stable_sort(v.begin(), v.end(), cmp)` | 값이 같을 때 기존 입력 순서를 보존 | $O(N \log N)$ |
| `binary_search(v.begin(), v.end(), x)` | 정렬된 구간에 `x` 존재 여부(`bool`) 반환 | $O(\log N)$ |
| `lower_bound(v.begin(), v.end(), x)` | `x` **이상(`>= x`)**이 처음 나오는 이터레이터 | $O(\log N)$ |
| `upper_bound(v.begin(), v.end(), x)` | `x` **초과(`> x`)**가 처음 나오는 이터레이터 | $O(\log N)$ |
| `next_permutation(v.begin(), v.end())` | 다음 사전순 순열로 배열을 바꾸고 `true` 반환 | 1회 호출 $O(N)$ |

---

## 🏆 KOI 실전 필수 코드 패턴

### 1. 람다(Lambda) 커스텀 정렬 (BOJ 1181, 1931)
비교 함수는 **`a`가 `b`보다 앞에 와야 할 때 `true`**를 반환합니다. (`<=` 대신 반드시 `<` 또는 `>` 등 strict weak ordering 사용!)
```cpp
sort(v.begin(), v.end(), [](const string& a, const string& b) {
    if (a.length() != b.length()) return a.length() < b.length(); // 1순위: 길이 오름차순
    return a < b; // 2순위: 사전순 오름차순
});
```

### 2. 순열 완전 탐색 (BOJ 10974)
`next_permutation`은 반드시 **오름차순으로 정렬된 상태**에서 시작해야 모든 경우의 수를 빠짐없이 탐색합니다.
```cpp
vector<int> p = {1, 2, 3, 4};
sort(p.begin(), p.end());
do {
    for (int x : p) cout << x << ' ';
    cout << '\n';
} while (next_permutation(p.begin(), p.end()));
```

### 3. 매개 변수 탐색 (Parametric Search) 표준 템플릿 (BOJ 2805, 2110)
"최댓값의 최솟값" 또는 "최솟값의 최댓값"을 구할 때 결정 문제로 바꾸어 이분 탐색합니다.
```cpp
long long lo = 0, hi = 2000000000, ans = 0;
while (lo <= hi) {
    long long mid = lo + (hi - lo) / 2;
    if (check(mid)) { // mid 조건을 만족하면 더 큰 값 탐색
        ans = mid;
        lo = mid + 1;
    } else {
        hi = mid - 1;
    }
}
```
