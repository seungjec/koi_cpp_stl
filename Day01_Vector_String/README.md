# Day 01: `std::vector` & `std::string` (동적 배열, 문자열 파싱)

## 🎯 학습 목표
1. 가변 배열 `vector`의 선언, 초기화 및 구간 조작(`reverse`, `swap`, `count`)을 익힌다.
2. 문자열 `string`의 한 줄 입력(`getline`), 탐색(`find`), 치환(`replace`), 부분 문자열(`substr`), 형변환(`stoi`)을 자유롭게 다룬다.
3. **KOI 필수 기법:** 좌표 압축(`sort` → `unique` → `erase` → `lower_bound`) 패턴을 완벽히 암기한다.

---

## ⚡ 핵심 문법 치트시트

### 1. `std::vector` 및 `<algorithm>` 기초

| 문법 | 설명 | 시간 복잡도 |
| :--- | :--- | :--- |
| `vector<int> v(n, 0);` | 크기 `n`, 모든 값 `0`으로 초기화 | $O(N)$ |
| `v.push_back(x)` / `v.pop_back()` | 맨 뒤 원소 삽입 / 삭제 | 평균 $O(1)$ |
| `count(v.begin(), v.end(), val)` | 구간 내 `val`의 개수 반환 | $O(N)$ |
| `reverse(v.begin() + i, v.begin() + j)` | `[i, j)` 구간 원소 순서 뒤집기 (`j` 미포함 주의) | $O(N)$ |
| `swap(v[i], v[j])` | 두 변수의 값 교환 | $O(1)$ |

### 2. `std::string` 문자열 조작

| 문법 | 설명 | 시간 복잡도 |
| :--- | :--- | :--- |
| `getline(cin, s);` | 공백 포함 한 줄 전체 입력 (`cin >> n` 뒤에는 `cin.ignore()` 필수) | $O(N)$ |
| `s.find("key", pos)` | `pos` 위치부터 `"key"` 탐색 (없으면 `string::npos` 반환) | $O(N \times M)$ |
| `s.replace(pos, len, "new")` | `pos`부터 `len` 길이를 `"new"`로 치환 | $O(N)$ |
| `s.substr(pos, len)` | `pos`부터 `len` 길이만큼 잘라 새 문자열 반환 | $O(\text{len})$ |
| `stoi(s)` / `stoll(s)` | 문자열을 `int` / `long long` 정수로 변환 | $O(N)$ |

---

## 🏆 KOI 실전 필수 코드 패턴: 좌표 압축 (BOJ 18870)
수 범위가 $-10^9 \sim 10^9$처럼 매우 클 때, 값의 대소 관계만 유지한 채 $0 \sim N-1$ 인덱스로 압축하는 기법입니다.

```cpp
vector<int> origin = {2, 4, -10, 4, -9};
vector<int> comp = origin; // 1. 원본 복사

sort(comp.begin(), comp.end()); // 2. 오름차순 정렬
comp.erase(unique(comp.begin(), comp.end()), comp.end()); // 3. 중복 제거

for (int x : origin) {
    // 4. 압축된 좌표(인덱스) 조회: O(log N)
    int idx = lower_bound(comp.begin(), comp.end(), x) - comp.begin();
    cout << idx << ' '; // 출력: 2 3 0 3 1
}
```

---

## ⚠️ 자주 하는 실수 체크
* `reverse(v.begin() + a, v.begin() + b)`는 **`b`번째 인덱스를 포함하지 않는 반열린 구간 `[a, b)`**입니다. 1-based 문제에서 `i`번부터 `j`번까지 뒤집으려면 `v.begin() + i - 1, v.begin() + j`를 넘겨야 합니다.
* `s.find()`의 반환값은 부호 없는 정수(`size_t`)이므로 반드시 `!= string::npos`로 비교하세요.
