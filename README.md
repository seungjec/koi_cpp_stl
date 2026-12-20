# 🏆 정보올림피아드(KOI) 대비 C++ STL 1주일 완성 가이드 (백준 60선)

본 프로젝트는 정보올림피아드(KOI) 알고리즘 수업 대비를 위해 **C++ 표준 템플릿 라이브러리(STL)의 핵심 컨테이너와 알고리즘 헤더를 7일 안에 완벽히 숙달**하고, 실전 문제 구현 속도를 극대화하는 것을 목표로 합니다.

---

## 📂 프로젝트 디렉터리 구조
최상위 폴더 아래에 **6개 핵심 카테고리(Day 1 ~ Day 6)**와 **종합 복습(Day 7)** 폴더를 두고, 각 문제별로 독립된 폴더에서 `input.txt` / `output.txt`를 통해 로컬 테스트를 수행합니다.

```text
KOI_CPP_STL/
├── .vscode/
│   ├── tasks.json                  # MSYS2 UCRT64 g++ (-std=c++20) 빌드 설정 (Ctrl+Shift+B)
│   └── launch.json                 # gdb 디버거 및 문제 폴더 기준 실행 설정 (F5)
├── README.md                       # [현재 파일] 전체 가이드라인, 7일 커리큘럼 및 진행 현황
├── PROBLEMS_60.md                  # 백준(BOJ) 핵심 60선 상세 체크리스트
├── Day01_Vector_String/            # 1일차: std::vector & std::string (10문제)
│   ├── README.md                   # Day 01 핵심 문법 요약 및 치트시트
│   ├── P01_BOJ_10807/              # 문제별 독립 폴더
│   │   ├── README.md               # 문제 분석, 접근법, 시간복잡도, 회고
│   │   ├── main.cpp                # 풀이 소스 코드
│   │   ├── input.txt               # 예제 입력
│   │   └── output.txt              # 실행 결과 출력
│   └── ...
├── Day02_Stack_Queue_Deque/        # 2일차: 선형 자료구조 (10문제)
├── Day03_Priority_Queue/           # 3일차: 우선순위 큐 / 힙 (10문제)
├── Day04_Set_Map/                  # 4일차: 연관 컨테이너 (10문제)
├── Day05_Algorithm_Sort_Search/    # 5일차: 정렬 및 이분 탐색 (10문제)
├── Day06_Graph_STL/                # 6일차: 그래프 탐색과 STL 결합 (10문제)
└── Day07_Final_Review/             # 7일차: 오답 복습 및 실전 모의 테스트
```

---

## 🎯 학습 목표 및 3대 원칙
1. **구현 원리보다 '사용법'과 '시간 복잡도(Big-O)'에 집중:** 내부 자료구조의 복잡한 구현보다 각 함수의 인자, 반환값, 시간 복잡도를 정확히 익혀 적재적소에 꺼내 쓰는 연습을 합니다.
2. **대회 표준 환경 적응:** 입출력 가속과 `#include <bits/stdc++.h>` 헤더 활용을 습관화합니다.
3. **체계적인 문제 관리:** 모든 문제는 `PXX_BOJ_문제번호` 폴더에서 독립적으로 실행·디버깅하고, 풀이 후 핵심 아이디어를 해당 폴더의 `README.md`에 기록합니다.

---

## 📅 7일 완성 커리큘럼 및 과정별 목표
첨부된 [**C++ STL 핵심 백준 60선**](PROBLEMS_60.md)을 하루 1개 과정(10문제)씩 6일간 학습하고, 마지막 7일차에 오답과 심화 문제를 복습합니다.

