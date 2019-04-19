## おまじない
`import matplotlib.pyplot as plt`が最初に必要

## プロットしてみよう
`plt.plot(x,y,"o-",c="b",lw=1,label="example",clip_on=False)`

何もなしで`" "`で囲むとmarkerとline styleの指定になる(ただしyの直後に置いた場合のみ、color指定の後に何もなしでmarkerを指定するとエラーになる)

markerは次のリンクを参照(https://matplotlib.org/api/markers_api.html )

line styleは次のリンクを参照(https://matplotlib.org/gallery/lines_bars_and_markers/line_styles_reference.html )

`c`は`color`、色の一覧は次のリンクを参照(https://matplotlib.org/examples/color/named_colors.html )

`lw`は`linewidth`

`label`はlegendに載せるラベル

`clip_on`はFalseにすると軸上でマーカーが切れないようにできる

## 図の大きさの調整(必ずしも必要ない)
`plt.axes([x,y,l,h])`x:図の横方向の位置 y:図の縦方向の位置 l:図の横幅 h:図の高さ

## 軸ラベル
`plt.xlabel("hogehoge")`x軸ラベル

`plt.ylabel("fugafuga")`y軸ラベル

## 描画範囲指定
`plt.xlim(min,max)`x軸範囲

`plt.ylim(min,max)`y軸範囲

