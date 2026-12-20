# Day 06: 그래프 탐색과 STL 결합 (DFS, BFS, 다익스트라, 위상 정렬)

## 🎯 학습 목표
1. `vector<int> adj[N]` 인접 리스트로 그래프를 표현하고 재귀 DFS와 `queue` BFS를 구현한다.
2. 2차원 격자 탐색과 시작점이 여러 개인 Multi-source BFS 패턴을 익힌다.
3. **KOI 핵심 알고리즘:** `priority_queue` 다익스트라 최단 경로와 `indegree` 위상 정렬 코드를 템플릿화한다.

---

## 🏆 KOI 실전 필수 코드 템플릿 3종

### 1. 2차원 격자 BFS 최단 거리 (BOJ 2178, 7576)
```cpp
int dx[4] = {-1, 1, 0, 0};
int dy[4] = {0, 0, -1, 1};
vector<vector<int>> dist(n, vector<int>(m, -1));
queue<pair<int, int>> q;

dist[0][0] = 0;
q.push({0, 0});

while (!q.empty()) {
    auto [x, y] = q.front();
    q.pop();
    for (int dir = 0; dir < 4; ++dir) {
        int nx = x + dx[dir], ny = y + dy[dir];
        if (nx < 0 || nx >= n || ny < 0 || ny >= m) continue;
        if (board[nx][ny] == '0' || dist[nx][ny] != -1) continue;
        dist[nx][ny] = dist[x][y] + 1;
        q.push({nx, ny});
    }
}
```

### 2. 다익스트라(Dijkstra) 최단 경로 (BOJ 1753, 1916)
간선 가중치가 양수일 때 사용하며 시간 복잡도는 $O(E \log V)$입니다.
```cpp
const int INF = 1e9;
vector<pair<int, int>> adj[20005]; // {도착 정점, 가중치}
vector<int> dist(V + 1, INF);
// 최소 힙: {현재까지의 거리, 정점 번호}
priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;

dist[start] = 0;
pq.push({0, start});

while (!pq.empty()) {
    auto [d, u] = pq.top();
    pq.pop();
    if (d > dist[u]) continue; // 이미 더 짧은 경로로 처리된 경우 스킵

    for (auto [v, w] : adj[u]) {
        if (dist[u] + w < dist[v]) {
            dist[v] = dist[u] + w;
            pq.push({dist[v], v});
        }
    }
}
```

### 3. 위상 정렬 (Topological Sort) (BOJ 2252)
방향 비순환 그래프(DAG)에서 선후 관계를 지키며 나열합니다 ($O(V + E)$).
```cpp
vector<int> adj[32005], indegree(N + 1, 0);
// 간선 u -> v 입력 시: adj[u].push_back(v); indegree[v]++;

queue<int> q;
for (int i = 1; i <= N; ++i) {
    if (indegree[i] == 0) q.push(i);
}

while (!q.empty()) {
    int u = q.front(); q.pop();
    cout << u << ' ';
    for (int v : adj[u]) {
        if (--indegree[v] == 0) q.push(v);
    }
}
```
