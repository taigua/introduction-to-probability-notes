# Conditioning on evidence

## Problem 1
设事件$A$表示电子邮件是垃圾邮件，则$A$的先验概率为$P(A)=0.8$，
且$P(A^c)= 1-P(A)=0.2$。设事件$B$表示出现"free money"短语，
则$P(B|A)=0.1$，$P(B|A^c)=0.01$。我们想知道的是$P(A|B)$，根据贝
叶斯法则和全概公式可知：

$$
\begin{align*}
P(A|B) &= \frac{P(A)P(B|A)}{P(B)} \\
&= \frac{P(A)P(B|A)}{P(A)P(B|A) + P(A^c)P(B|A^c)} \\
&= \frac{0.8*0.1}{0.8*0.1 + 0.2*0.01} \\
&\approx 0.9756
\end{align*}
$$

或者我们用**Odds**形式求解：

$$
\begin{align*}
odds(A|B) &= \frac{P(A|B)}{P(A^c|B)} \\
&= \frac{P(A)P(B|A)}{P(A^c)P(B|A^c)} \\
&= \frac{0.8*0.1}{0.2*0.01} \\
&= 40
\end{align*}
$$

因此：$P(A|B) = \frac{odds(A|B)}{1+odds(A|B)} = \frac{40}{41} \approx 0.9756$。

## Problem 2
设事件$I$表示同卵双胞胎，概率为$P(I)=1/3$；事件$F$表示异卵双胞胎，
概率为$P(F)=2/3$。设事件$B$表示两个孩子是男孩，则有题设可知：
$P(B|I)=1/2$，$P(B|F)=1/2 \times 1/2=1/4$。我们想知道的是$P(I|B)$，
根据贝叶斯法则和全概公式：

$$
\begin{align*}
P(I|B) &= \frac{P(I)P(B|I)}{P(B)} \\
&= \frac{P(I)P(B|I)}{P(I)P(B|I) + P(F)P(B|F)} \\
&= \frac{1/3 \times 1/2}{1/3 \times 1/2 + 2/3 \times 1/4} \\
&= \frac{1}{2}
\end{align*}
$$

或者我们用**Odds**形式求解：

$$
\begin{align*}
odds(I|B) &= \frac{P(I|B)}{P(F|B)} \\
&= \frac{P(I)P(B|I)}{P(F)P(B|F)} \\
&= \frac{1/3 \times 1/2}{2/3 \times 1/4} \\
&= 1
\end{align*}
$$

因此：$P(I|B) = \frac{odds(I|B)}{1+odds(I|B)}=\frac{1}{2}$。

## Problem 3

设事件$S$表示男子吸烟，事件$C$表示男子患有肺癌。由题设可知$P(S)=0.216$，
$P(S^c)=0.784$，$\frac{P(C|S)}{P(C|S^c)}=23$。

我们计算$odds(S|C)$：

$$
\begin{align*}
odds(S|C) &= \frac{P(S)}{P(S^c)} \frac{P(C|S)}{P(C|S^c)}  \\
&= \frac{0.216}{0.784} \cdot 23 \\
&\approx 6.3367
\end{align*}
$$

所以，已知男子得了肺癌，其吸烟的概率为：$P(C|S) \approx \frac{6.3367}{1+6.3367} = 0.8637$。

## Problem 4
**(a)**

通过题设我们知道：$P(K)=p$，$P(R|K)=1$，$P(R|K^c)=1/n$。

我们求$odds(K|R)$：

$$
\begin{align*}
odds(K|R) &= \frac{P(K)P(R|K)}{P(K^c)P(R|K^c)} \\
&= \frac{p \cdot 1}{(1-p)(1/n)} \\
&= \frac{np}{1-p}
\end{align*}
$$

则$P(K|R) = \frac{\frac{np}{1-p}}{1+\frac{np}{1-p}} = \frac{np}{1-p+np}$。

**(b)**

我们比较$P(K|R)$和$P(K)$：

$$
\begin{align*}
P(K|R) - P(K) &= \frac{np}{1-p+np} - p \\
&= \frac{np - p(1-p+np)}{1-p+np} \\
&= \frac{np-p+p^2-np^2}{1-p+np} \\
&= \frac{(n-1)p - (n-1)p^2}{1-p+np} \\
&= \frac{(n-1)(p-p^2)}{1-p+np}
\end{align*}
$$

我们知道$p \le 1$且$n \ge 1$，所以$1-p+np > 0$，$n-1 \ge 0$且
$p-p^2 \ge 0$，因此$P(K|R) - P(K) \ge 0$，故$P(K|R) \ge p$。
这符合直觉，因为如果Fred选对了答案，显然他更有可能知道答案（而不是蒙对）。

当$p=1$（即Fred百分百知道答案）或者$n=1$（只有一个选项）时，$P(K|R)=p$。

## Problem 5
**使用条件概率**：

设事件$B$为第一张牌是黑桃A，事件$C$为第二张牌是梅花8，事件$A$为第三张牌是A。则我们要求的是$P(A|C,B)$，根据条件概率下的贝叶斯法则：

$$
\begin{align*}
P(A|C,B) &= \frac{P(C|A,B)P(A|B)}{P(C|B)} \\
&= \frac{1/50 \times 3/51}{1/51} \\
&= \frac{3}{50}
\end{align*}
$$


**使用对称性**：

根据对称性，对于第三张牌，所有剩下的$50$张牌都是等概率出现的，因此有
$50$种可能性，其中有$3$张是A，因此第三张牌是A的概率为$\frac{3}{50}$。

## Problem 6
设事件$H$表示选中的硬币是双正面硬币，设事件$S$表示掷硬币七次都是正面朝上。由题设可知$P(H)=1/100$，$P(H^c)=99/100$，$P(S|H)=1$且$P(S|H^c)=(1/2)^7$。我们需要计算$P(H|S)$。

$$
\begin{align*}
odds(H|S) &= \frac{P(H)P(S|H)}{P(H^c)P(S|H^c)} \\
&= \frac{1/100 \cdot 1}{99/100 \cdot (1/2)^7} \\
&= \frac{2^7}{99}
\end{align*}
$$

则$P(H|S) = \frac{2^7/99}{1+2^7/99} \approx 0.5639$。

## Problem 7
设事件$S$表示掷硬币七次都是正面朝上。

**(a)**

由题设可知，$P(S|D)=\frac{1}{100}+\frac{99}{100 \cdot 2^7}$且$P(S|D^c)=\frac{1}{2^7}$。
我们需要计算$P(D|S)$，根据贝叶斯法则和全概公式可知：

$$
\begin{align*}
P(D|S) &= \frac{P(D)P(S|D)}{P(S)} \\
&= \frac{P(D)P(S|D)}{P(D)P(S|D) + P(D^c)P(S|D^c)} \\
&= \frac{1/2 \cdot (1/100 + 99/(100 \cdot 2^7))}
{1/2 \cdot (1/100 + 99/(100 \cdot 2^7)) + 1/2 \cdot 1/2^7} \\
&\approx 0.6942
\end{align*}
$$

**(b)**

设事件$H$表示选中的硬币是双正面硬币。
由题设可知，$P(H) = 1/2 \cdot 1/100 + 1/2 \cdot 0 = 1/200$，
$P(S|H)=1$，$P(H^c) = 199/200$且$P(S|H^c)=1/2^7$。
我们需要计算$P(H|S)$，计算$odds(H|S)$：

$$
\begin{align*}
odds(H|S) &= \frac{P(H)P(S|H)}{P(H^c)P(S|H^c)} \\
&= \frac{1/200 \cdot 1}{199/200 \cdot 1/2^7} \\
&= \frac{2^7}{199}
\end{align*}
$$

因此，$P(H|S)=\frac{2^7/199}{1 + 2^7/199} \approx 0.3914$。

## Problem 8
设事件$D$表示手机屏有缺陷，事件$A$、$B$和$C$分别表示屏幕由厂商A、B
和C供货。由题设可知，$P(A)=0.5$，$P(B)=0.3$，$P(C)=0.2$，
$P(D|A)=0.01$，$P(D|B)=0.02$以及$P(D|C)=0.03$。我们要计算$P(A|D)$：

$$
\begin{align*}
P(A|D) &= \frac{P(A)P(D|A)}
{P(A)P(D|A)+P(B)P(D|B)+P(C)P(D|C)} \\
&= \frac{0.5*0.01}{0.5*0.01 + 0.3*0.02 + 0.2*0.03} \\
&\approx 0.2941
\end{align*}
$$

## Problem 9
**(a)**

