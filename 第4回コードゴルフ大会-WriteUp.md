# メモ

* ライブラリを使用
* 直接計算 (サラスの公式)
* 明示的な定義 (ライプニッツの公式)
* 行列の固有値の実数成分の総乗
* 行列のジョルダン標準形の対角成分の総乗
* 行列のスミス標準形の対角成分の総乗
* 余因子展開

# 出題意図 (@hakatashi)

毎度そうだけど、コードゴルフ大会のお題は本当に難産である。

今回はマップが立体ということでなるべく立体にちなんだ問題を用意したかった。
そんな折に見つけたのが Anarchy Golf の [area of triangle](http://golf.shinh.org/p.rb?area+of+triangle) で、
若干趣は異なるもののこれを3次元に拡張すればいいのでは? ということでこういうお題に。

(実際はこのお題にたどり着くまでにいろんなアイデアを経ているがそれは今後の大会のために取っておく)

結局のところ立体とは名ばかりで、実際には3次元の行列式を求めるのが本質となる問題である。
インターネットにすでに存在する類似問を探したところ、stackexchangeに[一般次元の行列式を求める問題](https://codegolf.stackexchange.com/questions/147668)があったが、
やはり一般次元と3次元では勝手が異なるだろうと思った (実際そうだった) ので特に気にしなかった。
なお、既にここに良質な回答が多く上がっていたJellyやHaskellなどの言語は今回のマップに入れないようにした。

上の通り行列式の計算方法にバリエーションがあるので、色んな方法を工夫しながら楽しめるかと思ったが、
実際にはほとんどの言語で直接計算するはめになったのであまり楽しめなかった。
点BCDの座標から点Aの座標を引き算する部分は若干工夫しがいがあったように思う。

最悪簡単な加減算と乗算だけで済むしesolangでも力技で解けるやろ～と軽い気持ちで考えていたが、
計算途中の数値が8bitどころか16bitにも収まらないので、8bit以上の変数が持てない一部のesolangで非常なつらみが発生したのに加えて、
やはり12個の変数を同時に保持しておく必要があるのがいろんな言語でつらかったのは反省点。
むやみにbit数は増やさないほうがいいかも知れない。

今回アセンブリを多く出題したが、アセンブリのゴルフは不毛なので、やはり機械語は機械語のままゴルフしたほうがいいという学びを得た。

# [Alice](https://github.com/m-ender/alice) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae8bc858ee5620eba1f368a)

```
/o\5&ww]!k]2&wa&[???2&w]]]?-!k?[?*[[?5v
@i/:6k+*?[~w*?[&4kb-*?]]?]*?[&4?w-*?]&<
```

# [Bash (busybox)](https://busybox.net/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae863689e9e0247a651726b)

```
tr '
' \ |awk '{for(i=9;i;)$i-=$(--i%3+10);print(($2*$4-$1*$5)*$9+($3*$5-$2*$6)*$7+($1*$6-$3*$4)*$8)/6}'
```

# [Befunge-98](https://esolangs.org/wiki/Befunge) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aef11df46e65536c42aeaf6)

```
v
v   v        <
>66+>:&\0p1-:| v                         <
             >9>1-:::3%55++0g\1+0g-\1+0p:|
                                         >50g90g*60g80g*-10g*70g60g*40g90g*-20g*40g80g*70g50g*-30g*++6/0\-.@

```

# [Brainfuck (BFI)](http://esoteric.sange.fi/brainfuck/impl/interp/BFI.c) (@akouryy1)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae881cf8ee5620eba1f3531)

# [Brainfuck (esotope)](https://github.com/lifthrasiir/esotope-bfc) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebc1f2589a8828176dbcc5)

# [C (GCC)](https://gcc.gnu.org/) (@n4o847)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae9bbb333be91716be5ffa5)

```
i;X[9];main(s){~scanf("%d",X+i)?main(s-i/9*(X[i-3]-=X[i])*(X[++i%3]*X[3-~i%3]-X[3+i%3]*X[-~i%3])):printf("%d",s/6);}
```

# [cmd.exe](https://en.wikipedia.org/wiki/Cmd.exe) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae736a6a908156ca618b15d)

```
set/pq=
for /f "tokens=1-12 delims=%q:~8,1% " %%a in ("%q%") do set/aa=%%d-%%a,b=%%e-%%b,c=%%f-%%c,d=%%g-%%a,e=%%h-%%b,f=%%i-%%c,g=%%j-%%a,h=%%k-%%b,i=%%l-%%c,v=(a*e*i+b*f*g+c*d*h-a*h*f-b*i*d-c*g*e)/6
echo %v%
```

# [Convex](https://github.com/GamrCorps/Convex) (@moratorium08)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aeb3bf2580258102f2196b6)

```
0qN%{S%{i}%}%_1>\1<3*.{.-}e__1=\_3=@*\_4=\_0=@*@-\_8=@*@+\_0=\_5=@*\_2=\_3=@*@-\_7=@*@+\_4=\_2=@*\_1=\_5=@*@-\_6=@*@+6/\;
```

# [Crystal](https://crystal-lang.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae9aea733be91716be5ff62)

```
a=`dd`.split.map &.to_i;p (0..8).map{|z|z/6*(a[z]-=a[z+3])*(a[s=3+-~z%3]*a[t=-~s%3]-a[s-3]*a[t+3])}.sum/6
```

# [C# (Mono)](http://www.mono-project.com/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af0667c4087351ef652d03c)

```
using static System.Console;class _{static void Main(){int x=0,i=0;for(int[]X=new int[12];i<12;Read())x+=i/9*(X[i]=Read()*10+Read()-X[i%3])*(X[++i%3+3]*X[-~i%3+6]-X[i%3+6]*X[3-~i%3]);Write(x/6);}}
```

# [Cubix](https://github.com/ETHproductions/cubix) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aec57ac46e65536c42ae846)

```
.................................................
IIIIIIIIIIII3t-s;s6t-s;s9t-u
Uq;s;s-t6s;s-t4s;s-t2qqq;s;s
qq1t-s;s2t-s;s3t-s;s;5t*4t5u
Ut4*t4;;q-t3*t6t5*t4;;q-t3*t
6t*3t-q;;B5t*q2t4t*q4t5t*p+u
U@On,6+p....................
```

# [Cy](https://github.com/cyoce/Cy) (@akouryy1)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae97d8c8ee5620eba1f38e2)

```
"\\#{require'matrix';p Matrix[*$<.map{|x|eval'A=1,'+x.split*?,}].det/6}"
```

# [D (DMD)](https://dlang.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af0682e4087351ef652d057)

```
import std.stdio;void main(){int p,x,i;for(int[12]X;readf("%d ",p);)x+=i/9*(X[i]=p-X[i%3])*(X[++i%3+3]*X[p=-~i%3+6]-X[i%3+6]*X[p-3]);write(x/6);}
```

# [Element](https://esolangs.org/wiki/Element) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aea122733be91716be60124)

```
4'[_3:]9;(#(#10;(#(#(#(#(#11;
9'{"1-+k;k~3%j;j~'[(#(#(#]j~9+~-+k~;k~'}
4~8~*5~7~*-+0~*5~6~*3~8~*-+1~*3~7~*4~6~*-+2~*++6/-`
```

# [Emojicode](http://www.emojicode.org/) (@xuzijian629_key)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af046ef4087351ef652cf2b)

```
🏁🍇🍮z🔷🔡👂🏼🍮a🍺🚂🔪z 0 2 10🍮b🍺🚂🔪z 3 2 10🍮c🍺🚂🔪z 6 2 10🍮z🔷🔡👂🏼🍮d🍺🚂🔪z 0 2 10🍮e🍺🚂🔪z 3 2 10🍮f🍺🚂🔪z 6 2 10🍮z🔷🔡👂🏼🍮g🍺🚂🔪z 0 2 10🍮h🍺🚂🔪z 3 2 10🍮i🍺🚂🔪z 6 2 10🍮z🔷🔡👂🏼🍦j🍺🚂🔪z 0 2 10🍦k🍺🚂🔪z 3 2 10🍦l🍺🚂🔪z 6 2 10🍮a➖a j🍮d➖d j🍮g➖g j🍮b➖b k🍮e➖e k🍮h➖h k🍮c➖c l🍮f➖f l🍮i➖i l😀🔡➗➖➖➖➕➕✖✖a e i✖✖b f g✖✖c d h✖✖a f h✖✖b d i✖✖c e g -6 10🍉
```

# [><>](https://esolangs.org/wiki/Fish) (@n4o847)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aef18e146e65536c42aeb2a)

```
0\&6,n;
?\ia*i+4[:{-}]i0(
&\{r9[0
!\r5[}:{:@{{:}@:}*@*-]r{*&+&0}}}:?
```

# [Fugue](https://esolangs.org/wiki/Fugue) (@__Hyoga)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aef38cf565ca82a44030f33)

# [Function](https://esolangs.org/wiki/Funciton) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aeb68d2589a8828176dbc0b)

# [GolfScript](http://www.golfscript.com/golfscript/tutorial.html) (@akouryy1)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aeb3df9580258102f2196c0)

```
"
"/);{' '/}%(\{[1$\]zip{{~}%{-}*}%}%.{}/{(+\(+(+[@]zip{{*}*}%{+}*6/}:q~\{}/\q-\;
```

# [goruby](https://github.com/ruby/ruby/blob/trunk/man/goruby.1) (@xuzijian629_key)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aef192e46e65536c42aeb2e)

```
require'matrix';p -Matrix[*$<.map{|l|l.split.map(&:toi)<<1}].det/6
```

# [gs2](https://github.com/nooodl/gs2) (@hakatashi)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae6f61fa908156ca618b08c)

# [htms](https://github.com/OinkIguana/htms) (@lip_of_cygnus)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aeb27ee580258102f219604)

# [Java](https://java.com/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af067274087351ef652d043)

```
import java.util.*;interface A{static void main(String[]a){int i=0,x=0,X[]=new int[12];for(Scanner s=new Scanner(System.in);i<12;)x+=i/9*(X[i]=s.nextInt()-X[i%3])*(X[++i%3+3]*X[-~i%3+6]-X[i%3+6]*X[3-~i%3]);System.out.print(x/6);}}
```

# [Kotlin](https://kotlinlang.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebb621589a8828176dbcae)

```
import java.util.*
fun main(a:Array<String>){val s=Scanner(System.`in`)
val X=IntArray(12)
print((0..11).sumBy{i->X[i]=s.nextInt()-X[i%3]
i/9*X[i]*(X[(i+1)%3+3]*X[(i+2)%3+6]-X[(i+1)%3+6]*X[(i+2)%3+3])}/6)}
```

# [Labyrinth](https://github.com/m-ender/labyrinth) (@moratorium08)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae970e58ee5620eba1f38ca)

```
????????????}}}}}}}}}{}}}:={={={-}{=}{}}:={={-}{=}{={=}=}{}:={-}{={=}=}{={={=}=}=}{}}}:={={={-}{={={=}=}=}{={={={=}=}=}=}{}}:={={-}{={={={=}=}=}=}{={={={={=}=}=}=}=}{}:={-}{={={={={=}=}=}=}=}{={={={={={=}=}=}=}=}=}{}}}:={={={-}{={={={={={=}=}=}=}=}=}{={={={={={={=}=}=}=}=}=}=}{}}:={={-}{={={={={={={=}=}=}=}=}=}=}{={={={={={={={=}=}=}=}=}=}=}=}{}:={-}{={={={={={={={=}=}=}=}=}=}=}=}{{{{{:}}=}=}=}=}{{:}}{*{{:}}=}{{{{{:}}=}=}=}{*-{{{{{{{{{:}}=}=}=}=}=}=}=}=}{*{{{:}}=}=}{{{{{:}}=}=}=}{*{:}}{{{{{{{:}}=}=}=}=}=}{*-{{{{{{{{:}}=}=}=}=}=}=}=}{*+{{:}}=}{{{{{{{:}}=}=}=}=}=}{*{{{{{:}}=}=}=}=}{{{{:}}=}=}{*-{{{{{{{:}}=}=}=}=}=}=}{*+_6/!@
```

# [LLVM IR](https://releases.llvm.org/5.0.0/docs/LangRef.html) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebe9d4763aa25ae31ec1fc)

# [Lua](https://www.lua.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae90b2b8ee5620eba1f36e7)

```
X={}
for i=-3,8 do
X[i]=io.read"*n"-(X[i%3-3]or 0)
p=-~i%3
q=~-i%3
x=i>5 and x+X[i]*(X[p]*X[q+3]-X[q]*X[p+3])or 0
end
print(x//6)
```

# [Make](https://www.gnu.org/software/make/) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebf7e546e65536c42ae6b6)

# [Maybe Later](http://esolangs.org/wiki/Maybe_Later) (@lip_of_cygnus)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af04f2e4087351ef652cf5c)

```
whenq is0{r=48s=10p=reada x=(r-(ordp[1]))+s*(r-(ordp))y=(r-(ordp[4]))+s*(r-(ordp[3]))z=(r-(ordp[7]))+s*(r-(ordp[6]))a=x+((ordp[s])-r)+s*((ordp[9])-r)b=y+((ordp[13])-r)+s*((ordp[12])-r)c=z+((ordp[16])-r)+s*((ordp[15])-r)d=x+((ordp[19])-r)+s*((ordp[18])-r)e=y+((ordp[22])-r)+s*((ordp[21])-r)f=z+((ordp[25])-r)+s*((ordp[24])-r)g=x+((ordp[28])-r)+s*((ordp[27])-r)h=y+((ordp[31])-r)+s*((ordp[30])-r)i=z+((ordp[34])-r)+s*((ordp[33])-r)j=a*e*i m=a*f*h k=b*f*g n=b*d*i l=c*d*h o=c*e*g p=m+n+o q=(j+k+l-p)/6}print q=0
```

# [Minus](http://www.golfscript.com/minus/) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebd5f7589a8828176dbd04)

# [なでしこ3](https://nadesi.com/doc3/) (@akouryy1)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae73340a908156ca618b154)

```
JS{{{var p,q,s=0,z=9,a=(require('fs').readFileSync(0)+"").split(/\s/)
for(;z--;s-=z<3&&a[z]*(a[p=3+-~z%3]*a[q=6+(z+2)%3]-a[q-3]*a[p+3]))a[z]-=a[9+z%3]
console.log(s/6)}}}
```

# [Node.js](https://nodejs.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aec785246e65536c42ae8b2)

```
for(a=(""+require("fs").readFileSync(z=v=0)).split(/\s/);z<9;)v+=(a[z]-=a[z+3])*(z++>5&&a[3+z%3]*a[t=-~z%3]-a[z%3]*a[t+3]);console.log(v/6)
```

# [OCaml](http://ocaml.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae925178ee5620eba1f3757)

```
let s=Scanf.scanf"%d %d %d ";;s(fun j k l->let q p=s(fun x y z->p(x-j)(y-k)(z-l))in q(fun a b c->q(fun d e f->q(fun g h i->Printf.printf"%d"((a*e*i+b*f*g+c*d*h-a*h*f-b*i*d-c*g*e)/6)))))
```

# [Perl](https://www.perl.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aea640b9626cd38b3f3350d)

```
@z=glob`dd`;$A+=(@z[$_]-=@z[$_+3])*($_>5&&@z[++$_%3+3]*@z[++$_%3]-@z[$_%3+3]*@z[--$_%3])for 0..8;print$A/6
```

# [PHP 7.0](https://secure.php.net/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af067974087351ef652d049)

```
<?php
for($x=[],$i=5;--$i;)$x=array_merge($x,fgetcsv(STDIN,9," "));for(;$i<9;)$a+=($i>5)*($x[$i]-=$x[$i+3])*($x[3-~$i%3]*$x[$t=~-$i%3]-$x[++$i%3]*$x[$t+3]);echo$a/6;
```

# [Piet](http://www.dangermouse.net/esoteric/piet.html) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aea85bd9626cd38b3f33556)

# [PowerShell](https://github.com/PowerShell/PowerShell) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae966db8ee5620eba1f3896)

```
$s=$Input.Split()
0..8|ForEach{$s[$_]-=$s[$_%3+9]}
echo(($s[2]*($s[4]*$s[6]-$s[7]*$s[3])+$s[1]*($s[3]*$s[8]-$s[5]*$s[6])+$s[0]*($s[7]*$s[5]-$s[4]*$s[8]))/6)
```

# [Python 3](https://www.python.org/) (@n4o847)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae8a70e8ee5620eba1f3618)

```
x,y,z,*s=map(int,open(0).read().split())
print(sum((s[i]-x)*((s[i-5]-y)*(s[i-1]-z)-(s[i-2]-y)*(s[i-4]-z))for i in[0,3,6])//6)
```

# [Reverse Programmer Notation](https://tehflamintaco.github.io/Reverse-Programmer-Notation/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae91e318ee5620eba1f372a)

```
read read read read + + + "%d%d" ↔
O "l" = O "k" = O "j" =
O l - z = O k - y = O j - x =
O l - Z = O k - Y = O j - X =
O l - x Y * X y * - * \ O k - z X * Z x * - * \ O j - y Z * Y z * - * \ [ + + 6 //
```

# [Ruby 2.5.0](https://www.ruby-lang.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae96dd58ee5620eba1f38c5)

```
require'matrix'
p Matrix[*$<.map{|l|eval"a=1,"+l.split*?,}].det/6
```

# [Ruby 0.49](https://www.ruby-lang.org/) (@kcz146)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae778b8a908156ca618b20f)

```
print(system2("bash -c 'a=(`cat`)
for((;z<9;)){
$[a[t=z]-=a[9+t++%3],s+=z/6*a[z++]*(a[p=t++%3+3]*a[t%=3]-a[t+3]*a[p-3])/6]
}
echo $s'"))
```

# [Rust](https://www.rust-lang.org/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af0690a4087351ef652d063)

```
use std::io::*;fn main(){let mut b=[0;36];stdin().read(&mut b);let mut m=[0;12];print!("{}",(0..12).fold(0,|x,i|{m[i]=b[i*3]as i32*10+b[i*3+1]as i32-m[i%3];x+i as i32/9*m[i]*(m[(i+1)%3+3]*m[(i+2)%3+6]-m[(i+1)%3+6]*m[(i+2)%3+3])})/6)}
```

# [SQLite3](https://sqlite.org/) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aef04a846e65536c42aeacf)

```
with a(a,b,c,d,e,f,g,h,i,j,k,l) as (
select 
substr(v,1,2) as a,
substr(v,4,2) as b,
substr(v,7,2) as c,
substr(v,10,2) as d,
substr(v,13,2) as e,
substr(v,16,2) as f,
substr(v,19,2) as g,
substr(v,22,2) as h,
substr(v,25,2) as i,
substr(v,28,2) as j,
substr(v,31,2) as k,
substr(v,34,2) as l
from i
),
b(m,n,o,p,q,r,s,t,u) as (
select 
d-a as m,
e-b as n,
f-c as o,
g-a as p,
h-b as q,
i-c as r,
j-a as s,
k-b as t,
l-c as u
from a
)
select (m*(q*u-t*r)+n*(r*s-p*u)+o*(p*t-s*q))/6 from b

```

# [STOP](https://github.com/colinjeanne/stop-lang) (@akouryy1)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aeb2d1f580258102f219630)

# [Stuck](https://esolangs.org/wiki/Stuck) (@n4o847)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae86bba9e9e0247a65172a0)

```
ssss["x:map(int,x.split())"mT"]_@;@_@;-@-@-[":_"]@["_@:_u:[_]u]0&u1&u2&u0&u2&u1&[T"]**@**-":]++6/F
```

# [Swift](https://swift.org/) (@lip_of_cygnus)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aebda57589a8828176dbd26)

```
var x:[Int]=[]
for _ in 0..<4{x+=readLine()!.characters.split{$0==" "}.map{Int(String($0))!}}
for i in 0..<9{x[i]-=x[9+i%3]}
print((x[0]*(x[5]*x[7]-x[4]*x[8])+x[1]*(x[3]*x[8]-x[5]*x[6])+x[2]*(x[4]*x[6]-x[3]*x[7]))/6)
```

# [Taxi](https://bigzaphod.github.io/Taxi/) (@kuromunori)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aecbb8346e65536c42ae9bc)

# [Unlambda](http://www.madore.org/~david/programs/unlambda/) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae73c62a908156ca618b16e)

# [Verilog (Icarus Verilog)](http://iverilog.icarus.com/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae9bb7d33be91716be5ffa3)

```
module m;integer X[0:11],v,s;initial begin
for(v=0;$fscanf(1<<31,"%d",X[v]);v+=1)X[v-3]-=X[v];s=0;for(v=11;v>2;v-=3)s+=X[v-5]*(X[v%9]*X[(v+2)%9]-X[(v-1)%9]*X[(v+3)%9]);$write(s/6);end
endmodule
```

# [Vim](http://www.vim.org/) (@lip_of_cygnus)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae9dd6833be91716be6005b)

# [wake](http://shinh.skr.jp/wake/) (@satos___jp)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af0669d4087351ef652d03e)

# [WebAssembly Text Format](https://webassembly.github.io/spec/core/text/index.html) (@n4o847)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aec292846e65536c42ae75b)

# [Whitespace](https://esolangs.org/wiki/Whitespace) (@moratorium08)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5ae6b4ea1e56ca4c300877cf)

```
    
	
		    	
	
		    	 
	
		    		
	
		    	  
	
		    	 	
	
		    		 
	
		    			
	
		    	   
	
		    	  	
	
		    	 	 
	
		    	 		
	
		    		
			    
				  	    		
 
			     	  
			    	
				  	    	  
 
			     	 	
			    	 
				  	    	 	
 
			     		 
			    
				  	    		 
 
			     			
			    	
				  	    			
 
			     	   
			    	 
				  	    	   
 
			     	  	
			    
				  	    	  	
 
			     	 	 
			    	
				  	    	 	 
 
			     	 		
			    	 
				  	    	 		
 
			     
    		
			    			
			    	 		
				  
	  
	       	  
			    	   
			    	  	
				  
	  
	       	 	
			    	 	 
			    		 
				  
	  
	       		
			    	   
			    	 	 
				  
	  
	  	    	  
			    	 		
			    		 
				  
	  
	  	    	 	
			    			
			    	  	
				  
	  
	  	    		 
	 	 	
 	




```

# [Width](https://github.com/stestoltz/Width) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aed9ebb46e65536c42aea6c)

```
QimGwwAGGwwwmwAiimacwimGwwAGGwwwmwAiiwAfcwwfcwGfcwmfcwWfcGifcGffcGcfcGacwwAfiimwWfiGafaGcfiGiiWffwwfiimGifiGffaGafiwmiWffwGfiimwmfiGcfaGffiwWiWiWimfiAWGaGmmFimmaAWGafffWwfiWfaGaGmmFimmaAWGaiAfWwfiWGiGWmciiGaiiGaGmiimcwAGmGfwWimcAiWwfiWiWimGWmiwWGmimfwiWfFmcwWwAwmimiWfFmamiGwGamFimiWiWQwwAwZwZcwcaww
```

# [x86 Assembly (nasm)](https://www.nasm.us/) (@kurgm)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5af069cd4087351ef652d06a)

# [Z80](https://sites.google.com/site/codegolfingtips/Home/z80) (@hakatashi)
[**981** bytes](https://esolang.hakatashi.com/contests/4/submissions/5aec439346e65536c42ae7cb)

