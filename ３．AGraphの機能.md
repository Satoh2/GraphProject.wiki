これらの機能は先に示した3つの関数のみ用いて実装しています。
実験を行うのに必要十分な機能は備えていると思います。

## 距離の計算
#### `int CalcDistanceBFS(int node1, int node2)`
幅優先探索(BFS:Breadth-First Serch)で`node1`と`node2`の間の距離を求めます。
最短経路選択アルゴリズムを実装したとき、そのデバッグなどに利用できます。

## 故障頂点の設定と故障の確認
#### `void GenerateFaults(double faultRatio)`と`bool IsFault(int node)`
`void GenerateFaults(double faultRatio)`は故障率`faultRatio`(0~1)に合わせて故障ノードを設定します。
`bool IsFault(const Node &node)`は`node`が故障か否かを返します。

## 連結か確認
#### `bool IsConnected(int node1, int node2)`
`node1`と`node2`が非故障な経路で結ばれるか否かを返します。
深さ優先探索を行っています。

## 出発ノードと目的ノードを取得
#### `void GetNodePair(int &node1, int &node2)`
引数の`node1`と`node2`に、非故障な経路で結ばれるような2ノードを設定します。

## ルーティング
#### `int Routing(int node1, int node2, std::function<int(int, int)> getNext, int path[], int maxSteps)`
経路選択関数`getNext`を用いて`node1`から`node2`へのルーティングを行い、ステップ数を返します。
`path[i]`に経路中のi番目の頂点を記録し、ステップ数が`maxSteps`を超えたら失敗とみなし、-1を返します。
このため、配列`path`の長さはmaxSteps+1以上である必要があります。

`getNext`は`node1`の隣接ノードを１つ返すことを期待します。
普通であれば、`node2`まで到達できる可能性の高い非故障な隣接ノードを返すものを指定してください。
ただし、`routing`内で隣接チェックや非故障チェックはしていないので、必要があれば`path`を見て確認してください。