$$
\begin{align*}
P(A_1|B) &= \frac{P(A_1)P(B|A_1)}{P(B)} \\
&= \frac{P(A_1)}{P(B)} \\
&= \frac{P(A_2)}{P(B)} \\
&= \frac{P(A_2)P(B|A_2)}{P(B)} \\
&= P(A_2|B)
\end{align*}
$$

**(b)**

直观上，基于$B$进行条件化相当于把样本空间缩小至$B$。由于$A_1$和
$A_2$都完全包含在$B$中，且它们的先验概率相同，所以当样本空间缩小
至$B$时，它们被同一因子$\frac{1}{P(B)}$重新归一化，因此后验概率
必然也相同。换句话说，$B$对$A_1$和$A_2$的“支持程度”完全一样。

例如，设某种症状$B$可能由两种疾病$A_1$，$A_2$或者其他原因$C$引起。假设三种原因互斥，且$P(A_1)=P(A_2)=0.1$，$P(C)=0.2$，并且$A_1$，
$A_2$和$C$都导致$B$。于是$P(B)=P(A_1)+P(A_2)+P(C)=0.4$。

观察到症状$B$之后，$P(A_1|B)=\frac{0.1}{0.4}=0.25$，
$P(A_2|B)=\frac{0.1}{0.4}=0.25$。两者后验概率相同。虽然症状$B$
使得$A_1$和$A_2$的概率从$0.1$上升至$0.25$，但$B$并没有改变它们
之间的相对可能性。

## Problem 10
**(a)**

$$
\begin{align*}
P(A_3|A_1) &= P(A_2|A_1)P(A_3|A_1, A_2) + P(A_2^c|A_1)P(A_3|A_1, A_2^c) \\
&= 0.8*0.8 + 0.2*0.3 \\
&= 0.7
\end{align*}
$$

$$
\begin{align*}
P(A_3|A_1^c) &= P(A_2|A_1^c)P(A_3|A_1^c, A_2) + P(A_2^c|A_1^c)P(A_3|A_1^c, A_2^c) \\
&= 0.3*0.8 + 0.7*0.3 \\
&= 0.45
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(A_3) &= P(A_1)(A_3|A_1) + P(A_1^c)P(A_3|A_1^c) \\
&= 0.75*0.7 + 0.25*0.45 \\
&= 0.6375
\end{align*}
$$

## Problem 11

使用**Odds**公式的贝叶斯形式可知：

$$
\begin{align*}
\frac{P(A|W)}{P(A^c|W)} &=
\frac{P(A)}{P(A^c)} \cdot \frac{P(W|A)}{P(W|A^c)} \\
\frac{0.6}{0.4} &= odds(A) \cdot \frac{0.7}{0.3} \\
odds(A) &= \frac{9}{14}
\end{align*}
$$

因此，$P(A)=\frac{odds(A)}{1+odds(A)} \approx 0.3913$。

## Problem 12
**(a)**

设事件$A$表示Alice发送了比特$1$，事件$B$表示Bob收到了比特$1$。
由题设可知，$P(A)=P(A^c)=0.5$，$P(B|A)=0.9$，$P(B^c|A)=0.1$，
$P(B^c|A^c)=0.95$以及$P(B|A^c)=0.05$。

$$
\begin{align*}
odds(A|B) &= \frac{P(A)P(B|A)}{P(A^c)P(B|A^c)} \\
&= \frac{0.5*0.9}{0.5*0.05} \\
&= 18
\end{align*}
$$

因此，$P(A|B)=\frac{18}{1+18} \approx 0.9474$。

**(b)**

设事件$A$表示Alice发送了比特$1$，事件$B_i \ (i \in [1,3])$表示
Bob收到的第$i$位比特是$1$。由题设可知，$P(A)=P(A^c)=0.5$，$P(B_i|A)=0.9$，$P(B_i^c|A)=0.1$，$P(B_i^c|A^c)=0.95$以及$P(B_i|A^c)=0.05$。我们要计算$P(A|B_1,B_2,B_3^c)$：

$$
\begin{align*}
P(A|B_1,B_2,B_3^c) &= \frac{P(A)P(B_1,B_2,B_3^c|A)}{P(B_1,B_2,B_3^c)} \\
&=\frac{P(A)P(B_1,B_2,B_3^c|A)}{P(A)P(B_1,B_2,B_3^c|A) + P(A^c)P(B_1,B_2,B_3^c|A^c)} \\
&=\frac{P(A)P(B_1|A)P(B_2|A)P(B_3|A)}{P(A)P(B_1|A)P(B_2|A)P(B_3^c|A) 
+ P(A^c)P(B_1|A^c)P(B_2|A^c)P(B_3^c|A^c)} \\
&= \frac{0.5*0.9^2*0.1}{0.5*0.9^2*0.1 + 0.5*0.05^2*0.95} \\
&\approx 0.9715
\end{align*}
$$

## Problem 13
设事件$D$表示感染了该疾病，事件$A$表示A公司的测试准确，事件B表示B公司的测试准确。由题设可知，$P(D)=0.01$，$P(A|D)==P(A|D^c)=0.95$。

**(a)**

我们需要知道A公司以及B公司的准确率。由B公司的测试方法可知，$P(B|D)=0$以及$P(B|D^c)=1$。

由全概公式可知：

$$
\begin{align*}
P(A) &= P(D)P(A|D) + P(D^c)P(A|D^c) \\
&= 0.01*0.95 + 0.99*0.95 \\
&= 0.95
\end{align*}
$$

$$
\begin{align*}
P(B) &= P(D)P(B|D) + P(D^c)P(B|D^c) \\
&= 0.01*0 + 0.99*1 \\
&= 0.99
\end{align*}
$$

因此公司B的准确率确实高于公司A。

**(b)**

因为对于疾病监测，我们更关心的是测试的灵敏度，即倾向于不要漏掉患病
的人。而A公司的灵敏度为0.95，B公司的灵敏度为0。

**(c)**

1. 如果灵敏度和特异度相同，都为$x$，由$0.01x+0.99x > 0.99$可知，$x > 0.99$即可。
2. 如果灵敏度为1，设特异度为$x$，由$0.01*1 + 0.99x > 0.99$可知，$x > \frac{98}{99}$即可。
3. 如果特异度为1，设灵敏度为$x$，由$0.01x + 0.99*1 > 0.99$可知，$x > 0$即可。

## Problem 14
**(a)**

直觉上，$P(A|B)$高一些。因为报警装置是为了防盗，如果Peter被盗了的话，装报警装置的概率会高一些。

**(b)**

直觉上，$P(B|A^c)$高一些。因为报警装置可以防盗窃，因此如果没装报警
装置的话，被盗窃的概率高一些。

**(c)**

由$P(A|B) > P(A|B^c)$可以推出：

$$
\begin{align*}
P(A|B) > P(A|B^c) &\implies \\
P(A|B) - P(A|B^c) > 0 &\implies \\
\frac{P(A \cap B)}{P(B)} - \frac{P(A)P(B^c|A)}{P(B^c)} > 0 &\implies \\
\frac{P(A \cap B)}{P(B)} - \frac{P(A)(1-P(B|A))}{P(B^c)} > 0 &\implies \\
\frac{P(B^c)P(A \cap B) - P(B)P(A)(1-P(B|A))}{P(B)P(B^c)} > 0 &\implies \\
P(B^c)P(A \cap B) - P(B)P(A)(1-P(B|A)) > 0 &\implies \\
(1-P(B))P(A \cap B) - P(B)(P(A) - P(A \cap B)) > 0 &\implies \\
P(A \cap B) - P(B)P(A \cap B) - P(A)P(B) + P(B)P(A \cap B) > 0 \implies \\
P(A \cap B) - P(A)P(B) > 0 &\implies \\
P(A \cap B) > P(A)P(B)
\end{align*}
$$

我们比较$P(B|A)$和$P(B|A^c)$：

$$
\begin{align*}
P(B|A) - P(B|A^c)
&= \frac{P(A \cap B)}{P(A)} - \frac{P(B)P(A^c|B)}{P(A^c)} \\
&= \frac{P(A \cap B)}{P(A)} - \frac{P(B)(1-P(A|B))}{P(A^c)} \\
&= \frac{(1-P(A))P(A \cap B) - P(A)(P(B) - P(A \cap B))}{P(A)P(A^c)} \\
&= \frac{P(A \cap B)-P(A)P(A \cap B) - P(A)P(B)+P(A)P(A \cap B)}{P(A)P(A^c)} \\
&= \frac{P(A \cap B) - P(A)P(B)}{P(A)P(A^c)} > 0
\end{align*}
$$

因此，$P(A|B) > P(A|B^c) \implies P(B|A) > P(B|A^c)$。

**(d)**

