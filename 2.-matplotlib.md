## おまじない
`import matplotlib.pyplot as plt`が最初に必要

## プロットしてみよう
`plt.plot(x,y,"o-",c="b",lw=1,label="purotto",clip_on=False)`

yだけでもプロットできる

何もなしで`" "`で囲むとmarkerとline styleの指定になる(ただしyの直後に置いた場合のみ、color指定の後に何もなしでmarkerを指定するとエラーになる)

markerは次のリンクを参照(https://matplotlib.org/api/markers_api.html )

line styleは次のリンクを参照(https://matplotlib.org/gallery/lines_bars_and_markers/line_styles_reference.html )

`c`は`color`、色の一覧は次のリンクを参照(https://matplotlib.org/examples/color/named_colors.html )

`lw`は`linewidth`

`label`はlegendに載せるラベル

`clip_on`はFalseにすると軸上でマーカーが切れないようにできる

## 軸ラベル
`plt.xlabel("hogehoge")`x軸ラベル

`plt.ylabel("fugafuga")`y軸ラベル

## 描画範囲指定
`plt.xlim(min,max)`x軸範囲

`plt.ylim(min,max)`y軸範囲

## 凡例の挿入
`plt.legend(loc="best",title="hanrei-dayo",ncol=2,numpoints=1)`

`loc`は凡例の場所(best:適当、upper/lower right/left:で右上左上右下左下指定可能、centerもあった気がする)

`title`は凡例のタイトル

`ncol`は凡例中の行数

`numpoints`は凡例に表示するマーカーの数(最近デフォルトで1つになった？から気にしなくてよいかも？)

## グリッドを入れたい
`plt.grid(which='major',color='black',linestyle=':')`

`which`どのくらいの間隔でグリッドを入れるか？(major or minor)

## グラフタイトル
`plt.title("taitoru-dayo",y=1.2)`

yを調整するとタイトルの文字の高さを調整できる

## logプロット
`plt.xscale("log")`、`plt.yscale("log")`で設定可能

## 図の保存
`plt.savefig("zu.png",format='png',dpi=300,bbox_inches="tight")`

`format`はpng、jpeg、tiff、pdfで行けることを確認済み

`bbox_inches="tight"`にしないと、保存するときに軸ラベルとかタイトルが切れることがある

## 図の大きさの調整
`plt.axes([x,y,l,h])`x:図の横方向の位置 y:図の縦方向の位置 l:図の横幅 h:図の高さ

必ずしもこれは書く必要はないが、必要なら`plt.plot`する前に書くこと

## 複数の図を1枚の画像として保存したい
`plt.axes([x1,y1,l1,h1])`で1枚目の図のサイズと場所を決めて

`plt.plot(a1,b1)`で1枚目をプロット、

`plt.axes([x2,y2,l2,h2])`で2枚目の図のサイズと場所を決めて

`plt.plot(a2,b2)`で2枚目をプロット、

`plt.show()`最後に出力

とすればよい。

1回の`plt.show()`につき1枚の画像として扱われる。

`ax=fig.subplot`みたいなのもあるが個人的には`plt.axes`で一つ一つ各グラフのサイズと場所を制御した方が作りたい図を作りやすいと思う。