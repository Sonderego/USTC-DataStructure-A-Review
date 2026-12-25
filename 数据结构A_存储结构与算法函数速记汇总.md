# 数据结构 A 期末考试 · 存储结构定义与算法函数汇总

> **唯一基准**：严蔚敏、吴伟民《数据结构（C语言版·第2版）》（清华大学出版社）  
> **覆盖范围**：严格限定在期末考试范围内——**第 1、2、3、4、5（仅 5.4–5.5）、6、7、9 章**。  
> **已排除内容**：2.4、3.3、3.5、4.3、4.4.2、5.1–5.3、5.6–5.7、6.5.2（哈夫曼编码和译码）、6.8–6.9、二叉树线索化算法（算法 6.9–6.10）、7.4.2、7.4.4、7.6.3、7.7、9.1.3、9.2.3、B+ 树、9.2.5、9.2.6、9.4，以及第 8、10、11、12 章。  
> **跨节依赖补录**：`6.4 堆和优先队列`（被 `MakeHFTree`、`Prim`、`Kruskal`、`Dijkstra` 直接调用）与 `6.7 并查集`（被 `Kruskal` 判环直接调用）虽不单独命题，但已在第 6 章中以**【跨节依赖】**专节完整收录其存储定义与函数原型。  
> **使用说明**：考试写算法题可直接调用本汇总中给出的**类型名、结构体字段名与算法函数签名**；所有定义均已逐页核对第 2 版教材原文（附页码与算法号，便于考前速记与复查）。

---

## 0. 通用预定义与第 2 版统一编程约定 `[P.10–P.11]`

```c
// ===== 函数结果状态代码 [P.10] =====
#define TRUE        1
#define FALSE       0
#define OK          1
#define ERROR       0
#define INFEASIBLE -1
#define OVERFLOW   -2
typedef int Status;       // 函数状态类型

// ===== 通用元素与特殊返回值约定 [P.10] =====
// ElemType / TElemType / KeyType / VexType / VRType / WeightType / InfoType 由应用自行定义
// errV : 操作出错时返回的特定错误元素值（如 ListDelete / GetElem）
// nullE: 结构为空时返回的特定空元素值（如 GetTop / Pop / DeQueue / Search）
// nullP: 位置不存在时返回的空位置（图 ADT 中约定）
// 动态内存函数：malloc / calloc / realloc / free；常用数学函数：max / min / abs / floor / ceil
```

> **💡 第 2 版教材 4 条速记规律（对比草稿 & 第 1 版避坑）**：
> 1. **几乎所有容器类型都是结构体指针**：如 `*SqList`、`*SqStack`、`*LinkQueue`、`*SqQueue`、`*LStr`、`*CLStr`、`*MGraph`、`*ALGraph`、`*SSTable`、`*ChainHT`、`*OpenHT`，因此函数参数直接传句柄 `L/S/Q/G`（**不加 `&`**），成员访问全部用 `->`。
> 2. **初始化返回句柄，回收返回 `NULL`**：`Init...()` 返回新分配的句柄；`Free...()` 回收空间并返回 `NULL`（通常写作 `L = FreeList(L);`）。
> 3. **取值/出栈/出队/删除直接返回元素值**：`GetElem`、`ListDelete`、`GetTop`、`Pop`、`DeQueue`、`DeQueueL` 均直接返回 `ElemType`（失败返 `errV` 或 `nullE`），而非通过引用参数 `&e` 带回。
> 4. **单链表建表用 `calloc` 自动清零**：`LinkList InitList()` 用 `calloc(1, sizeof(LNode))` 分配头结点，自动令 `L->next = NULL`（若用 `malloc` 必须补写 `L->next = NULL;`）。

---

# 2. 线性表 `[P.22–P.43]`

## 2.1 抽象数据类型 `ADT List` 与通用算法 `[P.23–P.25]`

```c
// ===== ADT List 基本操作 [P.23–P.24] =====
InitList();                      // 构造并返回空线性表 L
FreeList(L);                     // 回收线性表 L，返回 NULL
ClearList(L);                    // 将 L 重置为空表
ListEmpty(L);                    // 若 L 为空返回 TRUE，否则返回 FALSE
ListLen(L);                      // 返回 L 中数据元素个数
GetElem(L, i);                   // 返回第 i 个元素值（1<=i<=ListLen(L)），否则返回 errV
PutElem(L, i, e);                // 对第 i 个元素赋值 e
LocateElem(L, e, equal());       // 返回首个满足 equal() 的元素位置，否则返回 0 或 NULL
PrevElem(L, e);                  // 返回 e 的直接前驱元素值，否则返回 errV
NextElem(L, e);                  // 返回 e 的直接后继元素值，否则返回 errV
ListInsert(L, i, e);             // 在第 i 个位置之前插入 e（1<=i<=ListLen(L)+1），表长加 1
ListDelete(L, i);                // 删除第 i 个元素并返回其值，表长减 1，失败返回 errV
ListTraverse(L, visit());        // 依次对每个元素调用 visit()

// ===== 基于 ADT 的集合算法 [P.24–P.25] =====
void Union(List La, List Lb);            // 算法 2.1 [P.24]：La = La ∪ Lb（将 Lb 中不在 La 的元素插入 La 表尾）
Status IsEqual(List La, List Lb);        // 算法 2.2 [P.25]：判别两集合线性表 La 与 Lb 是否相等
```

## 2.2 顺序表 `[P.26–P.33]`

```c
// ===== 顺序表动态分配存储结构 [P.26–P.27] =====
typedef struct {
    ElemType *elem;   // 存储空间基址（下标 0 存第 1 个元素 a1）
    int       len;    // 当前长度
    int       size;   // 当前分配容量（以 sizeof(ElemType) 为单位）
    int       inc;    // 每次扩容增量
} *SqList, *List;     // 顺序表指针类型（List 与 SqList 等价）

// ===== 顺序表核心算法函数 [P.27–P.33] =====
SqList   InitList(int size, int inc);                                         // 算法 2.3 [P.27]：构造空顺序表
SqList   FreeList(SqList L);                                                  // 算法 2.3 [P.27]：回收顺序表，返回 NULL
Status   ListInsert(SqList L, int i, ElemType e);                             // 算法 2.4 [P.30]：第 i 位插入 e（1<=i<=len+1）
ElemType ListDelete(SqList L, int i);                                         // 算法 2.5 [P.31]：删第 i 位并返回值，错返 errV
int      LocateElem_Sq(SqList L, ElemType e, Status (*equal)(ElemType, ElemType)); // 算法 2.6 [P.32]：返回首个满足 equal 的位序，无则 0
SqList   MergeList_Sq(SqList La, SqList Lb);                                  // 算法 2.7 [P.33]：归并非递减有序顺序表 La、Lb 返回 Lc
```

## 2.3 单链表与循环链表 `[P.35–P.40]`

```c
// ===== 单链表存储结构（默认带头结点；循环单链表同此结构，尾结点 next 指向头结点）[P.35, P.39] =====
typedef struct LNode {
    ElemType      data;   // 数据域
    struct LNode *next;   // 指针域
} LNode, *LinkList;       // 结点类型、链表指针类型

// ===== 单链表初始化与核心算法函数 [P.35–P.39] =====
LinkList InitList() {                                             // [P.35] 新建带头结点的空单链表
    LinkList L;
    if (!(L = (LNode *)calloc(1, sizeof(LNode)))) exit(OVERFLOW); // calloc 自动置 L->next = NULL
    return L;
}
ElemType GetElem(LinkList L, int i);                              // 算法 2.8  [P.36]：返回第 i 个元素值，无则 errV
Status   ListInsert(LinkList L, int i, ElemType e);               // 算法 2.9  [P.37]：在第 i 个元素之前插入 e
ElemType ListDelete(LinkList L, int i);                           // 算法 2.10 [P.37]：删第 i 个元素并返回值，无则 errV
LinkList CreateList(int n, ElemType s[]);                         // 算法 2.11 [P.38]：由 s[0..n-1] 尾插建带头结点单链表
LinkList MergeList(LinkList La, LinkList Lb);                     // 算法 2.12 [P.38]：原地归并非递减有序单链表，返回 Lc（释放 Lb 头结点）
Status   ListTraverse(LinkList L, Status (*Visit)(ElemType));     // 算法 2.13 [P.39]：逐结点调用 Visit(L->data)
```

## 2.4 双向循环链表 `[P.40–P.42]`

