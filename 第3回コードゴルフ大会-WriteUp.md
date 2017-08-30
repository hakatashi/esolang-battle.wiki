# お題

```
与えられた8桁の2進数が、三角数かどうか判定せよ。
```

## 入力

* 8桁の2進数が50個、改行(LF)区切りで与えられる。

## 出力

* 与えられた2進数が三角数なら1を、三角数でないなら0を出力せよ。都合50個の文字が出力される。
* 0は三角数である。
* 出力に含まれる空白文字は無視される。
* 0と1と空白文字以外の文字を出力してはいけない。

## 制約

* 与えられる50個の数のうち、三角数は25個含まれる。
* 含まれる25個の三角数には、255以下の三角数23個が全て含まれる。
* 重複と順序に関しては保証されない。

# 一般的なテクニック

## 2進数のパース

* 組み込み関数
  * `base`, `int`, `parseInt`, `str2nr` ...
* `eval`
  * 2進数リテラルが実装されている言語の場合、 `eval('0b' + input())` で短く書ける場合もある。
  * 後述する8倍して1足す操作と組み合わせて、 `eval('0b' + input() + '001')` ともできる。
* 上の桁から順に2倍して足す操作を繰り返す。
  * 進数という概念がない言語の場合、最悪この方法を取ることになる。
  * ビットシフトと組み合わせると便利。

## 三角数の判定

* 1から順番に下から足していき、目標の数に一致したら三角数とする。
  * 低級な言語で有効なテクニック。
  * 実際には目標の数から引いていったほうが楽な場合が多い。
* 8倍して1足した数が平方数ならば三角数。
  * 今回の大会でいちばん重要な、金科玉条のテクニック。
  * 平方根が扱える言語ではこちらのメソッドが非常に有利。
  * ちなみに、平方根した数は必ず奇数になる。
* 全列挙
  * 超低級言語の場合、最悪この方針で解ける。が、平方数23個×8桁で最低184文字を消費するのは痛い。
  * 今回の大会では本当に最初の最初でしか使われなかったイメージ。

## 平方数の判定

* `pow(int(sqrt(N)), 2) == N`
  * `sqrt` がint型を返す言語で有利。
* 1, 3, 5, 7 ... と順番に足していき、目標の数に一致したら平方数。
  * 実際にはこれをするくらいなら三角数の判定でループしたほうがまし。

## 平方根

* ...

## 整数かどうか判定

* `int(N) == N`
  * 基本。
  * 浮動小数点数と整数を暗黙に型変換する言語では `N | 0 == N` のほうが短いこともある。
* `mod 1` テクニック
  * `N % 1 == 0` なら整数
  * 真偽が反転するが、 `N % 1 > 0` のほうが短い。
  * 実際にはfloatのmodは定義されてない場合が多い。
    * `int(N * 99) % 99 == 0` とするとよい（`%` が整数への暗黙の型変換を行う場合に有利）
* `fmod` テクニック
  * libcに含まれている関数 `fmod` は浮動小数点のmodを計算する。
  * Vim, C, PHP など、意外といろんな言語で実装されている。
* `strlen(str(N)) < 3`
  * 今回の問題では N < 45 なので、これで判定できる。
  * `strlen` に相当する関数が暗黙の型変換を行う場合に有利。

# Z80 (@hakatashi)

```
.��8!��%�o�! ����&,-(8�=�1��v
```

以下はアセンブリ。

```
readlineloop:

    ; c is always zero
    inc c
    ld l,$0

readloop:
    ; accumulate input to c
    call $8003 ; a = getchar()
    jr c,end
    and $1 ; a &= 1
    sla l ; l << 1
    add l ; a += l
    ld l,a ; l = a
    sla c ; c << 1
    jr nz,readloop ; goto readloop if c != 0

    call $8003 ; skip newline

    xor a ; a = 0

; now l has input number
    ld h,$0

    ; de=0
    ld de,$0
loop:
    ; goto hlnotzero if hl!=0
    inc l
    dec l
    jr z,printone

    ; de-
    dec de
    ; hl+=de
    add hl,de
    jr c,loop

    ; print '0'
    dec a
printone:
    ; print '1'
    add a,$31
    rst $38 ; the magic to call putchar()
    jr readlineloop

end:
    halt
```

`xor a` を使えたので満足 (?)

# Vim (@hakatashi)

https://esolang.hakatashi.com/submissions/59a11c1b89d3030742c724f6

制御文字を`<>`記法で書くと以下のようになる。

