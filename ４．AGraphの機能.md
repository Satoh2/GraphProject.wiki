これらの機能は先に示した3つの関数のみ用いて実装しています。

### `int CalcDistanceBFS(const Node &node1, const Node &node2)`
幅優先探索(BFS:Breadth-First Serch)で`node1`と`node2`の間の距離を求めます。
最短経路選択アルゴリズムを実装したとき、そのデバッグなどに利用できます。

### `void GenerateFaults(double faultRatio)`と`bool IsFault(const Node &node)`
`void GenerateFaults(double faultRatio)`は故障率`faultRatio`(0~1)に合わせて故障ノードを設定します。
`bool IsFault(const Node &node)`は`node`が故障か否かを返します。

### `bool IsConnected(const Node &node1, const Node &node2)`
`node1`と`node2`が非故障な経路で結ばれるか否かを返します。
深さ優先探索を行っています。

### `void GetNodePair(Node &node1, Node &node2)`
引数の`node1`と`node2`に、非故障な経路で結ばれるような2ノードを設定します。