```c
// ===== 双向链表存储结构（带头结点双向循环链表）[P.40] =====
typedef struct DuLNode {
    ElemType        data;   // 数据域
    struct DuLNode *prev;   // 向前链域（注意第 2 版为 prev，非 prior）
    struct DuLNode *next;   // 向后链域
} DuLNode, *DuLinkList;     // 结点类型、双向链表指针类型

// ===== 双向循环链表核心算法函数 [P.41–P.42] =====
DuLinkList GetElemPos(DuLinkList L, int i);                // 算法 2.14 [P.41]：返回位序 i 的结点指针（i=0 返回头结点 L），非法返 NULL
Status     ListInsert(DuLinkList L, int i, ElemType e);    // 算法 2.15 [P.41]：在第 i 个元素之前插入 e（1<=i<=len+1）
ElemType   ListDelete(DuLinkList L, int i);                // 算法 2.16 [P.42]：删第 i 个元素并返回值，错返 errV
```

## 2.5 线性链表的新实现（封装头/尾指针与表长）`[P.42–P.43]`

```c
// ===== 带头/尾指针与表长的线性链表存储结构 [P.42] =====
typedef struct LNode {
    ElemType      data;
    struct LNode *next;
} *NLink, *Position;             // 结点指针类型、位置指针类型

typedef struct {
    NLink head, tail;            // 头结点指针、最后一个结点指针
    int   len;                   // 数据元素个数
} *NLinkList;                    // 新链表指针类型

// ===== 基本操作原型与重构算法 [P.42–P.43] =====
NLink     MakeNode(ElemType e);                                 // 生成值为 e 的结点
NLink     FreeNode(NLink p);                                    // 回收结点 p，返回 NULL
NLinkList InitList();                                           // 构造空链表
NLinkList FreeList(NLinkList L);                                // 回收链表 L
Status    ClearList(NLinkList L);                               // 清空链表 L
Status    ListEmpty(NLinkList L);                               // 判空
int       ListLen(NLinkList L);                                 // 返回表长
Position  GetHead(NLinkList L);                                 // 返回头结点位置
Position  LocatePos(NLinkList L, int i);                        // 返回第 i 个结点位置
Position  PrevPos(NLinkList L, NLink p);                        // 返回 p 的直接前驱位置
Position  NextPos(NLinkList L, NLink p);                        // 返回 p 的直接后继位置
Status    SetElem(NLink p, ElemType e);                         // 置 p 结点元素值为 e
ElemType  GetCurElem(NLink p);                                  // 返回 p 结点元素值
Status    InsAfter(NLinkList L, NLink p, NLink s);              // 在 p 之后插入 s
NLink     DelAfter(NLinkList L, NLink p);                       // 删除并返回 p 的后继结点（书 P.42 原型误印为 Link）
Status    Append(NLinkList L, NLink s);                         // 在 L 末尾接入结点链 s
Status    ListTraverse(NLinkList L, Status (*visit)());         // 遍历链表 L
Status    ListInsert(NLinkList L, int i, ElemType e);           // 算法 2.17 [P.43]：第 i 位插入 e
LinkList  MergeList(NLinkList *La, NLinkList *Lb, int (*compare)(ElemType, ElemType)); // 算法 2.18 [P.43]：归并有序新链表
```

---

# 3. 栈和队列 `[P.48–P.72]`

> ❌ 已排除：`3.3 栈与递归的实现 (P.60)`、`3.5 离散事件模拟 (P.72)`。

## 3.1 栈（`ADT Stack` 与顺序栈）`[P.48–P.51]`

```c
// ===== ADT Stack 基本操作 [P.49] =====
InitStack(size);                 // 构造并返回容量为 size 的空栈
FreeStack(S);                    // 回收栈 S，返回 NULL
ClearStack(S);                   // 清空栈 S
StackEmpty(S);                   // 若栈空返回 TRUE，否则返回 FALSE
StackLen(S);                     // 返回栈中元素个数
GetTop(S);                       // 返回非空栈 S 的栈顶元素，否则返回 nullE
Push(S, e);                      // 元素 e 进栈（满则倍增扩容）
Pop(S);                          // 删除并返回栈顶元素，空则返回 nullE
StackTrav(S, visit());           // 从栈底到栈顶依次调用 visit()

// ===== 顺序栈存储结构（top 指向栈顶元素的下一个空位；空栈 top == base）[P.49] =====
typedef struct {
    ElemType *base;   // 栈底指针（元素存储空间基址）
    ElemType *top;    // 栈顶指针（初始 top = base；入栈 *S->top++ = e；出栈 *--S->top）
    int       size;   // 元素存储空间容量（注意第 2 版为 size，非 stacksize）
} *SqStack;           // 顺序栈指针类型（链栈则直接复用单链表，表头作栈顶 [P.51]）

// ===== 顺序栈核心算法函数 [P.50–P.51] =====
SqStack  InitStack(int size);                   // [P.50] 构造容量为 size 的空顺序栈
ElemType GetTop(SqStack S);                     // [P.50] 返回栈顶元素 *(S->top-1)，空/不存在返 nullE
Status   Push(SqStack S, ElemType e);           // [P.50] 入栈（满时按 2 倍 size 扩容）
ElemType Pop(SqStack S);                        // [P.50–51] 出栈并返回值，空/不存在返 nullE
```

## 3.2 栈的应用算法 `[P.51–P.59]`

```c
// ===== 3.2.1 数制转换 & 3.2.3 行编辑 [P.51, P.53] =====
void Conversion(unsigned int N);                // 算法 3.1 [P.51]：非负十进制整数 N 转八进制输出
void LineEdit();                                // 算法 3.2 [P.53]：'#' 退格、'@' 退行

// ===== 3.2.4 迷宫求解结构与函数 [P.55–P.56] =====
#define MAX_RANGE 10
typedef struct { int r; int c; } Position;      // 迷宫坐标 (行, 列)
typedef struct {
    char arr[MAX_RANGE][MAX_RANGE];             // ' ' 通道，'#' 墙，'*' 足迹，'!' 不通
    int  row, col;
} *Maze;                                        // 迷宫指针类型
typedef struct {
    int      ord;                               // 通道块在路径中的序号
    Position pos;                               // 坐标位置
    int      dir;                               // 下一探索方向 1东 2南 3西 4北
} SElemType;                                    // 迷宫栈元素类型

Status   CanEnter(Maze maze, Position curPos);             // [P.56] 判当前块是否未曾进入（书 P.56 参型作 MazeType）
void     FootPrint(Maze MyMaze, Position CurPos);          // [P.56] 标记足迹 '*'
void     MarkPrint(Maze MyMaze, Position CurPos);          // [P.56] 标记不通 '!'
Position NextPos(Position CurPos, int dir);                // [P.56] 沿方向 dir 走一步
Status   MazePath(Maze maze, Position start, Position end);// 算法 3.3 [P.56]：求迷宫路径（返回路径长度或 0）

// ===== 3.2.5 算符优先表达式求值 [P.58–P.59] =====
#define OPSetSize 7
// char OPSet[OPSetSize] = { '+', '-', '*', '/', '(', ')', '#' };
// char Prior[7][7] = { ... }; // 表 3.1 算符优先关系表
float  Operate(float a, char theta, float b);   // [P.58] 执行四则运算 a theta b
Status InOPSet(char c);                         // [P.58] 检测 c 是否为运算符
int    OpOrd(char op);                          // [P.58] 查运算符在 OPSet 中的下标
char   precede(char Aop, char Bop);             // [P.58] 查两算符优先关系 '<' / '=' / '>'
float  CalculateExpr(char *Expr);               // 算法 3.4 [P.58–59]：算符优先法求算术表达式的值
```

## 3.3 队列（`ADT Queue`、链队列与循环队列）`[P.66–P.72]`

