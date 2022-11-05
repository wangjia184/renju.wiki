# 1. 马尔可夫链 Markov Chain

1） 表示状态空间中，从一个状态到另一个状态转换的随机过程

2）无记忆性：下一个状态的概率分布只能由当前状态决定，与前面的状态无关。数学表示为P(xt+1|xt，xt-1, ..., x0)=P(xt+1|xt)
状态空间 S 

```mermaid
graph TD;
    Rainy--0.2-->Rainy;
    Rainy--0.1-->Sunny;
    Sunny --> Sunny;
    Sunny --> Rainy;
    Sunny --> Snowy;
    Snowy --> Sunny;
    Snowy --> Rainy;
```