在(a)中，我们假设Peter做决策根据是否遭到了盗窃来决定的，也就是说，
Peter倾向于在遇到盗窃后决定安装报警装置。因此如果遭到了抢劫，Peter
更倾向于安装报警装置，这也比较符合常理。

但在(b)中，我们假设窃贼是在Peter安装了报警装置后才决定要不要进行
盗窃，因此Peter没有安装报警装置的情况下，似乎被盗窃的概率较大。
但是实际上，窃贼更可能在Peter安装报警装置之前就实施了盗窃。
因此又回到了(a)中，Peter安装报警器是因为受到了盗窃，也就是
(c)中论证的情况。

## Problem 15
让我们比较这几个条件概率：$P(A \cap B|A)$，$P(A \cap B|B)$和
$P(A \cap B|A \cup B)$。

$$
P(A \cap B | A) = \frac{P((A \cap B) \cap A)}{P(A)} = \frac{P(A \cap B)}{P(A)} \\
P(A \cap B | B) \frac{P((A \cap B) \cap B)}{P(B)} = \frac{P(A \cap B)}{P(B)} \\
P(A \cap B | A \cup B) = \frac{P((A \cap B) \cap (A \cup B))}{P(A \cup B)}
= \frac{P(A \cap B)}{P(A \cup B)}
$$

分子相同，分母越小的概率越大，因此$P(A \cap B | A)$的概率大于其他两种情况。因此我们更期望看到事件$A$发生。

## Problem 16
由$P(A|B) \le P(A)$可得：

$$
\begin{align*}
P(A|B) \le P(A) &\implies \\
\frac{P(A \cap B)}{P(B)} \le P(A) &\implies \\
P(A \cap B) \le P(A)P(B)
\end{align*}
$$

然后比较$P(A|B^c)$和$P(A)$：

$$
\begin{align*}
P(A|B^c) - P(A) &= \frac{P(A)P(B^c|A)}{P(B^c)} - P(A) \\
&= \frac{P(A)(1-P(B|A))}{1-P(B)} - P(A) \\
&= \frac{P(A)-P(A)P(B|A) - P(A) + P(A)P(B)}{1-P(B)} \\
&= \frac{P(A)P(B) - P(A \cap B)}{1-P(B)}
\end{align*}
$$

由$P(A \cap B) \le P(B)P(B)$可知，$P(A|B^c) - P(A) \ge 0$，因此
$P(A|B^c) \ge P(A)$。

直觉上看：$P(A) = P(B)P(A|B) + P(B^c)P(A|B^c)$，且$P(B)$和$P(B^c)$均小于等于1，因此如果$P(A|B)$小于等于$P(A)$，那么$P(A|B^c)$必须大于等于$P(A)$才能满足等式。

这就相当于全班平均成绩为80分，已知全体男生平均分小于等于80，那么全体女生平均乘积必须大于等于80，才有可能把平均分拉回80分。

## Problem 17

**(a)**

$$
\begin{align*}
P(A^c|B^c) &= 1 - P(A|B^c) \\
&= 1 - \frac{P(A)P(B^c|A)}{P(B^c)} \\
&= 1 - \frac{P(A)(1 - P(B|A))}{P(B^c)} \\
&= 1 - \frac{P(A)(1 - 1)}{P(B^c)} \quad (\because P(B|A)=1)  \\
&= 1
\end{align*}
$$

**(b)**

设$P(A)=p$，$P(B|A)=1-\epsilon$，以及$P(B|A^c)=q$，这里$\epsilon$为任意小正数。

$$
\begin{align*}
P(A^c|B^c) &= \frac{P(A^c)P(B^c|A^c)}{P(B^c)} \\
&= \frac{P(A^c)P(B^c|A^c)}{P(A^c)P(B^c|A^c) + P(A)P(B^c|A)} \\
&= \frac{(1-p)(1-q)}{(1-p)(1-q)+p(1-(1-\epsilon))} \\
&= \frac{(1-p)(1-q)}{(1-p)(1-q)+p\epsilon}
\end{align*}
$$

让我们假设$(1-q)=\epsilon^2$，即$P(B^c|A^c)=\epsilon^2$，则

$$
\begin{align*}
P(A^c|B^c) &= \frac{(1-p)\epsilon^2}{(1-p)\epsilon^2 + p\epsilon} \\
&= \frac{(1-p)\epsilon}{(1-p)\epsilon + p}
\end{align*}
$$

因此如果$P(B|A)$趋近于1时，如果$P(B^c|A^c)$更快地趋近于0，则
$P(A^c|B^c)$趋近于0。

举个例子，假设我们从1到1000中选一个数字，事件$A$表示选中的数字位于$[1, 500]$，
而事件$B$表示选了除$500$以外的任何数字。则$P(B|A) = \frac{P(A \cap B)}{P(A)} = \frac{0.499}{0.5} = 0.998 \approx 1$。
此时$B^c = \{500\} \subset A$，$P(B)=0.001\neq0$，$B^c \cap A^c = \emptyset$，因此$P(B^c|A^c)$已经是0（更快地趋近于0），而$P(A^c|B^c)$同样为0。

## Problem 18

$$
\begin{align*}
P(A|B) &= \frac{P(A \cap B)}{P(B)} \\
&= \frac{P(A \cap B)}{P((B \cap A) \cup(B \cap A^c)) } \\
&= \frac{P(A \cap B)}{P(B \cap A) + P(B \cap A^c)} \\

\text{and } P(A) &= 1 \Rightarrow P(A^c) = 0 \Rightarrow P(B \cap A^c) = 0, \text{so} \\
P(A|B) &= \frac{P(A \cap B)}{P(B \cap A)} = 1
\end{align*}
$$

## Problem 19

福尔摩斯这句话在概率论中的解释是：

假设有$n$个互不影响的事件$H_1, ..., H_n$可能导致事件$A$发生，现在事件$A$发生了，而我们排除了$H_1, ..., H_n$，
即$P(H_1|A) = ... = P(H_{n-1}|A)=0$，则哪怕$P(H_n)$本身非常小，$P(H_n|A)=1$。

也就是说：如果证据确凿地排除了所有可能的可能性，那么极低的先验概率并不妨碍一个假设的后验概率为1。

用公式表达：

$$
\begin{align*}
P(H_n|B) &= \frac{P(H_n)P(B|H_n)}{P(B)} \\
&= \frac{P(H_n)P(B|H_n)}{\sum_{i=1}^n(P(H_i)P(B|H_i))} \\
&= \frac{P(H_n)P(B|H_n)}{P(H_n)P(B|H_n)} \\
&= 1
\end{align*}
$$

## Problem 20
**(a)**

第一张牌是Q，此时样本空间变为：
$\{(Q_S, J_S), (Q_S, J_H), (Q_S, Q_H), (Q_H, J_S), (Q_H, J_H), (Q_H, Q_S)\}$，因此两张牌都是Q的概率为$\frac{2}{6} = \frac{1}{3}$。

或者使用贝叶斯公式：

设事件$A$表示第一张牌是Q，事件$B$表示两张牌都是Q。根据已知条件，$P(A) = \frac{2}{4}=\frac{1}{2}$。

$$
\begin{align*}
P(B|A) &= \frac{P(B)P(A|B)}{P(A)} \\
&= \frac{\frac{1}{\binom{4}{2}} \cdot 1}{\frac{1}{2}} \\
&= \frac{1}{3}
\end{align*}
$$

**(b)**

至少一张牌是Q，此时样本空间变为：
$\{(Q_H, J_H), (Q_H, J_S), (Q_H, Q_S), (Q_S, J_H), (Q_S, J_S),
(J_H, Q_H), (J_S, Q_H), (Q_S, Q_H), (J_H, Q_S), (J_S, Q_S)
\}$，
因此两张牌都为Q的概率为：$\frac{2}{10}=\frac{1}{5}$。

或者使用贝叶斯公式：

设事件$A$表示至少一张牌是Q，事件$B$表示两张牌都是Q。根据已知条件，$P(A) = 1 - P(A^c) = 1 - \frac{1}{\binom{4}{2}}=\frac{5}{6}$。

$$
\begin{align*}
P(B|A) &= \frac{P(B)P(A|B)}{P(A)} \\
&= \frac{\frac{1}{\binom{4}{2}} \cdot 1}{\frac{5}{6}} \\
&= \frac{1}{5}
\end{align*}
$$

**(c)**

其中一张牌为红桃Q，此时样本空间变为：
$\{(Q_H, J_S), (Q_H, J_H), (Q_H, Q_S), (J_S, Q_H),
(J_H, Q_H), (Q_S, Q_H)\}$，因此两张牌都是Q的概率为$\frac{2}{6}=\frac{1}{3}$。

或者使用贝叶斯公式：