```c
// ===== ADT Queue 基本操作 [P.67] =====
InitQueue();                     // 构造并返回空队列 Q
FreeQueue(Q);                    // 回收队列 Q，返回 NULL
ClearQueue(Q);                   // 将 Q 清为空队列
QueueEmpty(Q);                   // 若队空返回 TRUE，否则返回 FALSE
QueueLen(Q);                     // 返回队列元素个数
GetHead(Q);                      // 返回非空队列 Q 的队头元素
EnQueue(Q, e);                   // 插入元素 e 为新的队尾元素
DeQueue(Q);                      // 删除并返回队头元素
QueueTrav(Q, visit());           // 从队头起依次对每个元素调用 visit()

// ===== 链队列存储结构（带头结点；空队 Q->front == Q->rear）[P.68–P.69] =====
typedef struct QNode {
    ElemType      data;          // 数据域
    struct QNode *next;          // 向后指针域
} QNode, *QueuePtr;              // 结点类型、结点指针类型

typedef struct {
    QueuePtr front;              // 队头指针（指向头结点）
    QueuePtr rear;               // 队尾指针（指向尾结点）
} *LinkQueue;                    // 链队列指针类型

// ===== 链队列基本操作原型 [P.69] =====
LinkQueue InitQueueL();                                         // 构造带头结点的空链队列（书附录 B 误印作 InitQueue）
LinkQueue FreeQueueL(LinkQueue Q);                              // 回收链队列，返回 NULL
Status    ClearQueueL(LinkQueue Q);                             // 置为空链队列
Status    QueueEmptyL(LinkQueue Q);                             // 判空
int       QueueLenL(LinkQueue Q);                               // 求队长
ElemType  GetHeadL(LinkQueue Q);                                // 取队头元素
Status    EnQueueL(LinkQueue Q, ElemType e);                    // 入队（尾插）
ElemType  DeQueueL(LinkQueue Q);                                // 出队（删最后一个元素时必须置 Q->rear = Q->front！）
Status    QueueTravL(LinkQueue Q, Status (*visit)(ElemType));   // 遍历链队列

// ===== 循环队列存储结构（少用一格判满：(Q->rear + 1) % Q->size == Q->front）[P.71–P.72] =====
typedef struct {
    ElemType *base;              // 动态分配的循环数组基址
    int       front;             // 头下标（指向队头元素）
    int       rear;              // 尾下标（指向队尾元素的下一个空位）
    int       size;              // 分配的存储空间容量（最多存 size-1 个元素）
} *SqQueue;                      // 循环队列指针类型

// ===== 循环队列基本操作实现 [P.71–P.72] =====
SqQueue  InitQueue(int size);              // [P.71] 构造容量为 size 的空循环队列（front=rear=0）
int      QueueLen(SqQueue Q);              // [P.71] 返回 (Q->rear - Q->front + Q->size) % Q->size，不存在返 -1
Status   EnQueue(SqQueue Q, ElemType e);   // [P.71–72] 判满后入队：Q->rear = (Q->rear + 1) % Q->size
ElemType DeQueue(SqQueue Q);               // [P.72] 判空后出队：Q->front = (Q->front + 1) % Q->size，空返 nullE
```

---

# 4. 串 `[P.78–P.90, P.96]`

> ❌ 已排除：`4.3 串的模式匹配法（P.90，算法 4.8–4.10）`、`4.4.2 建立词索引表（P.97）`。

## 4.1 抽象数据类型 `ADT String` 与 `Index` 逻辑实现 `[P.79–P.80]`

```c
// ===== ADT String 基本操作（15 项；最小操作子集含 StrNew/StrFree/StrLen/StrCmp/StrConcat/StrSub）[P.79–P.80] =====
StrNew(cs);                      // 由 C 串 cs 构造并返回新串
StrFree(S);                      // 回收串 S
StrClear(S);                     // 将 S 清为空串
StrEmpty(S);                     // 判空串
StrLen(S);                       // 返回串长度
StrCmp(S, T);                    // 字典序比较：S>T 返正，S=T 返 0，S<T 返负
StrCopy(S);                      // 复制并返回新串
StrConcat(S1, S2);               // 返回 S1 与 S2 联接而成的新串
StrStr(S, T);                    // 返回 T 在 S 中首次出现位置（1-based），无则 0
StrSub(S, pos, len);             // 返回 S 中第 pos 字符起长为 len 的子串
StrRange(S, a, b);               // 保留 S 在区间 [a..b] 内的串值，其余清除
Index(S, T, pos);                // 返回非空串 T 在 S 第 pos 个字符后首次出现位置，无则 0
StrAssign(S, pos, cs);           // 用 C 串 cs 覆盖 S 中第 pos 字符起的串值
StrInsert(S, pos, cs);           // 在 S 的第 pos 个字符前插入 C 串 cs
StrDelete(S, pos, len);          // 从 S 中删除第 pos 字符起长为 len 的子串

// ===== 基于基本操作的子串定位算法 [P.80] =====
int Index(String S, String T, int pos);    // 算法 4.1 [P.80]：用 StrLen/StrSub/StrCmp 实现定位
```

## 4.2 串的四种存储表示与核心函数 `[P.81–P.90]`

```c
// ===== 1. C 语言串（以 '\0' 结尾）[P.82–P.83] =====
void strcpy(char *s, char *t);             // [P.82] 串复制（数组版/指针版）
int  strcmp(char *s, char *t);             // [P.82–83] 串比较

// ===== 2. 短串（定长顺序存储，0 号单元存串长，末尾附 '\0'，超长截断）[P.83–P.85] =====
#define MAXSTRLEN 254                      // 串长上限 254（分配 len+2 字节）
typedef char *SStr;                        // 短串指针类型（S[0] 存长，S[1..len] 存字符，S[len+1]='\0'）

SStr   allocSStr(int len);                         // [P.83] 辅助分配 len+2 字节（超限截断为 MAXSTRLEN）
SStr   SStrFree(SStr S);                           // [P.83] 回收短串，返回 NULL
SStr   SStrNew(char *cs);                          // 算法 4.2 [P.84]：由 C 串建短串
SStr   SStrSub(SStr S, int pos, int len);          // 算法 4.3 [P.84]：求子串（1<=pos<=S[0]）
Status SStrRange(SStr S, int a, int b);            // 算法 4.4 [P.85]：原地保留区间 [a..b]
SStr   SStrConcat(SStr S1, SStr S2);               // 算法 4.5 [P.85]：联接 S1、S2（含 3 种截断情形）

// ===== 3. 长串（堆分配 / 弹性容量顺序存储）[P.87–P.89] =====
typedef struct {
    char *sv;                              // 串值数组（空串为 NULL，否则容量 size+1 留 '\0'）
    int   len;                             // 当前串长
    int   size;                            // 当前容量（size - len 为未用容量）
} *LStr;                                   // 长串指针类型

LStr   LStrNew(char *cs);                          // [P.87] 由 C 串构造长串
int    LStrLen(LStr S);                            // [P.87] 返回串长
int    LStrCmp(LStr S, LStr T);                    // [P.87] 比较两长串
LStr   LStrFree(LStr S);                           // [P.87] 回收 S，返回 NULL
LStr   LStrConcat(LStr S1, LStr S2);               // 算法 4.6 [P.87–88]：联接 S1、S2 返回新长串
LStr   LStrSub(LStr S, int pos, int len);          // [P.87] 求子串
LStr   LStrAssign(LStr S, int pos, char *cs);      // 算法 4.7 [P.88]：用 cs 覆盖第 pos 字符起串值（自动扩容）
Status LStrInsert(LStr S, int pos, char *cs);      // [P.87] 插入 C 串
Status LStrDelete(LStr S, int pos, int n);         // [P.87] 删除 n 个字符
int    LStrAvail(LStr S);                          // [P.89] 返回未用空间容量
Status LStrGrow(LStr S, int inc);                  // [P.89] 扩容 inc
Status LStrTrim(LStr S, char *cs);                 // [P.89] 移除两端出现在 cs 中的字符

// ===== 4. 块链串（链式存储）[P.89] =====
#define CHUNKSIZE 80                               // 块大小（可自定义）
typedef struct Chunk {
    char          sv[CHUNKSIZE];                   // 块的串值空间（未满尾块常以 '#' 填充）
    struct Chunk *next;                            // 块指针域
} Chunk;                                           // 块类型
typedef struct {
    Chunk *head, *tail;                            // 串的头块、尾块指针
    int    len;                                    // 串当前长度
} *CLStr;                                          // 块链串指针类型
```

> **💡 课件/题集符号对照提醒**：若试题题目明确给出定长数组 `typedef unsigned char SString[MAXSTRLEN + 1];` 或堆分配 `HString { char *ch; int length; }`、块链 `LString { Chunk *head, *tail; int curlen; }`，按题目给定结构体作答；若题目未限定，直接用上述第 2 版定义即可。

---

# 5. 广义表 `[P.121–P.125]`

> ❌ 已排除：`5.1–5.3 数组与稀疏矩阵`、`5.6 广义表的递归算法`、`5.7 m 元多项式`。本章仅考 **广义表定义（5.4）与存储结构（5.5）**。

## 5.1 抽象数据类型 `ADT GList` `[P.121–P.122]`

```c
// ===== ADT GList 基本操作 [P.121–P.122] =====
InitGList();                     // 创建并返回空广义表 L
NewGList(S);                     // 由广义表逻辑形式 C 串 S 创建并返回广义表
FreeGList(L);                    // 销毁广义表 L
CopyGList(L);                    // 复制并返回广义表
GListLen(L);                     // 求广义表长度（最外层元素个数）
GListDepth(L);                   // 求广义表深度（括号最大嵌套层数）
GListEmpty(L);                   // 判定广义表是否为空
GetHead(L);                      // 取非空广义表 L 的表头（可为原子或子表）
GetTail(L);                      // 取非空广义表 L 的表尾（必为广义表！）
InsertFirst_GL(L, e);            // 插入元素 e 为 L 的第一元素
DeleteFirst_GL(L);               // 删除第一元素并返回其值
TraverseGList(L, Visit());       // 遍历广义表 L
```

