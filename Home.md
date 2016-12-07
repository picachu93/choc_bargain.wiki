Welcome to the choc_bargain wiki!

# The Problem

**Input :** The sequence `p(1),p(2), ... , p(N)` of predicted prices of chocolate for each of `N` remaining days for Christmas and given `K` the maximum number of transactions.

**Output :** The maximum profit `Max{Sum{i = 1 to M}{p(s_i) - p(b_i)}}` for an optimum number `M` of transactions.

**Constraints :** Scoutz can commit up to `K` transactions (so M in [0,K]) and times of transactions are in increasing order `1 < b_1 < s_1 < b_2 < ... < b_M < s_M < N` 