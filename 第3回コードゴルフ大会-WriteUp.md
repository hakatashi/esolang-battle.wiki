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

* `eval`
  * 2進数リテラルが実装されている言語の場合、 `eval('0b' + input())` で短く書ける場合もある。
  * 後の8倍して1足す操作と組み合わせて、 `eval('0b' + input() + '001')` ともできる。

## 三角数の判定

* 1から順番に下から足していき、目標の数に一致したら三角数とする。
  * 低級な言語で有効なテクニック。
  * 実際には目標の数から引いていったほうが楽な場合が多い。
* 8倍して1足した数が平方数ならば三角数。
  * 今回の大会でいちばん重要な、金科玉条のテクニック。
  * 平方根が扱える言語ではこちらのメソッドが非常に有利。
  * ちなみに、平方根した数は必ず奇数になる。
* 全列挙
  * 超低級言語の場合、最悪この方針で解ける。

## 平方数の判定

* ...

## 平方根

* ...

## 整数かどうか判定

* `mod 1` テクニック
  * `N % 1 == 0` なら整数
  * `N % 1 > 0` のほうが短い。
  * 実際にはfloatのmodは定義されてない場合が多い。
* `fmod` テクニック
  * libcに含まれている関数 `fmod` は浮動小数点のmodを計算する。
  * Vim, C, PHP など、意外といろんな言語で実装されている。
* 文字列の長さを取る
  * 今回の問題では N < 45 なので、 `strlen(str(N)) < 3` で判定できる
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