## 5.2 广义表的两种链式存储结构 `[P.124]`

```c
// ===== 1. 头尾链表存储表示 [P.124, 图 5.9–5.10] =====
typedef enum { ATOM, LIST } ElemTag;          // ATOM(0)：原子；LIST(1)：子表
typedef struct GLNode {
    ElemTag tag;                              // 公共标志域，区分原子结点与表结点
    union {
        char atom;                            // 原子结点值域（一般可写作 AtomType atom）
        struct { struct GLNode *hp, *tp; } ptr; // 表结点指针域：ptr.hp 指表头，ptr.tp 指表尾
    };                                        // 第 2 版采用匿名联合体
} *GList;                                     // 头尾链表指针类型

// ===== 2. 扩展线性链表存储表示 [P.124, 图 5.11–5.12] =====
typedef struct GLNode2 {
    ElemTag tag;                              // 公共标志域
    union {
        AtomType        atom;                 // 原子结点的值域
        struct GLNode2 *hp;                   // 表结点的表头指针
    };
    struct GLNode2 *tp;                       // 同层下一元素结点指针（等价于线性表 next）
} *GList2;                                    // 扩展线性链表指针类型
```

---

# 6. 树和二叉树 `[P.134–P.175]`

> ❌ 已排除：`6.5.2 赫夫曼编码和译码（算法 6.16 GenHFCodes）`、`6.8 回溯法`、`6.9 树的计数`，以及**二叉树线索化算法（算法 6.9 `InOrderThreading`、算法 6.10 `InThreading`）**。  
> 💡 **跨节依赖收录**：`6.4 堆和优先队列`（供 `MakeHFTree`/`Prim`/`Kruskal`/`Dijkstra` 调用）与 `6.7 并查集`（供 `Kruskal` 判环调用）见本节 6.4 与 6.7。

## 6.1 抽象数据类型 `ADT BinaryTree` `[P.137–P.138]`

```c
// ===== ADT BinaryTree 基本操作 [P.137–P.138] =====
InitBiTree();                    // 构造并返回空二叉树
MakeBiTree(e, L, R);             // 组建以 e 为根、L 和 R 为左右子树的二叉树
FreeBiTree(T);                   // 回收 T 的全部节点，返回 NULL
BiTreeEmpty(T);                  // 判空二叉树
BiTreeDepth(T);                  // 返回二叉树深度
Root(T);                         // 返回 T 的根
Value(T, node);                  // 返回节点 node 的值
Assign(T, node, value);          // 对节点 node 赋值 value
Parent(T, node);                 // 返回 node 的双亲，根则返回 NULL
LeftChild(T, node);              // 返回左孩子，无则 NULL
RightChild(T, node);             // 返回右孩子，无则 NULL
ReplaceLeft(T, LT);              // 用 LT 替换 T 的左子树，返回原左子树
ReplaceRight(T, RT);             // 用 RT 替换 T 的右子树，返回原右子树
PreOrderTrav(T, Visit());        // 先序遍历
InOrderTrav(T, Visit());         // 中序遍历
PostOrderTrav(T, Visit());       // 后序遍历
LevelOrderTrav(T, Visit());      // 层序遍历
```

## 6.2 二叉树存储结构与核心遍历/建树算法 `[P.141–P.148]`

```c
// ===== 1. 顺序存储结构（0 号单元空闲，编号 i 存 elem[i]）[P.141] =====
typedef SqList SqBiTree;         // 复用顺序表指针类型

// ===== 2. 二叉链表存储结构（三叉链表在此基础上增设 struct BiTNode *parent;）[P.142] =====
typedef struct BiTNode {
    TElemType       data;        // 数据元素
    struct BiTNode *lchild, *rchild; // 左右孩子指针
} BiTNode, *BiTree;              // 节点类型、二叉链表指针类型

// ===== 二叉链表核心操作与遍历算法 [P.142–P.148] =====
BiTree MakeBiTree(TElemType e, BiTree LT, BiTree RT);                  // 算法 6.1 [P.143]：组建二叉树
BiTree ReplaceLeft(BiTree T, BiTree LT);                               // [P.142] 替换左子树并返回原左子树
BiTree ReplaceRight(BiTree T, BiTree RT);                              // 算法 6.2 [P.143]：替换右子树并返回原右子树
Status BiTreeEmpty(BiTree T);                                          // [P.142] 判空
Status PreOrderTrav(BiTree T, Status (*Visit)(TElemType e));           // 算法 6.3 [P.145]：递归先序遍历
Status InOrderTrav(BiTree T, Status (*Visit)(TElemType e));            // 算法 6.4 [P.146–147]：非递归中序（空指针入栈版）
Status InOrderTraverse(BiTree T, Status (*Visit)(TElemType e));        // 算法 6.5 [P.147]：非递归中序（非空指针入栈经典版）
Status PostOrderTrav(BiTree T, Status (*Visit)(TElemType e));          // [P.142] 后序遍历原型
Status LevelOrderTrav(BiTree T, Status (*Visit)(TElemType e));         // [P.142] 层序遍历原型
BiTree FreeBiTree(BiTree T);                                           // 算法 6.6 [P.147–148]：后序递归回收二叉树，返回 NULL
BiTree CreateBiTree(char *pts);                                        // 算法 6.7 [P.148]：按带空格的先序遍历串递归建树
```

## 6.3 线索二叉树定义与中序遍历 `[P.150–P.151]`

```c
// ===== 二叉线索链表存储结构 [P.150] =====
typedef enum { Link, Thread } ThrTag;        // Link(0)：孩子指针；Thread(1)：前驱/后继线索
typedef struct BiThrNode {
    TElemType         data;                  // 数据元素
    struct BiThrNode *lchild, *rchild;       // 左右孩子或线索指针
    ThrTag            LTag, RTag;            // 左右标志域
} BiThrNode, *BiThrTree;                     // 节点类型、线索二叉链表指针类型

// ===== 考试范围内唯一算法（不含线索化算法 6.9–6.10）[P.151] =====
Status InOrderTrav_Thr(BiThrTree T, Status (*Visit)(TElemType e));
// 算法 6.8 [P.151]：中序遍历带头节点 T 的中序线索二叉树（T->lchild 指根，T->rchild 指中序末节点）
```

## 6.4 【跨节依赖】堆与优先队列 `Heap` `[P.152–P.157]`

> **💡 跨节调用关系**：`§6.4` 虽不单独命题，但其小顶堆接口被必考算法 **`MakeHFTree`（P.160）、`MiniSpanTree_PRIM`（P.205–206）、`MakeEdgeHeap`/`Kruskal`（P.207–208）、`ShortestPath_DIJ`（P.214）** 直接调用。

```c
// ===== 优先队列抽象接口 [P.152] =====
Status    Insert(PriorityQueue PQ, PQElemType e);      // 按优先级插入优先队列，满则扩容
PQElemType DelTop(PriorityQueue PQ);                   // 删除并返回最高优先级元素，空返 nullE

// ===== 堆的顺序存储表示（完全二叉树，0 号单元空闲，有效元素 elem[1..len]）[P.153–P.154] =====
typedef struct {
    KeyType   key;                                     // 关键字域
    OtherType other;                                   // 其他数据域（视具体应用定制）
} ElemType;
typedef SqList Heap;                                   // 堆指针类型（直接复用顺序表指针类型 SqList）

// ===== 优先级比较函数与函数指针约定 [P.154, P.160, P.205, P.214] =====
int    greatPrior(ElemType x, ElemType y);             // [P.154] 大顶堆优先函数：return x.key >= y.key;
int    lessPrior(ElemType x, ElemType y);              // [P.154] 小顶堆优先函数：return x.key <= y.key;
Status (*Prior)(ElemType, ElemType);                   // [P.160] 全局优先判定函数指针（如 Prior = MinNodePrior）

// ===== 堆核心基本操作原型与算法 [P.154–P.156, P.206, P.214] =====
Heap     InitHeap(int size);                           // [P.154] 初建并返回容量为 size 的空堆
Heap     MakeHeap(SqList L);                           // 算法 6.14 [P.156]：由顺序表 L 自底向上 O(n) 建堆（Kruskal 中作 ReformHeap）
Heap     FreeHeap(Heap H);                             // [P.154] 回收堆 H，返回 NULL
Status   swapElem(Heap H, int i, int j);               // [P.154] 交换堆中第 i、j 位置元素（Prim/Dijkstra 中同步更新 hpos[]）
void     SiftDown(Heap H, int pos);                    // 算法 6.11 [P.155]：对 pos 向下筛选，O(log n)
void     SiftUp(Heap H, int pos);                      // [P.155, P.206, P.214] 向上调整（Prim/DIJ 减权后调用），O(log n)
Status   Insert(Heap H, ElemType e);                   // 算法 6.12 [P.155–156]：尾插并上浮调整，O(log n)
ElemType SeeTop(Heap H);                               // [P.154] 取堆顶元素 elem[1]（不删除），O(1)
ElemType DelTop(Heap H);                               // 算法 6.13 [P.156]：删并返回堆顶（尾替顶 + SiftDown），空返 errE，O(log n)
ElemType Delete(Heap H, int pos);                      // [P.154] 删除并返回 pos 位置元素
```

