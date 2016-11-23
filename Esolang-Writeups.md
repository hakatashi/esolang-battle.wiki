Esolang Battler で自分が問いた言語の解説をするページです。

# Pyth (hakatashi)

```
iz2
```

Codegolf界隈でよく見かける言語。中身がPythonなのでやるだけ。

`iz2`は`int(raw_input(), 2)`と等価。

# CJam (hakatashi)

```
q1/2b
```

これもCodegolf界隈でよく見かける言語。スタックベース。

最初`q2b`でいけると思ったら[bコマンド](https://sourceforge.net/p/cjam/wiki/Basic%20operators/#b)は文字列を引数に取ると各桁を文字コードとして扱うらしい。解せぬ。

なので一旦配列に変換する必要がある。

```
q 入力を受け取る
1/ 1文字ずつ区切って配列にする
2b 基数2で整数に変換
```

最後のスタックの状態が暗黙的に出力される。

# Snowman (hakatashi)

```
)vg:48nS;a
M?(""*:?)0
_:?)@@2nM_
?)nAdu@@10
_NmO?)10nD
nF;aM?(#[w
RaC*;31bR#
:tSsP;aEvn
```

やるだけじゃない言語。

[ドキュメント](https://github.com/KeyboardFire/snowman-lang/blob/master/doc/snowman.md#variables)を読むとわかるが使える変数は環状に配置された8個の変数だけ(この8がSnowmanらしい)。この変数をぐるぐる回しながら目的の処理を書く必要がある。

プログラムには任意の場所に空白文字を差し込めるので、四角く見えるのは整形してあるためである。もう少しわかりやすくすると以下になる。

```
// 入力を受け取る
) vg
// 入力のそれぞれの文字から48('0')を引く
:
  48 nS
; aM
// permavarに[]を保存(出力する文字列の各桁の配列として扱う)
? ( "" *
// 以下の処理を31回繰り返す
:
  // retを初期化
  ? ) 0 _
  // 入力のそれぞれの文字に以下を適用
  :
    // がんばる
    ? ) @@ 2 nM _
    ? ) nA du @@ 10 _ Nm O
    ? ) 10 nD nF
  ; aM
  // permavarの先頭にretを付与
  ? ( # [ wR aC *
; 31 bR
// 配列のぞれぞれを文字に変換して出力
# :
  tS sP
; aE
```

# bc (hakatashi)

```
ibase = 2;
x = read();
print x;

```

Awkの書き方を調べてたら何故かbcの解き方が出てきたので解いた。最後の改行は必須。