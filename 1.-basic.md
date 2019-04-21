## print
`print` print文、使い方は`print ("A",B)`みたいに使う。

Python 2.xと違うので注意(`print "A"`だった)。

## for loop
`for i in range (start,end,step):` forループ、コロン(:)を忘れない。

forループの中はtabでインデントが必要。

## if-else
`if (condition):` if分岐、コロン(:)を忘れない。

`elif (condition):` if分岐でさらに条件を分岐させる、コロン(:)を忘れない。

`else:` if・elif以外の場合、コロン(:)を忘れない。

if文の中はtabでインデントが必要。

## while loop
`while (condition):` whileループ、条件が成り立つ間は処理を続ける、コロン(:)を忘れない。

forループの中はtabでインデントが必要。

`while True:` 無限ループ。

`continue` ループのはじめに戻る。

`break` ループを抜ける。

`pass` 何もしない。

## list
`[]` リストの宣言、Pythonの配列のようなもの。

`a = [0,1,2,3,4]` として、 `a[2:4] = [2,3]`、 `a[:4] = [0,1,2,3]`、 `a[2:] = [2,3,4]`、
 `a[2:-1] = [2,3,4]`、 `a[0:5:2] = [0,2,4]`。

## dict
`{}` 辞書の宣言、他言語のmap（連想配列・ハッシュ）に相当する。

`num = {"carrot":1,"sandal":2,"yacht":3,"sesame":4,"rocket":5,"turkey":6,"bee":7,"whale":8,"juice":9,"strawberry":10}`
のように格納される。