## 6.5 哈夫曼树（最优二叉树，不含 6.5.2 编/译码）`[P.157–P.160]`

```c
// ===== 哈夫曼树动态链式存储表示（教材第 2 版采用 HFTNode + 小顶堆）[P.160] =====
typedef struct HFTNode {
    int             weight;                  // 字符权值（出现频率）
    char            data;                    // 字符（内部节点约定置 '*'）
    struct HFTNode *lchild, *rchild;         // 左右孩子指针（注：书 P.160 结构体误印作 *right，算法正文用 rchild）
} HFTNode, *HFTree;                          // 节点类型、哈夫曼树指针类型

// ===== 哈夫曼树构造小顶堆回调与主函数（算法 6.16 GenHFCodes 不考）[P.160] =====
Status   MinNodePrior(HFTNode *l, HFTNode *r);         // [P.160] 小顶堆优先函数：return l->weight <= r->weight ? TRUE : FALSE;
HFTNode *MakeHFTree(char data[], int weight[], int n); // 算法 6.15 [P.160]：借小顶堆 InitHeap/Insert/DelTop 构造哈夫曼树
```

> **💡 传统静态三叉数组对照（课件常用）**：若题面明确给定静态数组 `HT[1..2n-1]`，结点结构为 `typedef struct { unsigned int weight; unsigned int parent, lchild, rchild; } HTNode, *HuffmanTree;`。

## 6.6 树的三种存储结构与基本操作 `[P.164–P.167]`

```c
// ===== 1. 双亲表示法（同时作为 6.7 并查集 UFSet 的底层结构）[P.164–P.165] =====
typedef struct PTNode {
    TElemType data;                          // 数据元素
    int       parent;                        // 双亲下标位置（根为 -1）
} PTNode;
typedef struct {
    PTNode *nodes;                           // 节点动态数组
    int     n, r;                            // 节点数、根节点下标
    int     size;                            // 容量
} *PTree;                                    // 双亲表指针类型

// ===== 2. 孩子链表表示法 [P.165–P.166] =====
typedef struct CTNode {
    int            child;                    // 孩子节点在 nodes 数组中的下标
    struct CTNode *next;                     // 下一孩子指针
} *ChildPtr;
typedef struct {
    TElemType data;                          // 节点数据（若带双亲可增设 int parent;）
    ChildPtr  firstChild;                    // 孩子链表头指针
} CTBox;
typedef struct {
    CTBox *nodes;                            // 节点动态数组
    int    n, r;                             // 节点数、根节点下标
    int    size;                             // 容量
} *CTree;                                    // 孩子链表树指针类型

// ===== 3. 孩子-兄弟表示法（二叉树表示法，森林↔二叉树转换核心）[P.166–P.167] =====
typedef struct CSNode {
    TElemType      data;                     // 数据元素
    struct CSNode *firstChild, *nextSib;     // 第一个孩子指针、下一个右兄弟指针
} CSNode, *CSTree;                           // 节点类型、孩子-兄弟链表指针类型

// ===== 孩子-兄弟树核心算法 [P.167] =====
CSTree MakeTree(TElemType e, int n, ...);          // 算法 6.17 [P.167]：组建根为 e 含 n 子树的树（用 <stdarg.h> va_list）
Status InsertChild(CSTree T, int i, CSTree c);     // 算法 6.18 [P.167]：将非空树 c 插入为 T 的第 i 棵子树
```

## 6.7 【跨节依赖】并查集 `UFSet` `[P.171–P.175]`

> **💡 跨节调用关系**：`§6.7` 虽不单独命题，但在 **Kruskal 最小生成树（算法 7.10，P.208）**中被直接调用，用于快速判别加入边 `(v, w)` 是否形成回路。

```c
// ===== ADT UFSet 基本操作 [P.171] =====
Initial(n, x1, x2, ..., xn);     // 构造含 n 个单元素子集的集合 S
Find(S, x);                      // 确定成员 x 所属子集的根
Union(S, i, j);                  // 归并两个互不相交子集 Si 和 Sj

// ===== 并查集存储表示（直接复用树的双亲表 PTree；有效下标 1..n，根的 parent < 0）[P.172] =====
typedef PTree UFSet;             // 并查集指针类型（根结点 parent 初值 -1；加权合并时存负的元素个数）

// ===== 并查集初始化、查找与合并算法 [P.172–P.175, P.208] =====
UFSet  InitUFSet(char ds[], int n);        // 算法 6.19 [P.172]：初始化 n 个单元素子集（parent 置 -1）
UFSet  InitUFSet_ALG(AdjList vexs, int n); // [P.208] Kruskal 专用：按邻接表顶点数组初始化并查集
UFSet  FreeUFSet(UFSet S);                 // [P.208] 回收并查集空间
int    Find(UFSet S, int i);               // 算法 6.20 [P.172]：顺 parent 找 i 所在子集的根（非法返 0）
Status Union(UFSet S, int i, int j);       // 算法 6.21 [P.173]：同根返 FALSE（有环），否则合并返 TRUE
Status Union_wt(UFSet S, int i, int j);    // 算法 6.22 [P.174]：加权合并（小树并入大树），树深 <= floor(log2 n) + 1
int    Find_pc(UFSet S, int i);            // 算法 6.23 [P.175]：路径压缩查找根，配 Union_wt 总时间 O(n·α(n))
```

---

# 7. 图 `[P.182–P.221]`

> ❌ 已排除：`7.4.2 强连通分量`、`7.4.4 关节点`、`7.6.3 关键路径与 AOE 网`、`7.7 二部图与图匹配`。

## 7.1 抽象数据类型 `ADT Graph` `[P.182–P.183]`

```c
// ===== ADT Graph 基本操作 [P.182–P.183] =====
MakeGraph(V, VR);                // 按顶点集 V 和弧集 VR 构造并返回图
FreeGraph(G);                    // 回收图 G 并返回 NULL
LocateVex(G, v);                 // 返回顶点 v 在图中的位置（序号），否则返回 nullP（实现中为 -1）
GetVex(G, v);                    // 返回顶点 v 的值
PutVex(G, v, value);             // 对顶点 v 赋值 value
FirstAdjVex(G, v);               // 返回 v 的第一个邻接顶点序号，无则返回 -1（ADT 中写作 FirstAdjvex）
NextAdjVex(G, v);                // 返回 v 的下一个邻接顶点序号，无则返回 -1（⚠️ 第 2 版仅 2 参数！）
InsertVex(G, v);                 // 增添新顶点 v
DeleteVex(G, v);                 // 删除顶点 v 及其相关弧
InsertArc(G, v, w);              // 增添弧 <v, w>（无向图同时添 <w, v>）
DeleteArc(G, v, w);              // 删除弧 <v, w>（无向图同时删 <w, v>）
DFSTrav(G, Visit());             // 深度优先遍历
BFSTrav(G, Visit());             // 广度优先遍历
```

## 7.2 图的四种存储结构与建图/查邻接函数 `[P.186–P.195]`