| 일차 | 과정 폴더명 | 핵심 주제 | 과정별 학습 목표 | 대상 문제 수 |
| :--- | :--- | :--- | :--- | :---: |
| **Day 1** | `Day01_Vector_String` | `std::vector`, `std::string` | • 가변 배열 조작 및 문자열 파싱(`getline`, `find`, `substr`, `stoi`)<br>• **KOI 필수 기법:** 좌표 압축(`sort` → `unique` → `erase`) 숙달 | 10문제<br>(`B5`~`G5`) |
| **Day 2** | `Day02_Stack_Queue_Deque` | `stack`, `queue`, `deque` | • 괄호 유효성 검증(VPS) 및 큐/원형 큐 시뮬레이션<br>• **KOI 핵심 패턴:** 단조 스택(Monotonic Stack) $O(N)$ 최적화 확립 | 10문제<br>(`S4`~`G4`) |
| **Day 3** | `Day03_Priority_Queue` | `priority_queue` (힙) | • 최대 힙 / 최소 힙 변환 및 `struct cmp` 커스텀 비교 연산자 작성<br>• 두 개의 힙(최대+최소 힙) 동시 운용 및 그리디 스케줄링 | 10문제<br>(`S3`~`G2`) |
| **Day 4** | `Day04_Set_Map` | `set`, `map`, `unordered_map` | • 트리 기반($O(\log N)$)과 해시 기반($O(1)$) 컨테이너의 선택 기준 확립<br>• 양방향 매핑, 빈도수 카운팅, 이터레이터(`prev`, `begin`) 조작 | 10문제<br>(`S5`~`G4`) |
| **Day 5** | `Day05_Algorithm_Sort_Search` | `<algorithm>` 정렬 & 이분 탐색 | • 람다식 다중 조건 정렬 및 `stable_sort`, `next_permutation` 완전탐색<br>• **KOI 단골 유형:** `lower_bound`/`upper_bound` 및 매개 변수 탐색 | 10문제<br>(`S5`~`G4`) |
| **Day 6** | `Day06_Graph_STL` | 그래프 탐색 + STL 결합 | • `vector` 인접 리스트, `queue` BFS, `priority_queue` 다익스트라 정형화<br>• Multi-source BFS 및 진입 차수(`indegree`) 기반 위상 정렬 구현 | 10문제<br>(`S3`~`G3`) |
| **Day 7** | `Day07_Final_Review` | 종합 복습 및 오답 정복 | • 1~6일차 미해결 문제 및 골드(`G5`~`G2`) 핵심 문제 재풀이<br>• 나만의 실전 STL 치트시트 및 자주 하는 실수 체크리스트 완성 | 복습 및<br>모의 테스트 |

---

## 🔄 일일 표준 학습 루틴 (권장 2.5 ~ 3.5시간)
1. **문법 요약 확인 (20분):** 해당 일차 폴더(`DayXX_...`)의 `README.md`를 읽고 핵심 함수와 시간 복잡도를 숙지합니다.
2. **기초 문제 워밍업 (40분):** 1번~4번(브론즈~실버 하위) 문제를 빠르게 풀며 기본 문법을 손에 익힙니다.
3. **핵심/심화 문제 풀이 (1.5~2시간):** 5번~10번(실버 상위~골드) 문제를 스스로 설계해 풉니다. 30분 이상 막히면 핵심 알고리즘 키워드만 참고 후 재도전합니다.
4. **회고 기록 (15분):** 문제 폴더의 `README.md`에 풀이 아이디어, 시간 복잡도, 실수한 포인트를 기록합니다.

---

## 🛠️ 개발 환경 및 표준 코드 템플릿
* **컴파일러 / 디버거:** MSYS2 UCRT64 `g++.exe` (`-std=c++20`) / `gdb.exe`
* **VS Code 단축키:**
  * `Ctrl + Shift + B`: 현재 열린 `main.cpp` 빌드
  * `F5`: 빌드 후 디버깅 실행 (현재 문제 폴더의 `input.txt`를 자동으로 읽고 `output.txt`에 출력)

### 📌 모든 문제의 기본 시작 코드 (`main.cpp`)
로컬PC에서만 `LOCAL_TEST` 매크로가 정의되므로, 아래 코드를 수정 없이 그대로 제출할 수 있습니다.

```cpp
#include <iostream>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

#ifdef LOCAL_TEST
    if (freopen("input.txt", "r", stdin) == nullptr) return 1;
    freopen("output.txt", "w", stdout);
#endif

    // 여기에 풀이 코드를 작성하세요.

    return 0;
}
```

---

## 📊 전체 진도 체크리스트
- [ ] **Day 1 (`Day01_Vector_String`):** 10 / 10 완료
- [ ] **Day 2 (`Day02_Stack_Queue_Deque`):** 10 / 10 완료
- [ ] **Day 3 (`Day03_Priority_Queue`):** 10 / 10 완료
- [ ] **Day 4 (`Day04_Set_Map`):** 10 / 10 완료
- [ ] **Day 5 (`Day05_Algorithm_Sort_Search`):** 10 / 10 완료
- [ ] **Day 6 (`Day06_Graph_STL`):** 10 / 10 완료
- [ ] **Day 7 (`Day07_Final_Review`):** 오답 복습 및 최종 점검 완료
