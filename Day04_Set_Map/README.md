# Day 04: `std::set`, `std::map`, `std::unordered_map` (연관 컨테이너)

## 🎯 학습 목표
1. 트리 기반(`set`, `map`: $O(\log N)$)과 해시 기반(`unordered_set`, `unordered_map`: 평균 $O(1)$)의 차이와 선택 기준을 이해한다.
2. 빈도수 카운팅, 양방향 매핑, 이터레이터(`begin()`, `prev(end())`)를 활용한 최솟값/최댓값 동시 관리를 익힌다.

---

## ⚡ 핵심 문법 치트시트

| 컨테이너 | 특징 | 시간 복잡도 | 주요 활용처 |
| :--- | :--- | :--- | :--- |
| **`set<T>`** | 중복 불가, 자동 오름차순 정렬 | 탐색/삽입/삭제 $O(\log N)$ | 중복 제거 + 정렬 상태 유지, 최솟값/최댓값 동시 조회 |
| **`multiset<T>`** | **중복 허용**, 자동 오름차순 정렬 | 탐색/삽입/삭제 $O(\log N)$ | 중복 원소가 있는 이중 우선순위 큐 (BOJ 7662) |
| **`map<K, V>`** | 키 기준 자동 오름차순 정렬 | 탐색/삽입/삭제 $O(\log N)$ | 키 순서대로 순회가 필요할 때 |
| **`unordered_map<K, V>`** | 정렬 안 됨 (해시 테이블) | 평균 $O(1)$ (최악 $O(N)$) | 단순 빈도수 카운팅, 문자열 $\leftrightarrow$ 번호 매핑 |

---

## 🏆 KOI 실전 필수 코드 패턴

### 1. 존재 여부 확인 & 빈도수 카운팅
```cpp
// 존재 여부 확인: m[key]로 조회하면 없는 키가 0으로 자동 생성되므로 count()나 find() 사용!
if (um.find("apple") != um.end()) { /* 존재함 */ }
if (s.count(x)) { /* 존재함 (0 또는 1 반환) */ }

// 빈도수 카운팅 및 범위 기반 순회
map<string, int> freq;
freq["book"]++; 
for (const auto& [name, cnt] : freq) { // C++17 구조적 바인딩
    cout << name << ": " << cnt << '\n';
}
```

### 2. `set` / `multiset`에서 최솟값과 최댓값 동시 접근 (BOJ 21939, 7662)
```cpp
set<pair<int, int>> s; // {난이도, 문제번호}
int min_val = s.begin()->second;        // 가장 작은 원소
int max_val = prev(s.end())->second;    // 가장 큰 원소 (*s.rbegin() 과 동일)

// ⚠️ multiset에서 값으로 지우면(ms.erase(val)) 해당 값이 모두 삭제됨!
// 하나만 지우려면 반드시 이터레이터로 삭제해야 함:
auto it = ms.find(val);
if (it != ms.end()) ms.erase(it);
```