```c
// ===== 公共枚举与建图输入辅助类型 [P.186, P.188] =====
typedef enum { DG, DN, UDG, UDN } GraphKind; // 有向图、有向网、无向图、无向网
typedef struct {
    VexType v1, v2;                          // 边（弧）的两个端点
    int     weight;                          // 权值
} ArcInfo;                                   // 边（弧）输入信息类型

// ===== 1. 数组表示法（邻接矩阵）[P.186–P.189] =====
typedef struct ArcCell {
    VRType   adj;                            // 无权图 1/0；带权网为权值（无边为 INFINITY）
    InfoType info;                           // 弧相关信息
} ArcCell, **AdjMatrix;                      // 二维动态邻接矩阵类型

typedef struct {
    VexType  *vexs;                          // 顶点动态数组
    AdjMatrix arcs;                          // n×n 邻接矩阵
    int       n, a;                          // 当前顶点数 n、弧（边）数 a
    GraphKind kind;                          // 图种类标志
    int       count;                         // 内置计数器
    int      *visited;                       // 访问标志动态数组
    int      *curs;                          // 迭代位标向量（支持 O(1) 状态推进的 NextAdjVex）
} *MGraph;                                   // 邻接矩阵图指针类型

MGraph    MakeGraph(GraphKind kind, VexType *V, int n, ArcInfo *A, int e); // 算法 7.1 [P.188]：按种类分派建图
MGraph    MakeDG(VexType *V, int n, ArcInfo *A, int e);                    // [P.188] 建有向图
MGraph    MakeDN(VexType *V, int n, ArcInfo *A, int e);                    // [P.188] 建有向网
MGraph    MakeUDG(VexType *V, int n, ArcInfo *A, int e);                   // [P.188] 建无向图
MGraph    MakeUDN(VexType *V, int n, ArcInfo *A, int e);                   // 算法 7.2 [P.188–189]：建无向网
AdjMatrix callocAdjMatrix(int n);                                          // [P.188] 动态分配 n×n 邻接矩阵
int       LocateVex(MGraph G, VexType u);                                  // [P.188] 返回顶点 u 序号，不存在返 -1

// ===== 2. 邻接表表示法（考试最高频！）[P.189–P.191] =====
typedef struct ArcNode {
    int             adjvex;                  // 该弧指向的邻接顶点序号
    struct ArcNode *nextarc;                 // 指向下一条弧的指针
    WeightType      weight;                  // 弧权值
    InfoType        info;                    // 弧其他信息
} ArcNode, *ArcNP;                           // 弧节点类型、弧指针类型

typedef struct {
    VexType  data;                           // 顶点数据
    ArcNode *firstarc;                       // 指向第一条依附该顶点的弧
} VNode, *AdjList;                           // 顶点类型、顶点动态数组指针

typedef struct {
    AdjList   vexs;                          // 顶点动态数组（注意第 2 版为 vexs，非 vertices）
    int       n, a;                          // 顶点数 n、弧（边）数 a（注意第 2 版为 n, a）
    GraphKind kind;                          // 图种类标志
    int      *visited;                       // 内置访问标志数组
    ArcNP    *curs;                          // 邻接表迭代指针数组（支持 O(1) NextAdjVex）
} *ALGraph;                                  // 邻接表图指针类型

int     FirstAdjVex(ALGraph G, int v);                                     // [P.190] 返回 v 的第一个邻接点序号，无则 -1
int     NextAdjVex(ALGraph G, int v);                                      // [P.190] 沿 G->curs[v] 返回下一个邻接点序号，无则 -1
ALGraph MakeALG_DG(VexType *vs, int n, ArcInfo *as, int e);                // 算法 7.3 [P.191]：建有向图邻接表

// ===== 3. 有向图十字链表 [P.192–P.193] =====
typedef struct ArcBox {
    int            tailvex, headvex;         // 弧尾、弧头顶点序号
    struct ArcBox *hlink, *tlink;            // 同弧头下一弧、同弧尾下一弧
    InfoType      *info;                     // 弧信息指针
} ArcBox, *ArcBP;
typedef struct {
    VexType data;                            // 顶点数据
    ArcBox *firstin, *firstout;              // 第一条入弧、第一条出弧
} VexNode;
typedef struct {
    VexNode  *xlist;                         // 表头动态数组
    int       n, a;                          // 顶点数、弧数
    GraphKind kind;                          // 图种类
    Status   *visited;                       // 标志数组
    ArcBP    *hcurs, *tcurs;                 // 入弧链/出弧链迭代指针数组
} *OLGraph;                                  // 十字链表图指针类型

OLGraph MakeDG(VexType *v, int n, ArcInfo *ve, int e);                     // 算法 7.4 [P.193]：建有向图十字链表

// ===== 4. 无向图邻接多重表 [P.194–P.195] =====
typedef enum { unvisited, visited } VisitIf; // （注：书 P.194 原文误印作 emnu）
typedef struct EBox {
    VisitIf      mark;                       // 边访问标记
    int          ivex, jvex;                 // 边依附的两个顶点序号
    struct EBox *ilink, *jlink;              // 分别指向依附 ivex、jvex 的下一条边
    InfoType    *info;                       // 边信息指针
    VRType       weight;                     // 权值（无权图置 1）
} EBox;
typedef struct VexBox {
    VertexType data;                         // 顶点数据
    EBox      *firstedge;                    // 指向第一条依附该顶点的边
} VexBox;
typedef struct {
    VexBox *adjmulist[MAX_VERTEX_NUM];       // 表头数组
    int     vexnum, edgenum;                 // 顶点数、边数
} AMLGraph;                                  // 邻接多重表类型（非指针 typedef）
```

## 7.3 遍历、生成树、最小生成树、最短路径与拓扑排序 `[P.196–P.220]`

```c
// ===== 7.3 图的深度优先与广度优先遍历 [P.196–P.198] =====
// 标志常量：UNVisited / Visited
void DFS(Graph G, int v);                                         // 算法 7.5 [P.196]：从顶点 v 递归 DFS
void DFSTrav(Graph G, Status (*Visit)(int v));                    // 算法 7.5 [P.196]：全图 DFS 遍历
void BFSTrav(Graph G, Status (*Visit)(int v));                    // 算法 7.6 [P.197–198]：队列非递归全图 BFS

// ===== 7.4.1 深度优先生成树与生成森林 [P.199] =====
CSTree DFSTree(Graph G, int v, CSTree T);                         // 算法 7.7 [P.199]：从 v 建立以 T 为根的 DFS 生成树
CSTree DFSForest(Graph G);                                        // 算法 7.7 [P.199]：建立无向图 DFS 生成森林（孩子-兄弟链表）

// ===== 7.4.3 最小生成树（Prim & Kruskal，均依赖 6.4 小顶堆 / 6.7 并查集）[P.205–P.208] =====
typedef struct {
    VexType adjIdx;                          // 当前最小权值边的邻接点序号
    VRType  lowcost;                         // 当前最小权值
} CloseInfo;
// CloseInfo closedge[MAX_VEX_NUM]; int hpos[MAX_VEX_NUM];
// 内部调用辅助：InitMGraph(V, n, UDN)、InitHeap/Insert/DelTop/SiftUp(H, hpos[j])/FreeHeap
MGraph  MiniSpanTree_PRIM(MGraph G, VexType u);                   // 算法 7.9 [P.205–206]：Prim 算法（小顶堆辅助）

typedef struct {
    int        v, w;                         // 边两端点序号
    WeightType weight;                       // 边权值
} RcdType, HElemType;
// 内部调用辅助：InitALG(n, UDN)、InsertArc_AL(T, v, w, weight)、ReformHeap(edges, e)、InitUFSet_ALG/Union/FreeUFSet
Heap    MakeEdgeHeap(ALGraph G);                                  // 算法 7.10 [P.207–208]：由无向网边集构造小顶堆
ALGraph Kruskal(ALGraph G);                                       // 算法 7.10 [P.208]：Kruskal 算法（小顶堆 + 并查集）

// ===== 7.5 最短路径（Dijkstra & Floyd；Dijkstra 依赖 6.4 小顶堆）[P.213–P.216] =====
typedef struct {
    int prev;                                // 当前最短路径上的前驱顶点位序
    int lowcost;                             // 当前最短路径长度
} DistInfo;
// DistInfo Dist[MAX_VEX_NUM]; int hpos[MAX_VEX_NUM]; // 内部调用 InitHeap/Insert/DelTop/SiftUp(H, hpos[j])/FreeHeap
void OutputPath(ALGraph G, DistInfo *Dist, int k);                // 算法 7.12 [P.214]：沿 prev 递归正向输出源点到 k 的路径
void ShortestPath_DIJ(ALGraph G, int i);                          // 算法 7.12 [P.214]：Dijkstra 单源最短路径（结果存全局 Dist）
void ShortestPath_FLOYD(MGraph G, PathMatrix P[], DistancMatrix D); // 算法 7.13 [P.216]：Floyd 多源最短路径

// ===== 7.6.2 有向无环图（AOV 网）拓扑排序 [P.220] =====
Status TopologicalSort(ALGraph G);                                // 算法 7.14 [P.220]：邻接表入度队列拓扑排序（无环返 OK，有环返 ERROR）
```

---

# 9. 查找 `[P.254–P.333]`

> ❌ 已排除：`9.1.3 静态树表`、`9.2.3 红黑树`、`B+ 树`、`9.2.5 跳跃表`、`9.2.6 键树（Trie）`、`9.4 布隆过滤器`（及 9.3.3 中扩展的布谷鸟散列）。

## 9.0 关键字比较宏与比较函数约定 `[P.256]`