设事件$A$表示其中一张牌是红桃Q，事件$B$表示两张牌都是Q。根据已知条件，$P(A) = 1 - P(A^c) = 1 - \frac{\binom{3}{2}}{\binom{4}{2}}=\frac{1}{2}$。

$$
\begin{align*}
P(B|A) &= \frac{P(B)P(A|B)}{P(A)} \\
&= \frac{\frac{1}{\binom{4}{2}} \cdot 1}{\frac{1}{2}} \\
&= \frac{1}{3}
\end{align*}
$$

## Problem 21
**(a)**

至少两次正面朝上，此时样本空间变为：
$\{(H, H, T), (H, T, H), (H, H, H), (T, H, H)\}$，
因此三次都是正面朝上的概率为：$\frac{1}{4}$。

或者使用贝叶斯公式：

设事件$A$表示至少两次是正面朝上，事件$B$表示三次都是正面朝上，事件$C$表示只有两次正面朝上。

$$
\begin{align*}
P(B|A) &= \frac{P(B)P(A|B)}{P(A)} \\
&= \frac{P(B)P(A|B)}{P(B)P(A|B) + P(C)P(A|C)} \\
&= \frac{P(B) \cdot 1}{P(B) \cdot 1 + P(C) \cdot 1} \\
&= \frac{\frac{1}{2^3}}{\frac{1}{2^3}+\frac{\binom{3}{2}}{2^3}} \\
&= \frac{1}{4}
\end{align*}
$$

**(b)**

随机抽两张纸条都是正面朝上，则样本空间变为：$\{\{H, H, T\}, \{H, H, H\}\}$，
因此三次都是正面朝上的概率为$\frac{1}{2}$。


或者使用贝叶斯公式：

设事件$A$表示随机抽两张纸条都是正面朝上，事件$B$表示三次投掷都是正面朝上，事件$C$表示只有两次正面朝上。

$$
\begin{align*}
P(B|A) &= \frac{P(B)P(A|B)}{P(A)} \\
&= \frac{P(B)P(A|B)}{P(B)P(A|B) + P(C)P(A|C)} \\
&= \frac{P(B) \cdot 1}{P(B) \cdot 1 + P(C) \cdot \frac{1}{\binom{3}{2}}} \\
&= \frac{\frac{1}{2^3}}{\frac{1}{2^3} + \frac{\binom{3}{2}}{2^3} \cdot \frac{1}{\binom{3}{2}}} \\
&= \frac{1}{2}
\end{align*}
$$

## Problem 22

设事件$A$表示取出的弹球是绿色的，事件$B$表示剩下的弹球也是绿色的，事件$C$表示取出的原有的弹球（$P(C) = P(C^c) = \frac{1}{2}$），事件$D$表示两个球都是绿色的（$P(D)=\frac{1}{2}$）。

$$
\begin{align*}
P(B|A) &= \frac{P(A \cap B)}{P(A)} \\
&= \frac{P(D)}{P(A)} \\
&= \frac{P(D)}{P(C)P(A|C) + P(C^c)P(A|C^c)} \\
&= \frac{\frac{1}{2}}
        {\frac{1}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot 1} \\
&= \frac{2}{3}
\end{align*}
$$

## Problem 23

假设抢劫案发生在下午1点到3点之间，事件$E_1$表示嫌疑人下午1点到2点的在案发地附近咖啡馆，事件$E_2$表示嫌疑人下午2点到3点的在案发地附近咖啡馆。
显然$P(G|E_1) > P(G|E_2)$，$P(G|E_2) > P(G)$（案发事件在案发地附近目击到嫌疑人显然提升了嫌疑人有罪的概率），
但是$P(G|E_1,E_2) < P(G)$（案发时间内嫌疑人一直在咖啡馆反而为其提供了不在场证明）。

## Problem 24

$$
P(A_1\cup A_2|B) = P(A_1|B) + P(A_1|B) - P(A_1 \cap A_2|B) \\
P(A_1\cup A_2|C) = P(A_1|C) + P(A_1|C) - P(A_1 \cap A_2|C) \\
P(A_1|B) > P(A_1|C) \text{ and } P(A_2|B) > P(A_2|C)
$$

因此，$P(A_1\cup A_2|B) < P(A_1 \cup A_2|C)$要成立，我们需要找
$P(A_1 \cup A_2|B)$比$P(A_1 \cup A_2|C)$大得多的例子。

假设我们进行了如下实验：

有100个病人，分成两个组，每组50人。事件$B$表示这组病人使用了新药，事件$C$
表示这组病人使用的是旧药。事件$A_1$表示病人感到恶心，事件$A_2$表示病人感到头疼。

使用新药的50个病人中，30个恶心且头疼，剩下的20个没有不良反应。
使用旧药的50个病人中，25个恶心，25个头疼。

根据以上实验结果可知：
$P(B) = P(C) = 0.5$，$P(A_1 \cap A_2|B)=0.3$，$P(A_1|C)=P(A_2|C)=0.5$，$P(A_1 \cap A_2|C) = 0$。

而$P(A_1|B) = P(A_2|B) = \frac{0.3}{0.5} = 0.6$，满足$P(A_1|B)>P(A_1|C)$，$P(A_2|B)>P(A_2|C)$。

此时$P(A_1 \cup A_2|B) = P(A_1|B) + P(A_1|B) - P(A_1 \cap A_2|B) = 0.6 + 0.6 - 0.3 = 0.9$，
$P(A_1\cup A_2|C) = P(A_1|C) + P(A_1|C) - P(A_1 \cap A_2|C) = 0.5 + 0.5 - 0 = 1$。$P(A_1 \cup A_2|B) < P(A_1 \cup A_2|C)$。

## Problem 25
设事件$A$表示嫌疑人A有罪，事件$B$表示嫌疑人B有罪，事件$C$表示犯罪现场发现的血型和嫌疑人A匹配。由题设可知：$P(A)=P(B)=0.5$。

**(a)**

$$
\begin{align*}
P(A|C) &= \frac{P(A)P(C|A)}{P(C)} \\
&= \frac{P(A)P(C|A)}{P(A)P(C|A) + P(B)P(C|B)} \\
&= \frac{0.5*1}{0.5*1 + 0.5 * 0.1} \\
&= \frac{10}{11}
\end{align*}
$$

**(b)**

设事件$D$表示犯罪现场发现的血型和嫌疑人B匹配。

$$
\begin{align*}
P(D|C) &= P(A|C)P(D|C,A) + P(B|C)P(D|C,B) \\
&= \frac{10}{11} \cdot \frac{1}{10} + (1-\frac{10}{11}) \cdot 1 \\
&= \frac{2}{11}
\end{align*}
$$

## Problem 26
**(a)**

$$
\begin{align*}
P(L|M_1) &= \frac{P(L)P(M_1|L)}{P(M_1)} \\
&= \frac{P(L)P(M_1|L)}{P(L)P(M_1|L) + P(L^c)P(M_1|L^c)} \\
&= \frac{0.1*0.9}{0.1*0.9 + 0.9*0.1} \\
&= \frac{1}{2}
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(L|M_1,M_2) &= \frac{P(L)P(M_1,M_2|L)}{P(M_1,M_2)} \\
&= \frac{P(L)P(M_1,M_2|L)}{P(L)P(M_1,M_2|L) + P(L^c)P(M_1,M_2|L^c)} \\
&= \frac{0.1*0.9^2}{0.1*0.9^2 + 0.9*0.1^2} \\
&= \frac{9}{10}
\end{align*}
$$

**(c)**

是的，它们相同，因为贝叶斯规则是一致的。在给定各种证据的情况下，某一事件发生的概率并不取决于这些证据被纳入更新后概率的顺序。

## Problem 27
设事件$G$表示该嫌疑人有罪，事件$T$表示犯罪现场发现罪犯血型分别是1和2。

$$
\begin{align*}
P(G|T) &= \frac{P(G)P(T|G)}{P(T)} \\
&= \frac{P(G)P(T|G)}{P(G)P(T|G) + P(G^c)P(T|G^c)} \\
&= \frac{pp_2}{pp_2 + (1-p)2p_1p_2} \\
&= \frac{p_2}{p + 2p_1(1-p)}
\end{align*}
$$

$P(G|T)$要想大于$P(G)$，则$p_1 > \frac{1}{2}$。这也就意味着，如果某个血型在人群中越稀少，则其出现在犯罪现场将会提升对应嫌疑人的有罪概率。

## Problem 28
**(a)**

设事件$D$表示Fred患病，事件$T$表示测试呈阳性。

$$
\text{odds}(D) = \frac{P(D|T)}{P(D^c|T)} = \frac{P(D)P(T|D)}{P(D^c)P(T|D^c)}
$$

**(b)**

