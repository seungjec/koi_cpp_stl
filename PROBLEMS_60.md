# 🏆 정보올림피아드(KOI) 대비 C++ STL 핵심 백준 60선

- **목표:** C++ STL의 핵심 컨테이너와 알고리즘 헤더를 완벽히 숙달하여 실전 문제 구현 속도 극대화
- **난이도 표기:** solved.ac 기준 (브론즈 `B`, 실버 `S`, 골드 `G`)
- **공통 필수 템플릿:** 모든 소스 코드의 `main()` 함수 시작 부분에 아래 입출력 가속 코드를 습관화하세요.
  ```cpp
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  ```

---

## 1. `std::vector` & `std::string` (동적 배열, 문자열 파싱)
> **학습 목표:** 가변 배열 조작, 문자열 처리, 좌표 압축(`sort` → `unique` → `erase`) 기법 숙달

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `B5` | [10807번: 개수 세기](https://acmicpc.net/problem/10807) | `vector` 입력 및 `std::count` 활용 |
| - [ ] | 2 | `B2` | [10811번: 바구니 뒤집기](https://acmicpc.net/problem/10811) | 구간 뒤집기 `std::reverse(v.begin() + i, v.begin() + j)` |
| - [ ] | 3 | `B2` | [10813번: 공 바꾸기](https://acmicpc.net/problem/10813) | 원소 교환 `std::swap` |
| - [ ] | 4 | `B5` | [2743번: 단어 길이 재기](https://acmicpc.net/problem/2743) | `std::string` 기본 입출력 및 `.length()` |
| - [ ] | 5 | `B2` | [1152번: 단어의 개수](https://acmicpc.net/problem/1152) | `getline` 및 공백 기준 문자열 분리 |
| - [ ] | 6 | `S5` | [2941번: 크로아티아 알파벳](https://acmicpc.net/problem/2941) | `string::find` 및 `string::replace` |
| - [ ] | 7 | `S5` | [1543번: 문서 검색](https://acmicpc.net/problem/1543) | `string::find(str, pos)`를 이용한 인덱스 점프 탐색 |
| - [ ] | 8 | `S2` | [18870번: 좌표 압축](https://acmicpc.net/problem/18870) | **KOI 필수 기법:** `sort` → `unique` → `erase` → `lower_bound` |
| - [ ] | 9 | `G5` | [17609번: 회문](https://acmicpc.net/problem/17609) | 투 포인터 및 부분 문자열(`substr`) 비교 |
| - [ ] | 10 | `G5` | [5430번: AC](https://acmicpc.net/problem/5430) | 문자열 파싱(`stoi`) 및 뒤집기 플래그 최적화 |

---

## 2. `std::stack` & `std::queue` & `std::deque` (선형 자료구조)
> **학습 목표:** 괄호 매칭, 시뮬레이션, 단조 스택(Monotonic Stack) 개념 확립

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `S4` | [10828번: 스택](https://acmicpc.net/problem/10828) | `stack` 기본 멤버 함수(`push`, `pop`, `top`, `empty`, `size`) |
| - [ ] | 2 | `S4` | [10845번: 큐](https://acmicpc.net/problem/10845) | `queue` 기본 멤버 함수(`front`, `back` 포함) |
| - [ ] | 3 | `S4` | [10866번: 덱](https://acmicpc.net/problem/10866) | `deque` 양방향 삽입/삭제(`push_front`, `pop_back` 등) |
| - [ ] | 4 | `S4` | [9012번: 괄호](https://acmicpc.net/problem/9012) | 스택을 이용한 유효성 검증(VPS) 기초 |
| - [ ] | 5 | `S4` | [2164번: 카드2](https://acmicpc.net/problem/2164) | 큐 시뮬레이션 기본 패턴 |
| - [ ] | 6 | `S4` | [11866번: 요세푸스 문제 0](https://acmicpc.net/problem/11866) | 원형 큐 동작을 `queue` 회전으로 구현 |
| - [ ] | 7 | `S2` | [1874번: 스택 수열](https://acmicpc.net/problem/1874) | 스택의 LIFO 특성을 활용한 수열 생성 시뮬레이션 |
| - [ ] | 8 | `S2` | [10799번: 쇠막대기](https://acmicpc.net/problem/10799) | **KOI 기출:** 스택 크기(`size()`)를 활용한 레이저 절단 카운팅 |
| - [ ] | 9 | `G5` | [2493번: 탑](https://acmicpc.net/problem/2493) | **KOI 기출:** `stack<pair<int, int>>` 기반 단조 스택 입문 |
| - [ ] | 10 | `G4` | [17298번: 오큰수](https://acmicpc.net/problem/17298) | 단조 스택을 통한 $O(N)$ 최적화 표준 문제 |

---

## 3. `std::priority_queue` (우선순위 큐 / 힙)
> **학습 목표:** 최대/최소 힙 변환, `pair` 및 구조체 커스텀 비교 연산자(`operator()`) 작성

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `S2` | [11279번: 최대 힙](https://acmicpc.net/problem/11279) | 기본 `priority_queue<int>` 사용법 |
| - [ ] | 2 | `S2` | [1927번: 최소 힙](https://acmicpc.net/problem/1927) | `priority_queue<int, vector<int>, greater<int>>` 선언 |
| - [ ] | 3 | `S1` | [11286번: 절댓값 힙](https://acmicpc.net/problem/11286) | 사용자 정의 비교 구조체(`struct cmp`) 구현 연습 |
| - [ ] | 4 | `S3` | [2075번: N번째 큰 수](https://acmicpc.net/problem/2075) | 메모리 제한 하에서 크기 $N$의 최소 힙 유지하기 |
| - [ ] | 5 | `G4` | [1715번: 카드 정렬하기](https://acmicpc.net/problem/1715) | 허프만 코딩 원리(가장 작은 두 원소 합치기) |
| - [ ] | 6 | `G4` | [13975번: 파일 합치기 3](https://acmicpc.net/problem/13975) | `long long` 자료형과 최소 힙 결합 |
| - [ ] | 7 | `G5` | [11000번: 강의실 배정](https://acmicpc.net/problem/11000) | 정렬 + 종료 시간 기준 최소 힙 스케줄링 |
| - [ ] | 8 | `G2` | [1655번: 가운데를 말해요](https://acmicpc.net/problem/1655) | **최대 힙 + 최소 힙** 두 개를 맞물려 실시간 중앙값 추적 |
| - [ ] | 9 | `G4` | [7662번: 이중 우선순위 큐](https://acmicpc.net/problem/7662) | 두 개의 힙과 동기화 배열(또는 `multiset`) 활용 |
| - [ ] | 10 | `G2` | [1202번: 보석 도둑](https://acmicpc.net/problem/1202) | **KOI 필수 유형:** 정렬과 최대 힙을 결합한 그리디 알고리즘 |

---

## 4. `std::set` & `std::map` & `unordered_map` (연관 컨테이너)
> **학습 목표:** 트리 기반 탐색($O(\log N)$) vs 해시 기반 탐색($O(1)$) 선택 기준 및 이터레이터 조작

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `S5` | [10815번: 숫자 카드](https://acmicpc.net/problem/10815) | `set` 또는 `unordered_set` 존재 여부 판별 |
| - [ ] | 2 | `S4` | [14425번: 문자열 집합](https://acmicpc.net/problem/14425) | 문자열 키 검색 및 `.find() != .end()` 패턴 |
| - [ ] | 3 | `S5` | [7785번: 회사에 있는 사람](https://acmicpc.net/problem/7785) | `set<string, greater<string>>` 내림차순 정렬 및 `erase` |
| - [ ] | 4 | `S4` | [1620번: 나는야 포켓몬 마스터 이다솜](https://acmicpc.net/problem/1620) | `unordered_map<string, int>` + `vector<string>` 양방향 매핑 |
| - [ ] | 5 | `S4` | [1764번: 듣보잡](https://acmicpc.net/problem/1764) | 두 집합의 교집합 구하기 및 사전순 출력 |
| - [ ] | 6 | `S4` | [1302번: 베스트셀러](https://acmicpc.net/problem/1302) | `map<string, int>` 빈도수 카운팅 및 범위 기반 `for`문 순회 |
| - [ ] | 7 | `S3` | [9375번: 패션왕 신해빈](https://acmicpc.net/problem/9375) | 카테고리별 개수 집계 후 조합 계산 |
| - [ ] | 8 | `S1` | [2002번: 추월](https://acmicpc.net/problem/2002) | `unordered_map`으로 진입 순서 인덱싱 후 역전 쌍 판별 |
| - [ ] | 9 | `G4` | [21939번: 문제 추천 시스템 Version 1](https://acmicpc.net/problem/21939) | `set<pair<int, int>>`의 `*s.begin()`과 `*prev(s.end())` 활용 |
| - [ ] | 10 | `G5` | [1351번: 무한 수열](https://acmicpc.net/problem/1351) | 배열 크기가 $10^{12}$일 때 `unordered_map`을 활용한 메모이제이션 DP |

---

## 5. `<algorithm>` 정렬 및 이분 탐색 (`sort`, `lower_bound`, `upper_bound`)
> **학습 목표:** 다중 조건 정렬 람다식 작성, 이분 탐색으로 개수 세기 및 매개 변수 탐색

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `S5` | [2751번: 수 정렬하기 2](https://acmicpc.net/problem/2751) | $O(N \log N)$ `std::sort` 기본 |
| - [ ] | 2 | `S5` | [11650번: 좌표 정렬하기](https://acmicpc.net/problem/11650) | `vector<pair<int, int>>`의 기본 사전순 정렬 |
| - [ ] | 3 | `S5` | [10814번: 나이순 정렬](https://acmicpc.net/problem/10814) | 입력 순서를 보존하는 `std::stable_sort` |
| - [ ] | 4 | `S5` | [1181번: 단어 정렬](https://acmicpc.net/problem/1181) | 커스텀 비교 함수(길이 우선 → 사전순) 작성 |
| - [ ] | 5 | `S4` | [1920번: 수 찾기](https://acmicpc.net/problem/1920) | 정렬 후 `std::binary_search` 호출 |
| - [ ] | 6 | `S4` | [10816번: 숫자 카드 2](https://acmicpc.net/problem/10816) | `upper_bound - lower_bound`로 특정 원소 개수 $O(\log N)$ 탐색 |
| - [ ] | 7 | `G5` | [1931번: 회의실 배정](https://acmicpc.net/problem/1931) | **KOI 필수 그리디:** 종료 시간 기준 다중 조건 정렬 |
| - [ ] | 8 | `S3` | [10974번: 모든 순열](https://acmicpc.net/problem/10974) | `do-while` + `std::next_permutation` 완전탐색 |
| - [ ] | 9 | `S2` | [2805번: 나무 자르기](https://acmicpc.net/problem/2805) | **KOI 단골 유형:** 매개 변수 탐색(Parametric Search) 표준 문제 |
| - [ ] | 10 | `G4` | [2110번: 공유기 설치](https://acmicpc.net/problem/2110) | 결정 문제로 변환하는 매개 변수 탐색 심화 |

---

## 6. 그래프 탐색과 STL 결합 (`vector` 인접 리스트, `queue`, `priority_queue`)
> **학습 목표:** 올림피아드 알고리즘의 핵심인 BFS, DFS, 다익스트라를 STL 컨테이너로 정형화

| 완료 | 순번 | 난이도 | 문제 번호 및 제목 | 핵심 활용 포인트 |
| :---: | :---: | :---: | :--- | :--- |
| - [ ] | 1 | `S2` | [1260번: DFS와 BFS](https://acmicpc.net/problem/1260) | `vector<int> adj[N]` 인접 리스트 정렬 및 재귀 DFS / `queue` BFS |
| - [ ] | 2 | `S1` | [2178번: 미로 탐색](https://acmicpc.net/problem/2178) | 2차원 격자(`string` 배열)와 `queue<pair<int, int>>` 최단 거리 BFS |
| - [ ] | 3 | `S3` | [2606번: 바이러스](https://acmicpc.net/problem/2606) | 연결 요소(Connected Component) 탐색 기초 |
| - [ ] | 4 | `S1` | [2667번: 단지번호붙이기](https://acmicpc.net/problem/2667) | **KOI 기출:** 격자 DFS/BFS 결과를 `vector`에 담아 오름차순 정렬 |
| - [ ] | 5 | `G5` | [7576번: 토마토](https://acmicpc.net/problem/7576) | 시작점이 여러 개인 Multi-source BFS |
| - [ ] | 6 | `S1` | [1697번: 숨바꼭질](https://acmicpc.net/problem/1697) | 1차원 상태 공간에서의 최단 시간 BFS |
| - [ ] | 7 | `S2` | [11724번: 연결 요소의 개수](https://acmicpc.net/problem/11724) | 무방향 그래프 전체 순회 |
| - [ ] | 8 | `G4` | [1753번: 최단경로](https://acmicpc.net/problem/1753) | `vector<pair<int, int>>` + 최소 힙 `priority_queue` 다익스트라 표준 |
| - [ ] | 9 | `G5` | [1916번: 최소비용 구하기](https://acmicpc.net/problem/1916) | 다익스트라 알고리즘 반복 숙달 및 경로 비용 계산 |
| - [ ] | 10 | `G3` | [2252번: 줄 세우기](https://acmicpc.net/problem/2252) | 진입 차수(`indegree`) 배열과 `queue`를 결합한 위상 정렬 |
