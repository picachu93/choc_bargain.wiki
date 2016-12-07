Welcome to the choc_bargain wiki!

# The Problem

**Input :** The sequence `p(1),p(2), ... , p(N)` of predicted prices of chocolate for each of `N` remaining days for Christmas and given `K` the maximum number of transactions.

**Output :** The maximum profit `Max{Sum{i = 1 to M}{p(s_i) - p(b_i)}}` for an optimum number `M` of transactions.

**Constraint :** Scoutz can commit up to `K` transactions (so M in [0,K]) and times of transactions are in increasing order `1 < b_1 < s_1 < b_2 < ... < b_M < s_M < N` 

#The Data

##Description

**Input :** From the first line of `stdin` we read `N = # days` and `K = # transactions`.In the next line there would be `N` integers seperated by a space representing the sequence `p(1),p(2), ... , p(N)`.

**Output :** Print to `stdout` an integer `P` the maximum profit.

**Data Constraints :** 

* `1 < N < 10^5`
* `1 < K < 10^3`
* `1 < p(i) < 10^4`

# The Algorithm

## Find the optimal substructure