```c
// ===== 数值型 / 字符串型关键字比较宏 [P.256] =====
// 数值型：EQ(a,b) ((a)==(b))，LT(a,b) ((a)<(b))，LQ(a,b) ((a)<=(b))，GT(a,b) ((a)>(b))，GQ(a,b) ((a)>=(b))
// 字符串：
#define EQ(a, b) (!strcmp((a), (b)))
#define LT(a, b) (strcmp((a), (b)) < 0)
#define LQ(a, b) (strcmp((a), (b)) <= 0)
#define GT(a, b) (strcmp((a), (b)) > 0)
#define GQ(a, b) (strcmp((a), (b)) >= 0)
// 结构型元素可定义比较函数：Status LT(ElemType a, ElemType b) { return a.key < b.key; }
```

## 9.1 静态查找表（顺序查找与折半查找）`[P.256–P.266]`

```c
// ===== ADT StaticSearchTable 基本操作 [P.256] =====
MakeST(es, n);                   // 由 es 前 n 个元素构造静态查找表
FreeST(ST);                      // 回收 ST，返回 NULL
Search(ST, key);                 // 查找关键字等于 key 的元素，无则返回 nullE 或 0
Traverse(ST, Visit());           // 遍历静态查找表

// ===== 静态查找表顺序存储结构（0 号单元留作哨兵，有效元素存 1..len）[P.256–P.257] =====
typedef struct {
    ElemType *elem;              // 数据元素存储基址（分配 len+1 单元，0 号单元留空作哨兵）
    int       len;               // 表长度
} *SSTable;                      // 静态查找表指针类型

// ===== 静态查找核心函数 [P.257, P.260] =====
SSTable MakeST(ElemType *es, int n);           // [P.257] 由 es[0..n-1] 构造静态查找表（复制到 elem[1..n]）
int     Search_Seq(SSTable ST, KeyType key);   // 算法 9.1 [P.257]：带 0 号哨兵顺序查找，返回位序（无则 0）
int     Search_Bin(SSTable ST, KeyType key);   // 算法 9.2 [P.260]：有序表折半查找，返回位序（无则 0）
// 注：§9.1.4 分块查找（索引顺序表）[P.265–266] 仅考原理与 ASL 公式，教材未另设专用代码结构
```

## 9.2 动态查找表：二叉排序树（BST）`[P.267–P.271]`

```c
// ===== ADT DynamicSearchTable 基本操作 [P.267] =====
InitDSTable();                   // 构造空动态查找表
FreeDSTable(DT);                 // 回收 DT，返回 NULL
FindMin(DT);                     // 返回关键字最小的元素位置，空表返 NULL
FindMax(DT);                     // 返回关键字最大的元素位置，空表返 NULL
Find(DT, e);                     // 查找与 e 关键字相同的元素位置，无则 NULL
InsertDST(DT, e);                // 若不存在同关键字元素，则插入 e
DeleteDST(DT, key);              // 删除关键字等于 key 的元素
TraverseDST(DT, Visit());        // 遍历动态查找表

// ===== 二叉排序树存储结构（直接复用二叉链表）[P.268] =====
typedef struct BiTNode {
    ElemType        data;        // 数据元素，内含关键字域 key
    struct BiTNode *lchild, *rchild;
} BiTNode, *BiTree;

// ===== BST 核心算法函数 [P.268–P.271] =====
BiTNode *FindMin(BiTree T, BiTNode **p);       // 算法 9.5 [P.268]：递归找最小元素节点，*p 带回其双亲指针
BiTNode *FindMax(BiTree T, BiTNode **p);       // 算法 9.5 [P.268]：迭代找最大元素节点，*p 带回其双亲指针
BiTNode *Find(BiTree T, ElemType e);           // 算法 9.6 [P.268]：递归查找元素 e，返回节点指针或 NULL
BiTree   InsertBST(BiTree T, ElemType e);      // 算法 9.7 [P.269]：递归插入 e（不重复插），返回插入后根指针
BiTree   DeleteBST(BiTree T, ElemType e);      // 算法 9.8 [P.270–271]：删除 e（双孩子用直接前驱顶替），返回根指针
```

## 9.3 动态查找表：平衡二叉树（AVL 树）`[P.273–P.279]`

```c
// ===== AVL 树存储结构（第 2 版在节点内存储子树高度域 h，空树高度为 0）[P.274] =====
typedef struct AvlNode {
    KeyType         key;         // 关键字域（应用时可增设其他数据域）
    struct AvlNode *lchild, *rchild; // 左右孩子指针域
    int             h;           // 以本节点为根的子树高度
} AvlNode, *AvlTree;             // 节点类型、AVL 树指针类型

// ===== AVL 树辅助、旋转与插删算法 [P.275–P.279] =====
int      getHeight(AvlNode *node);             // [P.275] 取节点高度（NULL 返 0）
void     updateHeight(AvlNode *node);          // [P.275] 更新高度为 1 + max(左高, 右高)
AvlNode *R_Rotate(AvlNode *n2);                // 算法 9.9  [P.276]：LL 失衡单向右旋，返回新根（L_Rotate 对称）
AvlNode *L_R_Rotate(AvlNode *n3);              // 算法 9.10 [P.277]：LR 失衡先左后右双旋（R_L_Rotate 对称；书原文返回型作 Position）
AvlTree  AvlInsert(AvlTree T, KeyType key);    // 算法 9.11 [P.277–278]：递归插入并回溯调平，返回根指针
AvlNode *findSuccessor(AvlNode *node);         // [P.278] 找右子树最小节点（中序后继）
AvlTree  AvlDelete(AvlNode *T, KeyType key);   // 算法 9.12 [P.278]：递归删除并调平，返回根指针
int      getBalanceFactor(AvlNode *node);      // 算法 9.13 [P.278]：计算平衡因子 getHeight(lchild) - getHeight(rchild)
AvlNode *balance(AvlNode *node);               // 算法 9.13 [P.278–279]：按平衡因子 >1 或 <-1 执行单/双旋维护平衡
```

## 9.4 动态查找表：B 树（不含 B+ 树）`[P.288–P.299]`

```c
// ===== m 阶 B 树三叉链表存储结构与查找结果类型 [P.290] =====
#define m 3                                    // B 树的阶（示例暂设 3）
#define MIN_KEYS ((m + 1) / 2 - 1)             // 非根节点最少关键字个数 ceil(m/2)-1

typedef struct Node {
    int          n;                            // 节点中当前关键字个数
    KeyType      keys[m + 1];                  // 关键字向量，keys[0] 未用，有效为 keys[1..n]
    struct Node *kids[m + 1];                  // 子树指针向量，有效为 kids[0..n]
    struct Node *parent;                       // 双亲节点指针
    int          pci;                          // 本节点是父节点的第 pci 个孩子（插删回溯辅助）
} Node, *BTree;                                // B 树节点类型、B 树指针类型

typedef struct {
    Node *pt;                                  // 指向找到的节点（或应插入的底层叶节点；书 P.290 印作 BTNode *pt）
    int   i;                                   // 节点中关键字序号（1..m）
    int   tag;                                 // 1：查找成功；0：查找失败
} Result;                                      // B 树查找结果类型

// ===== B 树查找、插入分裂与删除合并算法 [P.290, P.294–P.299] =====
int    Find(Node *p, KeyType key);             // 算法 9.20 [P.290]：在节点 p 内顺序查找 key 位置或插入位 i
Result Search(BTree T, KeyType key);           // 算法 9.20 [P.290]：在 m 阶 B 树中查找 key，返回 Result
void   Add(BTree q, int i, KeyType key, BTree ap); // 算法 9.21 [P.294]：在 q 的位置 i 后插入 key 及右子树 ap
BTree  Split(Node *q, int s);                  // 算法 9.21 [P.294–295]：分裂 q，将 s 后一半迁入新节点 sp 返回
BTree  NewRoot(Node *lp, KeyType key, Node *rp);// 算法 9.21 [P.295]：生成含 key 与左右孩子 lp/rp 的新根
BTree  Insert(BTree T, KeyType key, Node *q, int i); // 算法 9.21 [P.295]：插入并在满 m 键时自底向上分裂，返回根
void   Merge_children(Node *parent, int idx);  // 算法 9.22 [P.297]：合并 parent 的第 idx-1 与 idx 两个子节点
void   borrow_from_left(Node *parent, int idx);// 算法 9.22 [P.297–298]：向富裕左兄弟借一键（borrow_from_right 对称）
BTree  Restore(BTree T, Node *node, int idx);  // 算法 9.22 [P.298]：删除后自底向上借键/合并恢复 B 树性质
BTree  Successor(Node *node, int idx);         // 算法 9.22 [P.298]：找非叶键的中序后继所在叶节点
void   Remove(Node *node, int idx);            // 算法 9.22 [P.298]：从叶节点删除第 idx 个键
BTree  Delete_rec(BTree T, Node *p, int i);    // 算法 9.22 [P.298–299]：删除辅函数（主函数 Delete 处印作 Delete_aux）
BTree  Delete(BTree T, KeyType key);           // 算法 9.22 [P.299]：B 树删除主函数，返回根指针
```