假设总体由10000人组成，其中只有1%患有该疾病。因此，有100人患病，9900人未患病。
假设该检测的灵敏度和特异度均为95%。那么，在100名患者中，95人检测结果为阳性，
5人检测结果为阴性；在9900名未患病者中，9405人检测结果为阴性，495人检测结果为阳性。

因此，$P(D|T) = \frac{95}{95 + 495}$。

我们可以看到为什么特异度比灵敏度更重要。由于该病罕见，大多数人并未患病。而特异度是以未患病人群所占比例来衡量的，因此特异度的微小变化，对应的人数变化会远大于灵敏度变化所对应的人数变化。

## Problem 29
设事件$G_i$表示第$i$个孩子为女孩，事件$C_i$表示第$i$个孩子具有C特征。

$$
\begin{align*}
P(G_1 \cap G_2|(G_1 \cap C_1) \cup (G_2 \cap C_2))
&= \frac{P((G_1 \cap G_2) \cap ((G_1 \cap C_1) \cup (G_2 \cap C_2)))}
       {P((G_1 \cap C_1) \cup (G_2 \cap C_2))} \\
&= \frac{P(((G_1 \cap G_2) \cap (G_1 \cap C_1)) \cup ((G_1 \cap G_2) \cap (G_2 \cap C_2)))}
        {P(G_1 \cap C_1) + P(G_2 \cap C_2) - P(G_1 \cap C_1 \cap G_2 \cap C_2)} \\
&= \frac{P((G_1 \cap G_2 \cap C_1) \cup (G_1 \cap G_2 \cap C_2))}
        {P(G_1)P(C_1) +P(G_2)P(C_2) - P(G_1)P(C_1)P(G_2)P(C_2)} \\
&= \frac{P(G_1)P(G_2)P(C_1) + P(G_1)P(G_2)P(C_2) - P(G_1)P(C_1)P(G_2)P(C_2)}
        {P(G_1)P(C_1) +P(G_2)P(C_2) - P(G_1)P(C_1)P(G_2)P(C_2)} \\
&= \frac{0.5*0.5*p + 0.5*0.5*p - 0.5*0.5*p*p}{0.5p + 0.5p - 0.5*0.5*p*p} \\
&= \frac{0.5p - 0.25p^2}{p - 0.25p^2} \\
&= \frac{2p - p^2}{4p - p^2} \\
&= \frac{2-p}{4-p}
\end{align*}
$$


# Independence and conditional independence

## Problem 30
**(a)**

它们之间不相互独立。A、B和C的按年龄排列可能有六种顺序：
ABC、ACB、BAC、BCA、CAB和CBA，此时A比C大的概率为$\frac{3}{6}=\frac{1}{2}$。
而我们已知A比B大，则样本空间变为：ABC、ACB、CAB，此时A比C大的概率为$\frac{2}{3}$。
因此知道A比B大提升了A比C大的概率。

**(b)**

$$
P(A>B|A>C) = \frac{P(A>B, A>C)}{P(A>C)} = \frac{1/3}{1/2} = \frac{2}{3}
$$

## Problem 31
设$A$为该事件，则$P(A \cap A)=P(A)P(A) \Rightarrow P(A)=P(A)^2$，此时$P(A)=0/1$。
即$A$为不可能事件或必然事件时，$A$独立于自身。

## Problem 32
**(a)**

$P(A>B)=P(A=4)=\frac{4}{6}=\frac{2}{3}$。

$P(B>C)=P(C=2)=\frac{4}{6}=\frac{2}{3}$。

$$
\begin{align*}
P(C>D) &= P((C=6 \cap D) \cup (C=2 \cap D=1)) \\
&= P(C=6)P(D) + P(C=2)P(D=1) \\
&= \frac{2}{6} \cdot 1 + \frac{4}{6} \cdot \frac{3}{6} \\
&= \frac{2}{3}
\end{align*}
$$

$$
\begin{align*}
P(D>A) &= P((D=5 \cap A) \cup (D=1 \cap A=0)) \\
&= P(D=5)P(A) + P(D=1)P(A=0) \\
&= \frac{3}{6} \cdot 1 + \frac{3}{6} \cdot \frac{2}{6} \\
&= \frac{2}{3}
\end{align*}
$$

**(b)**

$A>B$独立于$B>C$，因为$A>B$意味着$A=4$，没有提供任何关于$B>C$的信息。

$B>C$不独立于$C>D$，因为$B>C$意味着$C=2$，为$C>D$提供了信息。
$P(B>C \cap C>D)=P(B>C)P(C>D|B>C)=\frac{4}{6} \cdot \frac{3}{6} = \frac{1}{3} \neq P(B>C) \cdot P(C>D)$。

## Problem 33
对于C中的每个人，按照是不是Alice/Bob的朋友，可以分为四种模式：
$(0, 0), (1, 0), (0, 1), (1, 1)$，每种概率都是$\frac{1}{4}$。

**(a)**

$P(A=D)=(\frac{1}{2})^{|D|} \cdot (\frac{1}{2})^{100 - |D|} = (\frac{1}{2})^{100}$

**(b)**

$A \subseteq B$意味着对于$C$中的每个人，不存在$(1, 0)$（是Alice的朋友但不是Bob的朋友）这种模式，因此：
$P(A \subseteq B)=(\frac{3}{4})^{100}$。

**(c)**

$A \cup B=C$意味着，对于$C$中的每个人，一定是$A$或/且$B$的朋友，既不能再$(0, 0)$这种模式，因此：
$P(A \cup B=C)=(\frac{3}{4})^{100}$。

## Problem 34

**(a)**

已知事件$A$发生会提升$G^c$的后验概率，从而提升$B$的概率，因此事件$A$和$B$不独立。

我们也可以计算一下：

$$
\begin{align*}
P(A) &= P(G)P(A|G) + P(G^c)P(A|G^c) \\
&= gp_1 + (1-g)p_2 \\

P(B) &= P(G)P(B|G) + P(G^c)P(B|G^c) \\
&= gp_1 + (1-g)p_2 \\

P(AB) &= P(G)P(AB|G) + P(G^c)P(AB|G^c) \\
&= P(G)P(A|G)P(B|A,G) + P(G^c)P(A|G^c)P(B|A,G^c) \\
&= gp_1^2 + (1-g)p_2^2 \\
&\neq P(A)P(B) \quad (0 < g < 1)
\end{align*}
$$

**(b)**

$$
\begin{align*}
\text{odds}(G|A^c) &= \frac{P(G)P(A^c|G)}{P(G^c)P(A^c|G^c)} \\
&= \frac{g(1-p_1)}{(1-g)(1-p_2)}
\\
P(G|A^c) &= \frac{\frac{g(1-p_1)}{(1-g)(1-p_2)}}{1+\frac{g(1-p_1)}{(1-g)(1-p_2)}} \\
&= \frac{g(1-p_1)}{g(1-p_1) + (1-g)(1-p_2)}
\end{align*}
$$

**(c)**

$$
\begin{align*}
P(B|A^c) &= P(G|A^c)P(B|G,A^c) + P(G^c|A^c)P(B|G^c,A^c) \\
&= \frac{g(1-p_1)}{g(1-p_1) + (1-g)(1-p_2)} \cdot p_1 +
   (1-\frac{g(1-p_1)}{g(1-p_1) + (1-g)(1-p_2)}) \cdot p_2
\end{align*}
$$

## Problem 35
设事件$W_i$表示我赢了第$i$次游戏（$i=1,2$），事件$B$表示对手是初级水平，事件$I$表示对手是中级水平，以及事件$M$表示对手是高级水平。

**(a)**

$$
\begin{align*}
P(W_1) &= P(B)P(W_1|B) + P(I)P(W_1|I) + P(M)P(W_1|M) \\
&= \frac{1}{3} \cdot \frac{9}{10} + \frac{1}{3} \cdot \frac{1}{2}
   + \frac{1}{3} \cdot \frac{3}{10} \\
&= \frac{17}{30}
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(W_1W_2) &= P(B)P(W_1W_2|B) + P(I)P(W_1W_2|I) + P(M)P(W_1W_2|M) \\
&= P(B)P(W_1|B)P(W_2|B) + P(I)P(W_1|I)P(W_2|I) + P(M)P(W_1|M)P(W_2|M) \\
&= \frac{1}{3} \cdot (\frac{9}{10})^2 +
   \frac{1}{3} \cdot (\frac{1}{2})^2 +
   \frac{1}{3} \cdot (\frac{3}{10})^2 \\
&= \frac{23}{60} \\

P(W_2|W_1) &= \frac{P(W_1W_2)}{P(W_1)} \\
&= \frac{\frac{23}{60}}{\frac{17}{30}} \\
&= \frac{23}{34}
\end{align*}
$$

