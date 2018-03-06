## `AGraph`とは
`AGraph`は下で説明する幾つかの機能を持った、グラフを表す抽象クラスです。
これを継承してそれぞれのグラフのクラスを作ることで、これらの機能を利用して実験を楽に行なえます。

## ノードの扱いについて
`AGraph`はノードをint型の整数で扱います。
頂点数NのグラフGが持つ頂点は0からN-1の整数です。
キューブやメッシュ、トーラスなどの頂点がn進数で表せるグラフであれば、特別意識することもなく使えると思います。
パンケーキグラフやスターグラフなど、頂点が順列で表されるグラフは順列を変換する必要があります。
「順列 辞書順」などで検索すれば色々出てきます。

## `AGraph`の核となる部分
`AGraph`の一番基本的な部分だけ抜粋すると、以下のようになります。

    class AGraph
    {
    protected:
        int Dimension;

    public:
        // Returns degree of node
        virtual int GetDegree(int node) const = 0;

        // Returns nodenum
        virtual int GetNodeNum() const = 0;

        // Getter for Dimension
        int GetDimension() const;

        // Setter for Dimension
        void SetDimension(int dim);

        // Returns i-th neighbor of node
        virtual Node GetNeighbor(int node, int i) const = 0;
    }

メンバ変数`Dimension`はグラフの次元数を表していて、メンバ関数`int GetDimension()`、`void SetDimension(int dim)`は`Dimension`のアクセサです。

#### `int GetDegree(int node)`
`node`の次数を返す関数です。
非正則なグラフではノードによって次数が異なるので引数をとります。

#### `int GetNodeNum()`
グラフのノード数を返す関数です。
`Dimension`などから計算してください。

#### `Node GetNeighbor(int node, int i)`
`node`の`i`番目(0 <= i < GetDegree(node))の隣接頂点を返します。
このとき、`i`によってそれぞれ別の隣接頂点を返すようにしてください。

これらは純粋仮想関数です。
純粋仮想関数についてよく分からなければ、継承した時に必ずオーバーライドする必要がある、という認識で大丈夫です。
ノードの次数やグラフのノード数、隣接関係はグラフごとに異なるのでこれらを定義する必要があるのは当然ですね。