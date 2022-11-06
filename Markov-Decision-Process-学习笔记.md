# 1. 马尔可夫链(过程) Markov Chain(Process)

1. 状态空间：任意时刻状态 $S_{t}$ 都属于状态空间集合 $S$。
2. 随机过程：从一个状态到另一个状态状态转移概率记为 $P(S_{t+1}|S_{t})$
2. 无记忆性：下一个状态的概率分布**只与当前状态有关**，与之前状态无关。表示为 $P(S_{t+1}|S_{t}, S_{t-1}, \dots S_{1}) = P(S_{t+1}|S_{t})$

比如某股票的状态转移概率如下：

```mermaid
graph LR;
    上涨 --0.3--> 上涨;
    上涨 --0.4--> 横盘;
    上涨 --0.3--> 下跌;
    横盘 --0.6--> 横盘;
    横盘 --0.2--> 上涨;
    横盘 --0.2--> 下跌;
    下跌 --0.5--> 下跌;
    下跌 --0.4--> 横盘;
    下跌 --0.1--> 上涨;
```


# 2. 马尔可夫奖励过程 Markov Reward Process

在马尔可夫链的基础上，每次状态转移附带奖励 $R_{t} \in R$， $S_{t} \overset{R_{t}}{\rightarrow}  S_{t+1}$

```mermaid
graph LR;
    S1 -- +0.8 --> S2;
    S2 -- -1.0 --> S3;
    S3 -- +0.7 --> S4;
    S4 -- +0.5 --> S5;
```
在现实世界中，奖励一般具有滞后性。

# 3. 马尔可夫决策过程 Markov Decision Process

在马尔可夫奖励过程的基础上，引入动作 $A_{t} \in A$。给定状态 $S_{t}$ , 执行动作 $A_{t}$ 进入新的状态 $S_{t+1}$。

$$ S_{1}  \xrightarrow[R_{1}]{A_{1}}  S_{2} \xrightarrow[R_{2}]{A_{2}} S_{3} \dots \to  S_{t} \xrightarrow[R_{t}]{A_{t}}  S_{t+1}   $$

# 4. 动态特性

在状态 $s$ 下执行动作 $s$ 然后进入到状态 $s'$ 并获得奖励 $r$ 的联合条件概率表述为：

$$ P(s',r|s,a)\doteq P_{r} \\left\\{ S_{t+1}=s', R_{t+1}=r | S_{t}=s, A_{t}=a \\right\\}  $$

状态转移函数：

$$ P(s'|s,a) = \sum_{r \in R} P(s',r|s,a) $$

# 4. 策略

策略定义为某一状态 $s$ 下采取动作 $a$ 的概率， $\pi(a|s) = Pr\\left\\{ A_{t}=a | S_{t}=s \\right\\}$ 。

如下图所示，在 $s$ 状态下有3种可选的动作分别为 $a1, a2, a3$, 它们的概率分别为 $0.2, 0.3, 0.5$ 。

```mermaid
graph TD;
    s -- 0.2 --> a1((a1));
    s -- 0.3 --> a2((a2));
    s -- 0.5 --> a3((a3));
    style a1 fill:#f9f;
    style a2 fill:#f9f;
    style a3 fill:#f9f;
```

# 5. 回报

定义回报为所有奖励的累积，其中 $\gamma$ 为折扣系数。

$$G_{t} = R_{t+1} + \gamma R_{t+2} + \gamma^{2} R_{t+3} + \dots + \gamma^{T-1} R_{T} = \sum_{i=0}^{\infty } \gamma^{i} R_{t+i+1}$$


# 6. 价值函数

* 状态价值函数： $V_{\pi}(s) \doteq E_{\pi}[G_{t}|S_{t}=s]$  在状态 $s$ 下使用 $\pi$ 策略的价值为所有动作回报的期望。 
* 动作价值函数： $q_{\pi}(s,a) \doteq  E_{\pi}[G_{t}|S_{t}=s, A_{t}=a]$  在状态 $s$ 下动作 $a$ 回报的期望。 

```mermaid
graph TD;
    s --> a1((a1));
    s --> a2((a2));
    s --> a3((a3));
    style a1 fill:#f9f;
    style a2 fill:#f9f;
    style a3 fill:#f9f;
    a1 -- G1 --> s1;
    a1 -- G2 --> s2;
    a1 -- G3 --> s3;
    a2 -- G4 --> s4;
    a2 -- G5 --> s5;
    a2 -- G6 --> s6;
    a3 -- G7 --> s7;
    a3 -- G8 --> s8;
    a3 -- G9 --> s9;
```

# 7. Bellman期望方程
关于， $v_{\pi}(s)$ 与 $q_{\pi}(a|s)$ 有如下关系：

* $v_{\pi}(s) = \sum_{a \in A} \pi(a|s)* q_{\pi}(s, a)$  
* $q_{\pi}(s, a) = \sum_{s',r} P(s',r|s,a)[r + \gamma v_{\pi}(s')]$  

可得：
* $v_{\pi}(s) = \sum_{a \in A} [\pi(a|s)* \sum_{r, s'} P(s',r|s,a)[r + \gamma v_{\pi}(s')] ]$
* $q_{\pi}(s, a) = \sum_{r, s'} P(s',r|s,a)[r + \gamma \sum_{a'} \pi(a'|s')* q_{\pi}(s', a') ]$


# 8. Bellman优化方程

* $v_{\star}(s) = \max_{a} \sum_{s',r} P(s',r|s,a)[r+\gamma v_{\star}(s')]$ 
* $q_{\star}(s, a) = \sum_{s',r} P(s',r|s,a)[r + \gamma \max_{a'} q_{\star}(s', a') ]$