**(c)**

独立性是指知道一场游戏的结果不会提供关于另一场游戏结果的任何信息；而条件独立性则是上述说法在将所有概率都条件化于对手技能水平时的等价表述。

考虑到对手的技能水平，条件独立性是一个更合理的假设。这是因为赢得第一场比赛可以让玩家了解对手的技术水平，进而了解第二场比赛的结果。

## Problem 36
**(a)**

对于学校录取的学生，用$M$表示擅长数学，$B$表示擅长棒球，则一共有三种情况：
$(M, B^c), (M^c, B), (M, B)$，因此擅长棒球的概率有$\frac{2}{3}$。
如果擅长数学，则筛掉了擅长棒球但不删除数学的学生，擅长棒球的概率降为$\frac{1}{2}$。

**(b)**

首先证明$A$和$B$在条件$C$下不相互独立：

$$
\begin{align*}
P(A \cap B|C) &= \frac{P(A \cap B \cap C)}{P(C)} \\
&= \frac{P(A \cap B)}{P(C)} \\
&= \frac{P(A)P(B)}{P(C)} \\

P(A|C) &= \frac{P(A \cap C)}{P(C)} \\
&= \frac{P(A)}{P(C)} \\

P(B|C) &= \frac{P(B \cap C)}{P(C)} \\
&= \frac{P(B)}{P(C)} \\

P(A|C)P(B|C) &= \frac{P(A)P(B)}{P(C)^2} \\
&\neq P(A \cap B|C)
\end{align*}
$$

然后证明不等式成立：

$$
\begin{align*}
P(A|B,C) &= \frac{P(A \cap B|C)}{P(B|C)} \\
&= \frac{P(C)P(A|C)P(B|C)}{P(B|C)} \quad 
   (\text{从上面的不独立性可知：}P(A \cap B|C) = P(C)P(A|C)P(B|C)) \\
&= P(A|C)P(C) \quad (\text{由于}P(C) < 1) \\
&< P(A|C)
\end{align*}
$$

或者：

$
P(A|B,C) = P(A|B) = P(A) = P(A|\Omega) < P(A|C)
$

## Problem 37
**(a)**

$$
\begin{align*}
P(W) &= P(D_1 \cup D_2)P(W|D_1 \cup D_2) + P((D_1 \cup D_2)^c)P(W|(D_1 \cup D_2)^c) \\
&= (p_1 + p_2 - p_1p_2) + (1 - (p_1 + p_2 - p_1p_2))w_0 \\
&= (p_1 + p_2 - p_1p_2) + (1-p_1)(1-p_2)w_0 \\
&= p_1 + p_2 - p_1p_2 + q_1q_2w_0 \\
&= 1 - q_1q_2 + q_1q_2w_0 \\
&= 1 - q_1q_2(1-w_0)
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(D_1|W) &= \frac{P(D_1)P(W|D_1)}{P(W)} \\
&= \frac{p_1}{1 - q_1q_2(1-w_0)} \\

P(D_2|W) &= \frac{P(D_2)P(W|D_2)}{P(W)} \\
&= \frac{p_2}{1 - q_1q_2(1-w_0)} \\

P(D_1,D_2|W) &= \frac{P(D_1 \cap D_2)}{P(W)} \\
& = \frac{P(D_1)P(D_2)}{P(W)} \\
&= \frac{p_1p_2}{1 - q_1q_2(1-w_0)}
\end{align*}
$$

**(c)**

$P(D_1|W)P(D_2|W) = \frac{p_1p_2}{(1 - q_1q_2(1-w_0))^2}$，
$P(D_1,D_2|W)=\frac{p_1p_2}{1 - q_1q_2(1-w_0)}$。

- 当$w_0 = 1$时，$P(D_1|W)P(D_2|W) = P(D_1,D_2|W)$，$D_1$和$D_2$在给定$W$下条件独立；
- 当$w_0 < 1$时，$P(D_1|W)P(D_2|W) \neq P(D_1,D_2|W)$，$D_1$和$D_2$在给定$W$下不条件独立。

**(d)**

从直观上讲，如果出现了$W$，那么$D_1$和$D_2$至少有一个发生了。假设此时$D_1$发生了，那么$D_1$已经解释了$W$，因此$D_2$是否发生变得不重要了，换而言之，$D_1$的发生降低了$D_2$的概率，因此给定$W$，$D_1$和$D_2$不条件独立。

从公式上我们也可以看到：

$P(D_2|D_1,W)=P(D_2|D_1)=P(D_2)=p_2$,
$P(D_2|W)=\frac{p_2}{P(W)} > p_2$，证实了$D_1$的发生降低了$D_2$的概率。

## Problem 38

$$
\begin{align*}
& P(\text{spam}|W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c) \\
&= \frac{P(\text{spam})P(W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c|\text{spam})}
{P(W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c)} \\
&= \frac{P(\text{spam})P(W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c|\text{spam})}{P(\text{spam})P(W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c|\text{spam}) +
P(\text{spam}^c)P(W_1^c,...,W_{22}^c,W_{23},W_{24}^c,...,W_{63}^c,W_{64},W_{65},W_{66}^c,...,W_{100}^c|\text{spam}^c)} \\
&= \frac{p\prod_{i \in \{23,64,65\}}{p_i}\prod_{i \notin \{23,64,65\}}{(1-p_i)}}
   {p\prod_{i \in \{23,64,65\}}{p_i}\prod_{i \notin \{23,64,65\}}{(1-p_i)} +
   (1-p)\prod_{i \in \{23,64,65\}}{r_i}\prod_{i \notin \{23,64,65\}}{(1-r_i)}}
\end{align*}
$$

# Monty Hall

## Problem 39
**(a)**

设事件$C_i$表示车在第$i$扇门后面（$i \in [1, 7]$），由题设可知$P(C_i)=1/7$，
为方便讨论，假设我们选了第1扇门，根据对称性可知：

- 如果不换门，则我们选中车的概率为：$P(C_1)=\frac{1}{7}$。
- 此时Monty Hall打开了三扇有山羊的门，车在剩下三扇门中的概率为：
  $P(C_i \cup C_j \cup C_k)=P(C_1)P(C_i \cup C_j \cup C_k|C_1) + 
   P(C_1^c)P(C_i \cup C_j \cup C_k|C_1^c)=\frac{1}{7} \cdot 0 +
   \frac{6}{7} \cdot 1 = \frac{6}{7}$。
- 假设我们换门，那么选中车的概率为：$\frac{1}{3} \cdot \frac{6}{7} = \frac{2}{7} > \frac{1}{7}$。
- 因此应该换门。

**(b)**

不换门选中车的概率为$\frac{1}{n}$。

换门选中车的概率为:
$
\frac{1}{n-m-1} \cdot \frac{n-1}{n} = \frac{n-1}{n(n-m-1)}
$

而$\frac{(n-1)/(n-m-1)}{1/n} = \frac{n-1}{n-m-1} > 1$，因此换门始终是一个更好的策略。

## Problem 40
设事件$W$表示我们赢得了车，事件$C_i$表示车在第$i$扇门后面（$i=1,2,3$），事件$O_j$表示Monty Hall打开了第$j$扇门（$j=2,3$）。

**(a)**

$$
\begin{align*}
P(W) &= P(C_1)P(W|C_1) + P(C_2)P(W|C_2) + P(C_3)P(W|C_3) \\
&= \frac{1}{3} \cdot 0 + \frac{1}{3} \cdot 1 + \frac{1}{3} \cdot 1 \\
&= \frac{2}{3}
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(W|O_2) &= P(C_3|O_2) \\
&= \frac{P(C_3)P(O_2|C_3)}{P(O_2)} \\
&= \frac{P(C_3)P(O_2|C_3)}
   {P(C_1)P(O_2|C_1) + P(C_2)P(O_2|C_2) + P(C_3)P(O_2|C_3)} \\
&= \frac{1/3 \cdot 1}
   {1/3 \cdot p + 1/3 \cdot 0 + 1/3 \cdot 1} \\
&= \frac{1}{1+p}
\end{align*}
$$

**(c)**

$$
\begin{align*}
P(W|O_3) &= P(C_2|O_3) \\
&= \frac{P(C_2)P(O_3|C_2)}{P(O_3)} \\
&= \frac{P(C_2)P(O_3|C_2)}
   {P(C_1)P(O_3|C_1) + P(C_2)P(O_3|C_2) + P(C_3)P(O_3|C_3)} \\
&= \frac{1/3 \cdot 1}
   {1/3 \cdot (1-p) + 1/3 \cdot 1 + 1/3 \cdot 0} \\
&= \frac{1}{2-p}
\end{align*}
$$

