## Pythonの何がだめか
動的型付け言語なので、変数が出てくると毎回裏で型を確認している。

そのため可読性は高いが、演算は遅い(なのでNumPyとかのライブラリが発達してるのだけれども)。

特にループ処理は致命的。

## でもループ処理したい? そんなあなたにCython!
Cythonは静的型付け言語のC/C++とPythonを組み合わせた言語で、Pythonコードをちょっといじるだけで100倍近く高速化できます!

え? C言語はできない? でも大丈夫!

Cythonの基本は「型付けしまくる」ことだけ(?)なので簡単です。

## Cythonにするときに必要なもの
`%load_ext Cython`これを最初にやっておく必要があります。

`%%cython --annotate`Cythonとして定義したい関数はこれから始まるセル(#)の中に書いて、同時に実行する必要があります(ちなみにCから呼び出すというのは(#)のセルに書き込んであり、その中で呼び出されていることを意味します)。

(#)にコードを書く前に、Cから色々なmoduleを呼び出せるようにしておきましょう。それには`cimport`を使います。たとえば`cimport numpy as np`とかです。

またC言語の組み込み関数を使うと高速になります。例えば`from libc.math cimport tanh,log,atanh,exp`を`cdef`する前に書いておけば、`cdef`の中でこれらの関数を使って演算することができるようになります。`np.tanh`とか`np.log`とかNumPyの組み込み関数はCとPythonを横断する必要があるので遅くなります。

さらに後程arrayの型付けの部分で出てくるので、`DOUBLE_t`を`ctypedef np.float64_t DOUBLE_t`と定義しておきましょう。

## 関数をCythonで定義する
`cdef function (arg):`でCythonになります。

`cdef`で定義したものはCからしか呼び出せません。すなわちPythonからその関数を呼び出したいときは`cdef`ではなく`def`にする必要があります。ちなみに`cpdef`とかいうのもあります。これはCから呼び出されるときはCythonとして、Pythonから呼び出されるときはPythonとして扱われます。

引数は下を参考に型付けしましょう。例えば`cdef function (np.ndarray[DOUBLE_t,ndim=2] A, int i, double x):`といった感じです。

## 変数の型付け
`cdef`の中で取り扱われる変数は基本的にすべて型付けしてしまいましょう。

`cdef int i,j,k`や`cdef int p=0`とすればint型として、

`cdef double x,y,z`とすればdouble型の変数として認識されます。

特にループのindexに使う変数はしっかりint型を指定しておきましょう。

## arrayの型付け
NumPyのarrayのndarrayをうまくCythonと組み合わせると爆速になります。

ただし、ndarrayの要素を参照するには、そのままのコードだと一度Pythonを介すことになり、思ったほどの高速化が望めません。そこでCから直接素をいじるには、ちゃんと型付けをしてあげる必要があります。

`cdef np.ndarray[DOUBLE_t,ndim=1] X=np.zeros(n)`とかです。

ここで出てくる`DOUBLE_t`というのは、はじめに`ctypedef np.float64_t DOUBLE_t`とちゃんと宣言しておく必要があります。

## どのくらい速いの?
1次元の熱伝導方程式を中央差分で解いた例を挙げてあります。それではPythonのみで書いた場合に比べて、コードをただ`cdef`しただけの場合、

## どこから手を付けたらいいの?