## 9.5 散列表（哈希表：链地址法与开放定址法）`[P.318–P.325]`

```c
// ===== 通用字符串散列函数 [P.318] =====
int hash(char *k, int M);                      // [P.318] Horner 霍纳法字符串模 M 散列（基数 127）
int hashU(char *v, int m);                     // 算法 9.30 [P.318]：字符串通用模 m 散列（伪随机递推系数）

// ===== 1. 链地址法（拉链散列表）[P.320–P.322] =====
// int hashsize[] = { 7, 13, 23, 47, 83, 127, 251, 509, 1021, 2039, ... };
typedef struct {
    LinkList *lists;                           // 链表头指针动态数组（每桶一条无头结点单链表）
    int       size;                            // 向量长度（当前素数表长）
    int       sizeIdx;                         // hashsize[] 中的素数索引
    int       count;                           // 表中当前元素总数
} *ChainHT;                                    // 拉链散列表指针类型

ChainHT InitChainHT(int sizeIdx);              // [P.320] 构造空拉链散列表（表长 hashsize[sizeIdx]）
LNode  *Contains(LinkList L, int key);         // 算法 9.31 [P.321]：在桶链表 L 中查关键字 key
LNode  *Search(ChainHT HT, ElemType e);        // 算法 9.31 [P.321]：在拉链散列表 HT 中查找 e，返回结点指针或 NULL
void    Insert(ChainHT HT, ElemType e);        // 算法 9.32 [P.321]：头插法插入 e；count > size 时触发 Rehash
void    Rehash(ChainHT HT);                    // 算法 9.33 [P.321]：按下一素数扩容重建拉链散列表
void    Delete(ChainHT HT, ElemType e);        // 算法 9.34 [P.322]：从拉链散列表删除元素 e

// ===== 2. 开放定址法（开放定址散列表）[P.322–P.325] =====
#define NULLKEY -1                             // 空键标志（假设关键字非负）
#define MAX_IDX  9                             // 素数表最大索引
#define MIN_LF   0.2                           // 装载因子下限
#define MAX_LF   0.8                           // 装载因子上限
// 状态常量：SUCCESS / UNSUCCESS / DUPLICATE

typedef struct {
    ElemType *es;                              // 动态记录数组（空槽 key 置 NULLKEY）
    int       size;                            // 当前容量（素数表长）
    int       sizeIdx;                         // 素数表索引
    int       count;                           // 当前记录个数
    int       i;                               // 本轮当前探查次数
    int       hi;                              // 当前（第 i 次）探查所得散列地址
    float     maxLf;                           // 装载因子上限
} *OpenHT;                                     // 开放定址散列表指针类型

OpenHT InitOpenHT(int sizeIdx, float maxLf);   // [P.323] 构造空开放定址散列表（全部置 NULLKEY）
int    Hash(OpenHT HT, int k);                 // [P.323] 除留余数散列，结果存 HT->hi 并返回
int    Probe(OpenHT HT);                       // [P.323] 开放定址线性探测下一地址：(HT->hi + 1) % HT->size
Status Search(OpenHT HT, KeyType K);           // 算法 9.35 [P.324]：查 K，成功地址存 HT->hi 返 SUCCESS，否则为插入位返 UNSUCCESS
void   Rehash(OpenHT HT);                      // 算法 9.36 [P.324]：取更大素数扩容并重新插入全部非空元素
Status Insert(OpenHT HT, ElemType e);          // 算法 9.36 [P.324]：已存在返 DUPLICATE；装满/超限先 Rehash 再插入
void   Delete(OpenHT HT, ElemType e);          // 算法 9.37 [P.324–325]：置空后顺探测链重插后续受影响元素
// 3. 再散列函数族 [P.325]：
int    Hash(OpenHT HT, KeyType key);           // [P.325] 双重散列组合：(Hash1(key) + i*Hash2(key) + i*i) % HT->size
int    hashUi(int i, int size, char *key);     // [P.325] 伪随机系数序列第 i 个字符串散列函数
```

---

## 考前 3 分钟速背总表：全书 24 个核心存储类型与关键字段

| 章节 | 结构名称 | 第 2 版句柄类型 | 核心字段速记（考试直接用！） | 页码 |
| :---: | :--- | :--- | :--- | :---: |
| **Ch.2** | 顺序表 | `*SqList` (`*List`) | `elem`, `len`, `size`, `inc` | P.26 |
| **Ch.2** | 单链表 / 循环链表 | `LNode, *LinkList` | `data`, `next`（默认带头结点） | P.35 |
| **Ch.2** | 双向循环链表 | `DuLNode, *DuLinkList` | `data`, `prev`, `next` | P.40 |
| **Ch.2** | 线性链表新实现 | `*NLinkList` | `head`, `tail`, `len`（结点指针 `NLink`） | P.42 |
| **Ch.3** | 顺序栈 | `*SqStack` | `base`, `top`, `size`（空：`top==base`） | P.49 |
| **Ch.3** | 链队列 | `*LinkQueue` | `front`, `rear`（结点 `QNode: data, next`） | P.68 |
| **Ch.3** | 循环队列 | `*SqQueue` | `base`, `front`, `rear`, `size`（满：`(rear+1)%size==front`） | P.71 |
| **Ch.4** | 短串 | `SStr` (`char *`) | `S[0]` 存长（`<=254`），`S[1..len]` 串值，`S[len+1]='\0'` | P.83 |
| **Ch.4** | 长串 | `*LStr` | `sv`, `len`, `size` | P.87 |
| **Ch.4** | 块链串 | `*CLStr` | `head`, `tail`, `len`（块 `Chunk: sv[CHUNKSIZE], next`） | P.89 |
| **Ch.5** | 广义表（头尾链表） | `GLNode, *GList` | `tag` (`ATOM/LIST`), `union { atom; ptr.{hp, tp}; }` | P.124 |
| **Ch.5** | 广义表（扩展线性） | `GLNode2, *GList2` | `tag`, `union { atom; hp; }`, `tp` | P.124 |
| **Ch.6** | 二叉树（顺 / 链） | `SqBiTree` / `BiTNode, *BiTree` | 顺序复用 `SqList`；链式：`data`, `lchild`, `rchild` | P.141–142 |
| **Ch.6** | 线索二叉树 | `BiThrNode, *BiThrTree` | `data`, `lchild`, `rchild`, `LTag`, `RTag` (`Link/Thread`) | P.150 |
| **Ch.6** | 【依赖】堆与优先队列 | `Heap` (`SqList`) | `elem[1..len]`（`0` 空闲）+ `Prior(x,y)`（供 HFTree/Prim/Kruskal/DIJ） | P.153 |
| **Ch.6** | 哈夫曼树 | `HFTNode, *HFTree` | `weight`, `data`, `lchild`, `rchild`（不含 6.5.2 编/译码） | P.160 |
| **Ch.6** | 树（双亲/孩子/孩兄） | `*PTree` / `*CTree` / `*CSTree` | `PTNode(data,parent)` / `CTBox(data,firstChild)` / `CSNode(data,firstChild,nextSib)` | P.164–166 |
| **Ch.6** | 【依赖】并查集 | `UFSet` (`PTree`) | `nodes[1..n](data, parent)`（根 `parent<0` 存 `-集大小`，供 Kruskal） | P.172 |
| **Ch.7** | 图（邻接矩阵） | `*MGraph` | `vexs`, `arcs` (`adj, info`), `n`, `a`, `kind`, `visited`, `curs` | P.186–187 |
| **Ch.7** | 图（邻接表） | `*ALGraph` | `vexs[i](data, firstarc)` → `ArcNode(adjvex, nextarc, weight, info)`; `n`, `a`, `visited`, `curs` | P.189–190 |
| **Ch.7** | 图（十字链表/多重表） | `*OLGraph` / `AMLGraph` | `ArcBox(tailvex,headvex,hlink,tlink)` / `EBox(mark,ivex,jvex,ilink,jlink)` | P.192–195 |
| **Ch.9** | 静态查找表 | `*SSTable` | `elem`（`0` 号作哨兵，`1..len` 存数据）, `len` | P.256–257 |
| **Ch.9** | AVL 树 / B 树 | `AvlNode, *AvlTree` / `Node, *BTree` | AVL：`key, lchild, rchild, h`；B 树：`n, keys[m+1], kids[m+1], parent, pci` | P.274, P.290 |
| **Ch.9** | 散列表（拉链 / 开放） | `*ChainHT` / `*OpenHT` | 拉链：`lists, size, sizeIdx, count`；开放：`es, size, sizeIdx, count, i, hi, maxLf` | P.320, P.323 |