## Problem 41
设事件$W$表示参赛者赢得汽车，事件$C_i$表示汽车在第$i$扇门后面（$i=1,2,3$），
事件$E$表示Monty Hall打开了第$2$扇门且门后是山羊，事件$H$表示Monty Hall掷硬币正面朝上。

$$
\begin{align*}
P(E|C_1) &= P(H|C_1)P(E|H,C_1) + P(H^c|C_1)P(E|H,C_1) \\
&= p \cdot \frac{1}{2} + (1-p) \cdot \frac{1}{2} \\
&= \frac{1}{2} \\

P(E|C_2) &= P(H|C_2)P(E|H,C_2) + P(H^c|C_2)P(E|H^c,C_2) \\
&= p \cdot 0 + (1-p) \cdot 0 \\
&= 0 \\

P(E|C_3) &= P(H|C_3)P(E|H,C_3) + P(H^c|C_3)P(E|H^c,C_3) \\
&= p \cdot 1 + (1-p) \cdot \frac{1}{2} \\
&= \frac{1+p}{2} \\

P(W) &= P(C_3|E) \\
&= \frac{P(C_3)P(E|C_3)}{P(E)} \\
&= \frac{P(C_3)P(E|C_3)}
   {P(C_1)P(E|C_1) + P(C_2)P(E|C_2) + P(C_3)P(E|C_3)} \\
&= \frac{1/3 \cdot (1+p)/2}{1/3 \cdot 1/2 + 1/3 \cdot 0 + 1/3 \cdot (1+p)2} \\
&= \frac{1+p}{2+p}
\end{align*}
$$

## Problem 42
设事件$W$表示参赛者赢得了汽车，事件$C_i$表示第$i$扇门后面汽车，事件
$O_i$表示Monty Hall打开了第$i$扇是山羊的门（$i=1,2,3$）。事件$N$表示
Monty Hall没有任何行动。

**(a)**

$$
\begin{align*}
P(W|C_1) &= P(O_2|C_1)P(W|O_2,C_1) + P(O_3|C_1)P(W|O_3,C_1) \\
&= \frac{1}{2} \cdot 0 + \frac{1}{2} \cdot 0 \\
&= 0 \\

P(W|C_2) &= P(O_3|C_2)P(W|O_3,C_2) + P(N|C_2)P(W|N,C_2) \\
&= p \cdot 1 + (1-p) \cdot 0 \\
&= p \\

P(W|C_3) &= P(O_2|C_3)P(W|O_2, C_3) + P(N|C_3)P(W|N,C_3) \\
&= p \cdot 1 + (1-p) \cdot 0 \\
&= p \\

P(W) &= P(C_1)P(W|C_1) + P(C_2)P(W|C_2) + P(C_3)P(W|C_3) \\
&= \frac{1}{3} \cdot 0 + \frac{1}{3} \cdot p + \frac{1}{3} \cdot p \\
&= \frac{2}{3}p
\end{align*}
$$

如果$p$等于0，意味着参赛者永远输。因为如果参赛者一开始选择的门后有汽车，Monty
Hall就会随机打开一个有山羊的门，而按照策略，参赛者会重选另一个有山羊的门；
如果参赛者一开始选择的门后是山羊，那么Monty Hall什么也不做，参赛者不会重选，
因此永远赢不了汽车。

如果$p$等于$1$，问题就变成了原始版本的Monty Hall，因此总是重选获胜的概率是$\frac{2}{3}$。

**(b)**

设事件$E$表示Monty Hall打开了第$2$扇门，揭示是山羊。

$$
\begin{align*}
P(E|C_1) &= \frac{1}{2} \\
P(E|C_2) &= 0 \\
P(E|C_3) &= p \\

P(W|E) &= P(C_3|E) \\
&= \frac{P(C_3)P(E|C_3)}{P(E)} \\
&= \frac{P(C_3)P(E|C_3)}{P(C_1)P(E|C_1) + P(C_2)P(E|C_2) + P(C_3)P(E|C_3)} \\
&= \frac{1/3 \cdot p}{1/3 \cdot 1/2 + 1/3 \cdot 0 + 1/3 \cdot p} \\
&= \frac{2p}{1 + 2p}
\end{align*}
$$

## Problem 43

设事件$C_i$表示第$i$扇门后面是汽车，事件$T_i$表示第$i$扇门后面是计算机，
事件$G_i$表示第$i$扇门后面是山羊，事件$O_i$表示Monty Hall打开了第$i$扇门
（$i=1,2,3$），事件$W$表示参赛者赢得了汽车。

**(a)**

根据对称性，假设参赛者一开始选择了第$1$扇门，Monty Hall打开了第$2$扇门。

$$
\begin{align*}
P(W|O_2,G_2) &= P(C_3|O_2,G_2) \\
&= \frac{P(C_3|G_2)P(O_2|C_3,G_2)}{P(O_2|G_2)} \\
&= \frac{\frac{1}{2} \cdot 1} {1} \\
&= \frac{1}{2}
\end{align*}
$$

因此参赛者应该重新选门，且赢得汽车的概率为$\frac{1}{2}$。

**(b)**

根据对称性，假设参赛者一开始选择了第$1$扇门，Monty Hall打开了第$2$扇门。

$$
\begin{align*}
P(W|O_2,T_2) &= P(C_3|O_2,T_2) \\
&= \frac{P(C_3|T_2)P(O_2|C_3,T_2)}{P(O_2|T_2)} \\
&= \frac{P(C_3|T_2)P(O_2|C_3,T_2)}
   {P(C_3|T_2)P(O_2|C_3,T_2) + P(G_3|T_2)P(O_2|G_3,T_2)} \\
&= \frac{\frac{1}{2} \cdot p}{\frac{1}{2} + \cdot p + \frac{1}{2} \cdot q} \\
&= \frac{p}{p + q} \\
&= \frac{p}{p + 1-p} \\
&= p
\end{align*}
$$

因此，如果$p > \frac{1}{3}$，则参赛者应该重新选门，且赢得汽车的概率为$p$。

## Problem 44
设事件$C_i$表示第$i$扇门后面是汽车，事件$G_i$表示第$i$扇门后面氏山羊，
事件$O_i$表示Monty Hall打开了第$i$扇门（$i=1,2,3$）。

**(a)**

$$
\begin{align*}
P(C_3|O_2, G_2) &= \frac{P(C_3|G_2)P(O_2|C_3,G_2)}{P(O_2|G_2)} \\
&= \frac{P(C_3|G_2)P(O_2|C_3,G_2)}
   {P(G_1|G_2)P(O_2|G_1,G_2) + P(G_3|G_2)P(O_2|G_3,G_2)} \\
&= \frac{\frac{p_3}{p_1+p_3} \cdot \frac{1}{2}}
   {\frac{p_3}{p_1+p_3} \cdot \frac{1}{2} + \frac{p_1}{p_1+p_3} \cdot 1} \\
&= \frac{p_3}{2p_1 + p_3}
\end{align*}
$$

而$P(C_1|O_2,G_2) = 1 - P(C_3|O_2,G_2) = \frac{2p_1}{2p_1+p_3}$，
因此如果$p_1 > \frac{p_3}{2}$，则参赛者应该重新选择第$1$扇门。

**(b)**

$$
\begin{align*}
P(C_3|O_2,G_2) &= \frac{P(C_3|G_2)P(O_2|C_3,G_2)}{P(O_2|G_2)} \\
&= \frac{P(C_3|G_2)P(O_2|C_3,G_2)}
   {P(G_1|G_2)P(O_2|G_1,G_2) + P(G_3|G_2)P(O_2|G_3,G_2)} \\
&= \frac{\frac{p_3}{p_1+p_3} \cdot \frac{1}{2}}
   {\frac{p_3}{p_1+p_3} \cdot \frac{1}{2} + \frac{p_1}{p_1+p_3} \cdot \frac{1}{2}} \\
&= \frac{p_3}{p_1+p_3}
\end{align*}
$$

而$P(C_1|O_2,G_2) = 1 - P(C_3|O_2,G_2) = \frac{p_1}{p_1+p_3}$，
由题设可知$p_1 < p_3$，因此参赛者不应该重新选择门。

**(c)**

$$
\begin{align*}
P(C_1|O_2, G_2) &= \frac{P(C_1|G_2)P(O_2|C_1,G_2)}{P(O_2|G_2)} \\
&= \frac{P(C_1|G_2)P(O_2|C_1,G_2)}
   {P(G_1|G_2)P(O_2|G_1,G_2) + P(G_3|G_2)P(O_2|G_3,G_2)} \\
