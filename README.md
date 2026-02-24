
# DB의 저장 구조

- index(인덱스):  key가 id값이고 value가 pointer인 자료구조
    - 특정 컬럼에 대해 index 자료구조를 만들 수 있다.

```
[DB index]
        ↓
(해당 row 위치의 pointer)
        ↓
[Data page]
```

- Page: DBMS의 디스크 블록 단위 (최소 I/O 단위)
    - OS의 page랑은 별개
- "최소 I/O 단위"가 페이지인 만큼, 보통 각 노드를 페이지 하나에 대응시킴
    - 근데 보통 페이지 크기가 key값보다 더 클 것임
    - 따라서 효율을 위해서 하나의 노드 안에 여러 key를 저장한다.

# 왜 (전통적으로) B+tree인가

- DB 인덱스 관리는 보통 B+tree로 이루어짐
- 역사적인 이유가 있다
    - HDD 시절에는 임의 접근(Random Access) 비용이 매우 높았기 때문에 가급적 임의 접근을 줄여야했다
    - 헷갈리면 안되는거: Disk I/O 비용이 비싼거지 메모리 작업 비용이 비싼게 아님
    - SDD로 넘어온 후에는 캐시 효율/CPU 비용이 더 중요해짐

그러면 이제 이런 생각이 듦: SSD 시대에는 B+tree가 아니라 다른 자료구조를 쓰는게 더 효율적일 수 있지 않을까

# DBMS에서 임의 접근을 줄이는 원리

1. 트리의 높이를 낮춰서 "노드 간 이동(점프)"를 줄인다
    - 보통 각 노드를 페이지 하나에 대응
    - 노드 간 이동(점프)를 하려고 다른 페이지에 접근(임의 접근)을 하게됨
->  하나의 노드 안에 가능한 많은 key를 넣는다

2. 페이지 내부: 가급적 캐시 친화적으로 처리
    - 한번 디스크 I/O 작업을 해서 메모리에 불러오면, 접근 비용은 싸진다
    - 그러므로 한번 페이지를 읽어오면 그 페이지 내에서 할 수 있는 작업은 가능한 다 하는게 좋음
-> 디스크 I/O 횟수를 줄이기 위해 메모리 내부에서 연속 접근 처리

# B+tree Index

- 내부 노드(internal node)와 leaf node로 구분

### B-tree/B+tree의 차이

- 내부 노드(internal node) 구현에 차이가 있다.
    - B-tree: “내부 노드에도 데이터가 있을 수 있음”
    - B+tree: “데이터는 리프에만 몰아둔다”
- child: 트리 구조용 (다음 노드 포인터)
- leaf value: 데이터 접근 정보 (정확히 무엇이 들어있을지는 구현 따라 다름)
    - cluster: 실제 데이터
    - secondary index: (data_page_id, offset)
    - InnoDB secondary index: primary_key

```
B-tree
  내부: [key | value | child]
  리프: [key | value]

B+tree
  내부: [key | child]
  리프: [key | value | next]
```

간단하게 쓰기 위해서 배열("[]")임은 생략하여 표기하였는데, 
보통 하나의 노드 내부에 SoA 구조로 key 및 child 배열이 들어있음.

```c
// N: 하나의 노드 안에 들어가는 key의 개수
// SoA (Structure Of Array)
struct Node
{
    int keys[N];
    Node *childs[N + 1];
};
```

### B+tree 특징

- internal node는 안내판 역할만 수행
    - value가 없다 -> 하나의 노드 안에 들어가는 key의 개수가 많아짐
    - 자연스럽게 트리의 높이 낮춰짐
    - SoA 구조인 경우 노드 하나의 내부를 탐색할 때도 매우 캐시 친화적

- leaf node는 "옆으로도" 연결되어 있음. 즉 부모가 다른 리프 노드들끼리 연결리스트 관계 형성
    - 다음 노드를 찾기 위해 트리 순회 대신 연결리스트 순회를 하면 됨
    -> 범위 검색이 매우 빨라진다.

# Paged B+tree

- 하나의 트리를 메모리에 전부 올리지 않고 일부만 올린다
    - 약 노드 20개 정도만 메모리에 올리고, 나머지는 파일에 저장
    - fetch/evict, dirty/flush 처리 필요
- exception/warning
    - DB에서 데이터 손상 발생하면 큰일 
    - 각종 검사로 정합성 보장
    - 실패시 예외 처리

### 구현

아래와 같은 추상화 레이어 준비

- Page Pool
- BPlusTree
