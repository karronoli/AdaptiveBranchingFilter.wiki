[C++活用DSPプログラミング](http://www.cqpub.co.jp/hanbai/books/MIF/MIFZ200606.htm) の
”第5章　IIRフィルタのプログラムの作成” を適宜引用しつつ自分なりにまとめようと思う．

## IIR(Infinite Impulse Response)
ディジタルフィルタの一種．
![直接型Ⅱの1次の IIR](./iir-n1-latice.png)
これは入力 x[n] が1点入ってきたらそれに応じて出力 y[n] が1点出てくる直接型Ⅱの1次のIIRフィルタである．
また係数 u[n] を組み合わせることで直接型Ⅱの差分方程式ができる．

1次（遅延器が1つ）なので M = 1、信号が入る前は u[n - 1] = 0 として計算する．

### 図の左側を計算する （右側の係数のところを見ない）
M = 1 で u[n] を図中の定義通り解釈すると
![`a_1*u[n-1]+x[n]`](https://latex.codecogs.com/gif.latex?a_1*u[n-1]+x[n]) となる．
これは図の左側の加算器を見た通りの数式になってる．
次数が高ければ
![`a_1*u[n-1]`](https://latex.codecogs.com/gif.latex?a_1*u[n-1]+x[n])
だった部分がシグマによってどんどん足されて
![`a_1*u[n-1]+a_2*u[n-2]+a_3*u[n-3]+..`](https://latex.codecogs.com/gif.latex?a_1*u[n-1]+a_2*u[n-2]+a_3*u[n-3]+..)
とつながって u[n] が計算できる．これを C++ で書くとこのように書ける．

```cpp
// inline double IIR_Direct2<T, nOrd>::Execute(const float xin) にて

T utmp = xin;
for (int m = 0; m < nOrd; m++ ) utmp = utmp + ak[m] * un[m + 1];
un[0] = utmp;
```

見ての通りシグマの部分を for 文で足していく．
`template <class T, int nOrd>` という宣言で持って `T` には double や
float などの数値を扱える型，`nOrd` にはフィルタの次数を渡す．
また数式の u[n - m] の部分はプログラム中では `un[m + 1]` としていて
`m` が増えるたびに遅延器を1つ通った後の出力を表わしている．
今回のように1次の IIR だとこの for 文は1度しか実行されず，
![`utmp=x[n]+ak[1]*un[1]`](https://latex.codecogs.com/gif.latex?utmp=x[n]+ak[1]*un[1])
となる．
図の記号で言うと `ak[1]` は
![`a_1`](https://latex.codecogs.com/gif.latex?a_1)
， `un[1]` は u[n - 1] となる．
このプログラムでは次数が高ければ `utmp` の結果にさらに 係数 * 遅延器 の出力を計算して足す．
最後に `utmp` は数式で言うと u[n]，プログラムで言うと `un[0]` に当たるので
代入して終了．

但し，ここで注意するのが for 文で足し合わせるときの符号で `ak[n]` に -1 を掛けるか
加算器で `ak[n] * un[n+1]` の各結果に -1 を掛けるかする．
図だと負の符号が書いてない．どうも工学と数学で書き方の流儀が違うのでとりあえずどっちにも合わせてない．
![`ak[n]*un[n+1]`](https://latex.codecogs.com/gif.latex?ak[n]*un[n+1])
良く分からないけど結局の所は伝達関数があったら手計算ででも差分方程式に戻して確認すると確実かと思う．(実経験)

### 図の右側を計算する （左側の係数のところを見ない）
これで u[n] が分かったので次は y[n] を計算する．
といっても u[n] の計算の要領は全く同じ．今度は図の右側に注目する．
そして遅延器の値と係数を書けたものを全部足す．プログラムで言うと以下のようになる．

```cpp
T yn = 0.0;
for (int m = 0; m <= nOrd; m++) yn = yn + bk[m] * un[m];
```

さっきとの違いは for 文の条件が `m <= nOrd` になったこと．
右側を計算するときは掛け算器が一つ多くなるので注意．この図では
![`b_0`](https://latex.codecogs.com/gif.latex?b_0)
が `bk[0]` になる．
![`b_1`](https://latex.codecogs.com/gif.latex?b_1)
はたまたま今回は1倍のものが欲しいので乗算の記号は書いてないけど
`bk[1]` になる．
ということで結果として
![`bk[0]*un[0]+bk[1]*un[1]`](https://latex.codecogs.com/gif.latex?bk[0]*un[0]+bk[1]*un[1])
を計算する．

### 結果

最後に遅延器の値を一つずつずらし，結果を返して終了．

```cpp
for (int m = nOrd; m > 0; m--) un[m] = un[m - 1];
return yn;
```

----

ちなみに図中の回路だとラティス型構成に置き換えれる係数だったら乗算器が一個減ってこんなコードが書ける．

```cpp
//lattice test
tmp1 = alpha * (x - z.get());
y = tmp1 + z.get()
z.set(x + tmp1)
```
