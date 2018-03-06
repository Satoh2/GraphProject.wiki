ソースコードはSourceディレクトリ以下にあります。
GraphProject<br>
┗━Source<br>
　　┃　　Main.cpp<br>
　　┠━Core<br>
　　┃　　　AGraph.cpp<br>
　　┃　　　AGraph.h<br>
　　┃　　　Debug.cpp<br>
　　┃　　　Debug.h<br>
　　┠━Graphs<br>
　　┃　　　CrossedCube.cpp<br>
　　┃　　　CrossedCube.h<br>
　　┃　　　Hypercube.cpp<br>
　　┃　　　Hypercube.h<br>
　　┗━Tools<br>
　　　　　　Binary.cpp<br>
　　　　　　Binary.h<br>

`AGraph`クラスはAGraph.cppとAGraph.hに定義と実装があります。
使うときは`#include "Core/AGraph.h"`です。

Debug.hとDebug.cppはデバッグ関連のコードを適当に突っ込んでます。

Graphsディレクトリ以下はグラフのクラスです。
それぞれのファイルにそれぞれのクラスが定義と実装されています。

Tools内Binaryは、２進数を扱いやすくするために作ったクラスです。
例えば、int型の数の第iビットを表示するとき、

    int bin;
    // 普通にやると
    std::cout << ((bin >> i) & 1) << std::endl;
    
    // Binaryを使うと
    Binary b(bin)
    std::cout << b[i] << std::endl;

みたいに使えます。
コードをなるべくスッキリさせてミスを減らす用です。