# Taxi(@__Hyoga)
提出1時間前にGlassが落とされてしまったので提出できませんでした。悔しいので置いておきます。
```
50 is waiting at Starchild Numerology.
Go to Starchild Numerology: west 1st left, 2nd right, 1st left, 1st left, 2nd left.
Pickup a passenger going to Joyless Park.
Go to Joyless Park: west 1st right, 2nd right, 1st right, 2nd left, 4th right.
Go to Post Office: west 1st left, 1st right, 1st left.
[x]
Pickup a passenger going to Chop Suey.
Go to Chop Suey: south 1st left, 1st left, 5th right, 1st left.
Pickup a passenger going to Narrow Path Park.
Pickup a passenger going to Narrow Path Park.
Pickup a passenger going to Narrow Path Park.
Go to Narrow Path Park: north 1st left, 1st right, 1st left.
Go to Chop Suey: west 1st left, 1st left, 2nd right.
Pickup a passenger going to Narrow Path Park.
Pickup a passenger going to Narrow Path Park.
Pickup a passenger going to Narrow Path Park.
Go to Narrow Path Park: north 1st left, 1st right, 1st left.
Go to Chop Suey: west 1st left, 1st left, 2nd right.
Pickup a passenger going to Narrow Path Park.
Pickup a passenger going to The Babelfishery.
Go to Narrow Path Park: north 1st left, 1st right, 1st left.
Go to The Babelfishery: east 1st right.
Pickup a passenger going to Sunny Skies Park.
2 is waiting at Starchild Numerology.
7 is waiting at Starchild Numerology.
Go to Starchild Numerology: north 1st left, 1st left, 1st left, 2nd left.
Pickup a passenger going to Sunny Skies Park.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: west 1st right.
[a]
Pickup a passenger going to Addition Alley.
Pickup a passenger going to Cyclone.
Go to Cyclone: north 1st left.
Pickup a passenger going to Bird's Bench.
Pickup a passenger going to Multiplication Station.
Go to Bird's Bench: south 1st left, 1st right, 1st right, 1st left.
Go to Narrow Path Park: north 1st right, 1st left, 1st right, 1st right, 2nd left, 5th left.
Pickup a passenger going to The Babelfishery.
Go to The Babelfishery: east 1st right.
Pickup a passenger going to Multiplication Station.
Go to Multiplication Station: north 1st right, 2nd left.
Pickup a passenger going to Addition Alley.
Go to Addition Alley: north 2nd left, 1st right, 3rd left, 1st left.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: north 1st left, 1st left, 1st left.
2 is waiting at Starchild Numerology.
Go to Bird's Bench: south 2nd right, 1st left.
Pickup a passenger going to Multiplication Station.
Go to Starchild Numerology: north 1st right, 1st right, 2nd left.
Pickup a passenger going to Multiplication Station.
Go to Multiplication Station: west 1st right, 2nd right, 1st right, 4th left.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: south 1st right, 2nd left, 1st right.
Pickup a passenger going to The Underground.
Go to Zoom Zoom: north 1st right.
Go to The Underground: west 1st left, 2nd right.
Switch to plan "b" if no one is waiting.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: south 2nd right, 1st left, 1st right.
Switch to plan "a".
[b]
Go to Sunny Skies Park: south 2nd right, 1st left, 1st right.
Pickup a passenger going to Bird's Bench.
Pickup a passenger going to Riverview Bridge.
Go to Riverview Bridge: north 1st right, 1st right.
Go to Zoom Zoom: west 1st right.
Go to Bird's Bench: west 2nd left, 2nd right, 1st left.
0 is waiting at Starchild Numerology.
Go to Starchild Numerology: north 1st right, 1st right, 2nd left.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: west 1st right.
[c]
Pickup a passenger going to Cyclone.
Go to Bird's Bench: south 2nd right, 1st left.
Pickup a passenger going to What's The Difference.
Go to Cyclone: north 1st right, 1st left, 1st left, 1st right.
Pickup a passenger going to What's The Difference.
Pickup a passenger going to Addition Alley.
Go to Zoom Zoom: north.
Go to What's The Difference: west 1st right.
Pickup a passenger going to Cyclone.
1 is waiting at Starchild Numerology.
Go to Starchild Numerology: east 1st right, 1st left, 3rd left.
Pickup a passenger going to Addition Alley.
Go to Addition Alley: west 1st right, 3rd right, 1st right, 1st right.
Pickup a passenger going to Sunny Skies Park.
Go to Sunny Skies Park: north 1st left, 1st left, 1st left.
Go to Cyclone: north 1st left.
Pickup a passenger going to Equal's Corner.
Pickup a passenger going to Cyclone.
0 is waiting at Starchild Numerology.
Go to Starchild Numerology: north 1st right, 3rd left.
Pickup a passenger going to Equal's Corner.
Go to Equal's Corner: west 1st left.
Switch to plan "d" if no one is waiting.
Pickup a passenger going to Riverview Bridge.
Go to Sunny Skies Park: north.
Pickup a passenger going to Riverview Bridge.
Go to Riverview Bridge: north 1st right, 1st right.
Go to Cyclone: west 2nd left.
Pickup a passenger going to Riverview Bridge.
Pickup a passenger going to Riverview Bridge.
Go to Zoom Zoom: north.
Go to Riverview Bridge: west 1st left.
"1" is waiting at Writer's Depot.
Go to Writer's Depot: west 2nd left.
Pickup a passenger going to Post Office.
Go to Post Office: north 1st right, 2nd right, 1st left.
Switch to plan "f".
[d]
Go to Cyclone: north 4th left.
Pickup a passenger going to Magic Eight.
Pickup a passenger going to Bird's Bench.
0 is waiting at Starchild Numerology.
Go to Starchild Numerology: north 1st right, 3rd left.
Pickup a passenger going to Magic Eight.
Go to Magic Eight: west 1st right, 2nd right, 1st right.
Switch to plan "e" if no one is waiting.
Pickup a passenger going to Riverview Bridge.
Go to Bird's Bench: north 1st left, 1st left, 1st right, 1st left.
Pickup a passenger going to Riverview Bridge.
Go to Sunny Skies Park: north 1st right, 1st left.
Pickup a passenger going to Riverview Bridge.
Go to Riverview Bridge: north 1st right, 1st right.
Go to Zoom Zoom: west 1st right.
"0" is waiting at Writer's Depot.
Go to Writer's Depot: west.
Pickup a passenger going to Post Office.
Go to Post Office: north 1st right, 2nd right, 1st left.
Switch to plan "f".
[e]
Go to Bird's Bench: north 1st left, 1st left, 1st right, 1st left.
Go to Sunny Skies Park: north 1st right, 1st left.
Switch to plan "c".
[f]
Go to Joyless Park: south 1st left, 1st left, 4th right.
Pickup a passenger going to The Underground.
Go to The Underground: west 1st left.
Switch to plan "y" if no one is waiting.
Pickup a passenger going to Joyless Park.
Go to Joyless Park: north 1st right.
Go to Post Office: west 1st left, 1st right, 1st left.
Switch to plan "x".
[y]
Go to Taxi Garage: south 2nd left.
```
コード量なんてものは知りません。