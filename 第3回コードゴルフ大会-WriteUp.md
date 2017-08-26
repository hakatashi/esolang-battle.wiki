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

## 三角数の判定

* 1から順番に下から足していき、目標の数に一致したら三角数とする。
  * 低級な言語で有効なテクニック。
  * 実際には目標の数から引いていったほうが楽な場合が多い。
* 8倍して1足した数が平方数ならば三角数。
  * 今回の大会でいちばん重要な、金科玉条のテクニック。
  * 平方根が扱える言語ではこちらのメソッドが非常に有利。

## 平方数の判定

* ...

## 平方根

* ...

## 整数かどうか判定

* ...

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