&= \frac{\frac{p_1}{p_1+p_3} \cdot \frac{1}{2}}
   {\frac{p_3}{p_1+p_3} \cdot 1 + \frac{p_1}{p_1+p_3} \cdot \frac{1}{2}} \\
&= \frac{p_1}{p_1 + 2p_3}
\end{align*}
$$

而$P(C_3|O_2,G_2) = 1 - P(C_1|O_2,G_2) = \frac{2p_3}{2p_1+p_3}$，
始终大于$P(C_1|O_2,G_2)$，因此参赛者应该重新选择门$3$。

**(d)**

$$
\begin{align*}
P(C_1|O_2, G_2) &= \frac{P(C_1|G_2)P(O_2|C_1,G_2)}{P(O_2|G_2)} \\
&= \frac{P(C_1|G_2)P(O_2|C_1,G_2)}
   {P(G_1|G_2)P(O_2|G_1,G_2) + P(G_3|G_2)P(O_2|G_3,G_2)} \\
&= \frac{\frac{p_1}{p_1+p_3} \cdot \frac{1}{2}}
   {\frac{p_3}{p_1+p_3} \cdot \frac{1}{2} + \frac{p_1}{p_1+p_3} \cdot \frac{1}{2}} \\
&= \frac{p_1}{p_1 + p_3}
\end{align*}
$$

而$P(C_3|O_2,G_2) = 1 - P(C_3|O_2,G_2) = \frac{p_3}{p_1+p_3}$，
由题设可知$p_3 > p_1$，因此参赛者应该重新选择门$3$。

## Problem 45
设事件$C_i$表示第$i$扇门后面是汽车，则事件$C_i^c$表示第$i$扇门后是山羊，
事件$O_i$表示Monty Hall打开了第$i$扇门（$i=1,2,3$），事件$W$表示参赛者赢得了汽车。

**(a)**

$$
\begin{align*}
P(W) &= P(C_2,C_3)P(W|C_2,C_3) +
        P(C_2,C_3^c)P(W|C_2,C_3^c) +
        P(C_2^c,C_3)P(W|C_2^c,C_3) +
        P(C_2^c,C_3^c)P(W|C_2^c,C_3^c) \\
&= p^2 \cdot 1 + pq \cdot 1 + pq \cdot 1 + q^2 \cdot 0 \\
&= p^2 + 2pq \\
&= 2p - p^2
\end{align*}
$$

**(b)**

$$
\begin{align*}
P(W|O_2,C_2^c) &= P(C_3|O_2,C_2^c) \\
&= \frac{P(C_3|C_2^c)P(O_2|C_3,C_2^c)}{P(O_2|C_2^c)} \\
&= \frac{P(C_3|C_2^c)P(O_2|C_3,C_2^c)}
   {P(C_3|C_2^c)P(O_2|C_3,C_2^c) + P(C_3^c|C_2^c)P(O_2|C_3^c,C_2^c)} \\
&= \frac{p \cdot 1}{p \cdot 1 + q \cdot \frac{1}{2}} \\
&= \frac{2p}{2p + q} \\
&= \frac{2p}{2p + 1 -p} \\
&= \frac{2p}{1+p}
\end{align*}
$$

## Problem 46
设事件$C_i,B_i,A_i,G_i,L_i,I_i$分别表示第$i$扇门后面是汽车、书籍、苹果、
山羊、最不受欢迎奖品和比较受欢迎奖品，事件$O_i$表示Monty Hall打开了第$i$扇门，
事件$D_i$表示参赛者重选了第$i$扇门（$i \in [1,4]$），事件$W$表示参赛者赢得了汽车。

**(a)**

根据对称性原理可知：$P(C_i) = \frac{1}{4}$，$P(W|C_2)=P(W|C_3)=P(W|C_4)$，
$P(O_3|C_2) = P(O_4|C_2)$。

$$
\begin{align*}
P(O_3|C_2) &= P(L_3|C_2)P(O_3|L_3,C_2) + P(I_3|C_2) + P(O_3|I_3,C_2) \\
&= \frac{1}{2}p + \frac{1}{2}(1-p) \\
&= \frac{1}{2} \\

P(W|C_2) &= P(D_2|C_2) \\
&= P(O_3|C_2)P(D_2|O_3,C_2) + P(O_4|C_2)P(D_2|O_4,C_2) \\
&= \frac{1}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot {1}{2} \\
&= \frac{1}{2}

\\
P(W) &= P(C_1)P(W|C_1) + P(C_2)P(W|C_2) + P(C_3)P(W|C_3) + P(C_4)P(W|C_4) \\xs
&= \frac{1}{4} \cdot 0 + 3 \cdot \frac{1}{4} \cdot \frac{1}{2} \\
&= \frac{3}{8}
\end{align*}
$$

**(b)**

设事件$R$表示Monty Hall打开一扇门，门后是苹果。

$$
\begin{align*}
P(R)&=P(C_1)P(R|C_1)+P(B_1)P(R|B_1)+P(A_1)P(R|A_1)+P(G_1)P(R|G_1) \\
&= \frac{1}{4} \cdot (1-p) + \frac{1}{4} \cdot (1-p) +
   \frac{1}{4} \cdot 0 + \frac{1}{4} \cdot p \\
&= \frac{2-p}{4}
\end{align*}
$$

**(c)**

$$
\begin{align*}
P(W|R) &= \frac{P(W \cap R)}{P(R)} \\
&= \frac{P(B_1)P(W \cap R|B_1) + P(G_1)P(W \cap R|G_1)}{P(R)} \\
&= \frac{\frac{1}{4} \cdot \frac{1}{2} \cdot (1-p) +
         \frac{1}{4} \cdot \frac{1}{2} \cdot p}
   {\frac{2-p}{4}} \\
&= \frac{\frac{1}{8}}{\frac{2-p}{4}} \\
&= \frac{1}{4-2p}
\end{align*}
$$


## Problem 47
设事件$W$表示参赛者赢得了汽车，事件$A$表示第$1$扇门里是汽车，事件$B$表示参赛者第一次更换的新门后面是汽车（stay-switch和switch-stay），事件$C$表示参赛者第二次更换的新门后面是汽车（switch-switch）。

**(a)**

参赛者选择stay-stay策略，赢得汽车的概率为：

$P(W) = \frac{1}{4}$。

**(b)**

参赛者选择stay-switch策略，赢得汽车的概率为：

$$
\begin{align*}
P(W) &= P(A)P(W|A) + P(A^c)P(W|A^c) \\
&= P(A)(P(B|A)P(W|B,A) + P(B^c|A)P(W|B^c,A)) +
   P(A^c)(P(B|A^c)P(W|B,A^c) + P(B^c|A^c)P(W|B^c,A^c)) \\
&= \frac{1}{4}(0 \cdot 1 + 1 \cdot 0) + 
   \frac{3}{4}(1 \cdot 1 + 0 \cdot 0) \\
&= 0 + \frac{3}{4}
&= \frac{3}{4}
\end{align*}
$$

**(c)**

参赛者选择switch-stay策略，赢得汽车的概率为：

$$
\begin{align*}
P(W) &= P(A)P(W|A) + P(A^c)P(W|A^c) \\
&= P(A)(P(B|A)P(W|B,A) + P(B^c|A)P(W|B^c,A)) +
   P(A^c)(P(B|A^c)P(W|B,A^c) + P(B^c|A^c)P(W|B^c,A^c)) \\
&= \frac{1}{4}(0 \cdot 1 + 1 \cdot 0) + 
   \frac{3}{4}(\frac{1}{2} \cdot 1 + \frac{1}{2} \cdot 0) \\
&= 0 + \frac{3}{8}
&= \frac{3}{8}
\end{align*}
$$

**(d)**

参赛者选择switch-switch策略，赢得汽车的概率为：

$$
\begin{align*}
P(W) &= P(A)P(W|A) + P(A^c)P(W|A^c) \\
&= P(A)(B^c|A)(P(C|B^c,A)P(W|C,B^c,A) +  \\
&\quad           P(C^c|B^c,A)P(W|C^c,B^c,A)) + \\
&\quad P(A^c)(P(B|A^c)P(C^c|B,A^c)P(W|C^c,B,A^c) + \\
&\quad        P(B^c|A^c)P(C|B^c,A^c)P(W|C,B^c,A^c)) \\
&= \frac{1}{4}(1 \cdot 1 + 0 \cdot 0) +
   \frac{3}{4}(\frac{1}{2} \cdot 0 \cdot 0 + \frac{1}{2} \cdot 1 \cdot 1) \\
&= \frac{1}{4} + \frac{3}{8} \\
&= \frac{5}{8}
\end{align*}
$$

**(e)**

综上，stay-switch是最佳策略。

# First-step analysis and gambler's ruin

# Simpson's paradox

# Mixed practice