```
qzC<C-R>=fmod(sqrt(str2nr(@@,2)*8+1),1)==0
<Esc>wq49@zZZ
```

`str2nr`の存在に気づいてよかった。

使用している主なテクニック:

* `qz～q` でマクロ記録、 `49@z` で49回再生。
* `C`でデフォルトレジスタに格納、`@@`で呼び出し
* `<C-R>=` でexpression挿入。Vimの組み込み関数やレジスタが使える。

[akouryyのテクニック](https://esolang.hakatashi.com/submissions/599d9ed3b1a23f555cc59d26)を使うとさらに3bytes縮む。

```
qzC<C-R>=fmod(sqrt(("0b".@@)*8+1),1)==0
<Esc>wq49@zZZ
```

# Ruby 2.4, Ruby 1.8 (@akouryy1)
**38** bytes
```ruby
loop{p 2[1-(gets.to_i(2)*8+1)**0.5%1]}
```
* 整数`n`に対して`n == 0 ? 1 : 0`は`1[n]`(2進数で1の下からn桁目)と書けるが、浮動小数点数`x`に対しては`x`が0方向に丸められるため`1[x]`も`1[-x]`も使えない。`2[1-x]`とするとうまくいく。
* 大抵の場合、EOFに達した後も`nil.to_i == 0`なのでエラー終了はできないが、今回は基数を指定しているのでエラーが発生する。@kurgm さんの goruby の解答を見て知った。

# Snowman (@akouryy1)
**38** bytes
```
(1vn2nD*:vG2sB8nM1nA#nP1NmOnOtSsP;50bR
```
8+1個の変数をどう使うかが醍醐味の言語だが、今回は2+1個しか使わなかった。
```
(               // 変数 a と f を使うことを宣言
1 vn 2 nD *     // 0.5を permavar と呼ばれる変数に代入
:               // ループ開始
  vG 2 sB         // 1行読み込んで2進数として解釈した数値を a に代入
  8 nM 1 nA # nP  // a に8をかけて1を足して permavar == 0.5 乗した値を a に代入
  1 NmO nO        // a を1で割った剰余の論理否定を a に代入
  tS sP           // a を文字列に変換して出力
; 50 bR         // ループ終了, 50回繰り返す
```

# FerNANDo (@akouryy1)
**981** bytes  
[ソースコード](https://esolang.hakatashi.com/submissions/599ce2d1b1a23f555cc59ca4)

入力を読み込んで各桁を`a-h`に保存、それらの否定を`A-H`に保存、`a`と`b`、`c`と`d`など2桁ごとの組み合わせを保存、あとは23個の三角数を全列挙して調べる。

# SQLite3 (@akouryy1)
**199** bytes
```sql
WITH RECURSIVE f(x)AS(SELECT""UNION SELECT x+9 FROM f LIMIT 50)SELECT cast(substr((SELECT*FROM i),x)as R)%256 IN(0,1,11,110,242,87,117,92,4,237,31,74,150,67,201,216,104,121,19,134,218,207,189)FROM f;
```
まず`[0,9,18,...(50個)]`というリスト`f`を作り、入力全体からsubstrを得る。2進数として解釈するのは諦めて、10進数と見なして256で剰余をとる(剰余は被らない)。23個の三角数の剰余を全列挙して調べる。

# Emoji (@kurgm)
**209** bytes
```
🚳🚳📲⛽🚳📱⛽450🚘📥🐣🚘⛽👥🚳📱👥⛽9🚘📥👫👥🚳📲✂⛽0b🚘🔀👫🔢🚳🚲📲⛽👥🚳🐔🚘⛽🚲📱📤👥🚲📲🌊🚘🔃🚳👬📥➡🚘🔃
```
スタック型の言語。Pythonで実装されていて、ところどころで `0` の代わりに `False` が使えたりする。
```
// 最初に入力全体が1つの文字列としてスタックに積まれている
🚳🚳📲  // vars[False] = False （この変数は後に 9, 18, 27, ...が代入される。False は 0 の代わり）
⛽
  🚳📱         // vars[False]
  ⛽450🚘📥    // int("450")
  🐣           // 比較（vars[False] < 450）
🚘
⛽
  👥           // 入力全体をdup
  🚳📱         // vars[False]
  👥⛽9🚘📥👫  // vars[False] + int("9")
  👥🚳📲       // vars[False] = vars[False] + 9
  ✂           // 文字列を切り出す（入力全体[vars[False] : vars[False] + 9]）
  ⛽0b🚘🔀👫🔢 // int("0b" + 切り出してきた文字列, 0)（2進数のパース）
  🚳🚲📲       // vars[True] = False（三角数の判定で入力値から順に引く整数の初期化）
  ⛽
    👥🚳🐔       // スタックの1番上 > False (False は 0 の代わり)
  🚘
  ⛽
    🚲📱         // vars[True]
    📤           // インクリメント（本来はこの絵文字は切り上げなのだが実装がなぜか int(x + 1) なのでインクリメントできる）
    👥🚲📲       // vars[True] = インクリメントの結果
    🌊           // インクリメントの結果を引く
  🚘🔃         // whileループ
  🚳👬📥➡     // int(スタックの1番上（0 以下になるまで引かれた結果）== 0) を出力
🚘🔃    // whileループ
```

# Emojicode (@kurgm)
**133** bytes
```
🏁🍇🔁👍🍇🍊😛0.0🚮⛷🚀➕1✖8🍺🚂🔷🔡😯🔤🔤2 1.0🍇😀🔡1 2🍉🍓🍇😀🔡0 2🍉🍉🍉
```
オブジェクト指向の静的型付き言語。方針としては √(8N+1)%1==0 のやつ。Optional(🍬)という概念があって、ぬるぽになりうるところがコンパイル時に分かる。以下、整形済みのコード。（👴より後ろはコメントです）
```
🏁🍇       👴 main() {
  🔁👍🍇     👴 while (true) {
    🍊         👴 if (
      😛0.0      👴 (0.0).equals(
        🚮         👴 (⛷〜2).mod
          ⛷         👴 (🚀〜2).sqrt()
            🚀         👴 (➕〜2).toFloat()
              ➕1        👴 (1).plus(
                ✖8         👴 (8).times(
                  🍺         👴 Optionalでない型へのキャスト。実行時に✨(要するにnull)が来ると例外で死ぬ
                    🚂         👴 (🔷〜🔤🔤).toInt(2) （2は基数）（失敗すると✨を返す）
                      🔷🔡😯🔤🔤  👴 input("")
                      2        👴 基数の2
          1.0        👴 modの引数
    🍇         👴 )))) { （ifのブロック）
      😀🔡1 2    👴 (1).toString(2).print() （UTF-8 では 🔤1🔤 よりも 🔡1 2 のほうが短い）
    🍉         👴 }
    🍓🍇       👴 else {
      😀🔡0 2    👴 (0).toString(2).print()
    🍉         👴 }
  🍉         👴 }
🍉         👴 }
```
（一般的な？言語と違ってオブジェクトよりメソッド名のほうが先にくるので少し分かりづらい）

# JavaScript (Rhino) (@kurgm)
**87** bytes
```javascript
for(a=java.util.Scanner(java.lang.System.in);;)print(+!(Math.sqrt(a.nextInt(2)*8+1)%1))
```
青チームとの激戦の末に制した言語。実質 Java。勝敗の決め手は `java.util.Scanner` の前の `new` の有無でした。

# Befunge-98 (@akouryy1)
**55** bytes
```befunge
vv+1::+1$_'x-!.
0>*:b0g\`^
v^+1::0p0b$_+2*
>#@~'0-:0\`^
```
入力した文字から48を引いて、足した**後に**2倍する(最終的に入力`n`の2倍が得られる):
```befunge
v
0
v          _+2*
>  ~'0-:0\`^
```
`2n`を`'x`と書いてある1行12文字目に保存(`b0p`)。`i=0`とする:
```befunge
          'x

      0p0b$_
```
`2n`(1行12文字目のord,`b0g`)と`i*(i+1)`を比較し、`i*(i+1)`の方が小さい間は`i+=1`として繰り返す:
```befunge
 v+1::+1$_
 >*:b0g\`^
 ^+1::
```
`2n<=i*(i+1)`となったら、1行12文字目のordを`'`を用いて取得し、`i*(i+1)-2n`の論理否定を出力、始めに戻る:
```befunge
v        _'x-!.
0
v
>#@~
```
繰り返しは、`~`がEOFで跳ね返り、`@`に達することによって終了する。

# ><> (@akouryy1)
**49** bytes
```befunge
0v0  n=0<
*>i:0(?;68*-:0(?v+2
:@-:0)?!v$2+:02.>~0
```
2行目で入力の2進数を解釈し、その2倍の値をスタックに保存する。3行目で各`i*(i+1)`と比較し、1行目で出力する。

# Recurse (@akouryy1)
**78** bytes
```befunge
$
. v{m}2{a}s}3{<va}2{]<<
>0>{[{?{5}r   @>}}s{ @1%$.
. ^{               %0<.
$
```
仕様が謎で、2～4行目の最後に余分な文字が必要。入力の際、ASCIIコードを5で割った剰余で分岐する(0なら改行)。入力した値から0,1,2,…を順に引いていき、0や負になるか判定する。50回の繰り返しはmain再帰とエラー終了で実現している。

# Beam (@akouryy1)
**739** bytes  
[ソースコード](https://esolang.hakatashi.com/submissions/59a054236170557e6ac41ede)  

安全地帯のため全列挙(ほんの少し圧縮している)。

# Minimal-2D (@akouryy1)
**3455** bytes  
[ソースコード](https://esolang.hakatashi.com/submissions/599e8716b1a23f555cc59d69)

同じく全列挙。

# Axo (@akouryy1)
**57** bytes
```befunge
%   <{%#.< >,+86%
>2*)!<>; [#^1{_
^ +1$:86*^-2,:-*<
    \
```
入力の2倍を保存。`i=48,46,44,...,0`の順に入力の2倍から`48-i`を引いていき、0や負になるか判定する。

# Rail (@kurgm)
**104** bytes
```
$'b'{niam}ioq(i)()-@
 -(!i!)(!!)()(i)g<
   #{b}a1(i)s(i)()-@
$'main'
 -i2mia2mia2mia2mia2mia2mia2mia0{b}
```
見た目がまったくRailらしくなくなってしまった。2進変換は1文字ずつ読む方式、判定は1, 2, 3, ...を引いていって0になるか負になるかを見る方式。

テクとしては

- ループを環状で書くとなんだかんだで文字数を要するので、ループ展開する or 再帰呼び出しを使う とよい
- 最後に入力が取れなくてエラーで終了するので、関数の最後に書くべき `#` は省略できる
- 変数名が0文字でも良いらしい（`(!!)` で保存して `()` で呼び出せる）

など。あと、クソ仕様だったのが、文字列と整数を区別していないのはいいが、整数として使う（算術演算/大小比較）ときに `-` が含まれると型エラーで落ちる。（そのくせ引き算の結果が負だと当然ながら `-` が入る。）当初は大小比較の際に、文字列の一文字目が `-` かどうかを見ていたが、@akouryy1 プロが引き算の前に大小比較をする技で縮めてくれた。

# Perl (@kurgm)
**39** bytes
```perl
print!((1+8*oct"b$_")**.5*99%99)|0for<>
```
`%` （剰余）が整数同士の演算で、勝手に整数に切り捨てられるので、mod 1 テクが使えない。N = 0〜255 に対して √(8N+1) の小数部分を調べたら、0 の次に小さいのは 0.011362 だったので、100倍ぐらいして計算すればよさそうということで `* 99 % 99` テクが誕生。

あと今回初めて知ったが、Perlでは `!` とか `==` とかが返す値は `1` か `''` （空文字列）らしくて、`|0` が必要だった。それからoct関数に渡す文字列の `0b` の `0` は要らないらしい（@akouryy1 氏が縮めてくれました）。

# C# (Mono) (@kurgm)
**137** bytes
```csharp
using System;class _{static void Main(){for(int i=0;i++<50;Console.Write(Math.Sqrt(1+8*Convert.ToByte(Console.ReadLine(),2))%1>0?0:1));}}
```
いちいち長いのでコードゴルフには向いていないと思いますね。

# Concise Folders (@kurgm)
**199** bytes

↑のサイズはZIPで固めたときのサイズです。元のフォルダ構造は：

- `if`/
  - `0<1)for(int i=0;i++<50;Console.Write(Math.Sqrt(1+8*Convert.ToByte(Console.ReadLine(),2))%1>0?0:1)`/

ifフォルダは、（アルファベット順で）最初のフォルダ名を条件として分岐するのだが、C#の式ならなんでも書けるので、インジェクションをした（ダメ元でやったら通ってしまった）。だいたい次のようなC#のプログラムに変換されてコンパイルされる：

```csharp
if(0<1)for(int i=0;i++<50;Console.Write(Math.Sqrt(1+8*Convert.ToByte(Console.ReadLine(),2))%1>0?0:1)){}
```

あとはZIPでゴルフ。正直いってこれでは面白みがないのでいつかインジェクションをしないやつをやってみたい。

# PowerShell (@kurgm)
**57** bytes
```powershell
$Input|%{+!([Math]::Sqrt([Convert]::ToByte($_,2)*8+1)%1)}
```
C# と同じような API が使えたので、それを参考に。（入力のとり方がググってもよく分からなくてそれが一番の難関だった。）

# Whitespace (@dai)
**361** bytes

[ソース](https://esolang.hakatashi.com/submissions/599daf79b1a23f555cc59d4c) 

[疑似コード](https://gist.github.com/Yosshi999/a4a12e1ce87e926e8a23bf904ce69bc6)

あまり縮めてはいない。左シフトしつつ加算して10進法に直し、それを1から順に引いていった。

# Python3 (@dai)
**47** bytes

```python
while 1:print(+((1+8*int(input(),2))**.5%2==1))
```
無限ループだがEOFまで来ると例外で停止するので問題ない。(@kurgm 案)

はじめ `0 if ... else 1` としていたが `+True == 1` を利用して短縮した。

# Python 2 (@kurgm)
**49** bytes
```python
while 1:print+((1+8*int(raw_input(),2))**.5%2==1)
```
Python 3 のコードからちょっと変えただけ。 `print` は関数でなく文なので括弧が要らない。Python 3 の `input()` は 2 では `raw_input()` になる（`input()` は `eval(raw_input())` に同じ）。（ちなみに  `` `〜` `` が `repr(〜)` と同義なのを利用して ``int(`input()`, 2)`` とかできないかなと思ったけど、0から始まる数値リテラルは8進数と見なされるのでダメだった。）

# D (DMD) (@kurgm)
**94** bytes
```d
import std.stdio,std.math;void main(){int a;for(;readf(" %b",a);)write(1-(sqrt(1+a*8.)%1>0));}
```
`readf` に `%b` が指定できるのがよい。（今考えると `int a;for(;` を `for(int a;` にすれば1文字縮むなあ）

# D (GDC) (@kurgm)
**95** bytes
```d
import std.stdio,std.math;void main(){int a;for(;readf(" %b",&a);)write(1-(sqrt(1+a*8.)%1>0));}
```
ほぼ D (DMD) からコピペ。DMD の方は `readf(" %b",a)` で動いたのが、こっちは `readf(" %b",&a)` （`&` がある）でないと動かなかった（謎）（というより DMD の方で `&` がいらないのが謎）。

# Verilog (@progrunner17)
**87** bytes
```verilog
module c;real d;initial while($fscanf(1<<31,"%b",d))$write($sqrt(d*8+1)%2==1);endmodule
```
$fscanfで入力を読み取る.
第一引数の1<<31は標準入力を表すfd的なもの.  
第二引数の"%b"で入力を2進数として読み取り、第三引数で指定している変数d格納。  
最後に3角数判定をして出力(true==1,false==0)  
ちなみに"%b"は9570、＄sqrt（）は()**0.5にしても同バイト数で動く。

# Shakespeare (@akouryy1)
**658** bytes  
[ソースコード](https://esolang.hakatashi.com/submissions/599a40d814d8b40f5679e73f)

あまり面白い言語ではなかった。2進数は一桁ずつ読み込む。平方根(の小数点以下切り捨て)の2乗がもとの数と等しいかを調べる。

# PPAP (@akouryy1)
**301** bytes  
[ソースコード](https://esolang.hakatashi.com/submissions/5999396a824bb54be8fcc872)

これもあまり面白くはない。2進数を一桁ずつ読み込み、0,1,2,…を順に引いていく。

# Glass (@akouryy1)
**186** bytes
```
{M[maA!sS!iI!oO!N<50>=/N<0><-1>NN*2aa.?=1J<8>=/JJJ*3aa.?=0aa.?ic.?s(sn).?<48>as.?aa.?\B1=,ic.?,J<23>=/JJ*1aa.?0J*am.?<2>ad.?EB*2ae.?=/E"1"oo.?B3=E4=\EB*2a(gt).?=/E"0"oo.?B3=E4=\J2=,,\\]}
```

スタック式オブジェクト指向。変数を使わずスタックを直接参照したほうが代入がない分短くなるが読みにくい。入力と23\*22/2,22\*21/2,21\*20/2,…を順に比べていき入力の方が大きいor等しくなるときを探す。
[詳細](https://gist.github.com/akouryy/3c5185465fe7fdd088e8f533f13fa690)
