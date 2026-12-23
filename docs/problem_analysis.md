# Problem formulation

Given an oriented tree with n vertices, minimize the number of edge reversals such that every directed path contains at most k edges. Constraints: 2 <= n <= 400000, 1 <= k < n, sum of n <= 400000, up to 10000 test cases. Each input pair u v denotes u -> v.

A feasible orientation exists by orienting every edge from one bipartition to the other. A level assignment in [0,k] that strictly increases along directed edges is equivalent to the path-length bound: use longest incoming path lengths for the converse.

Source: Codeforces, G. Reversing Tree Edges (Round 1142 Div. 1, as identified during the study session). Exact submission URL pending verification.
