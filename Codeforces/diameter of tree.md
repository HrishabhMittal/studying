## Double dfs
```cpp
std::vector<std::vector<ll>> adj(n); // adjacency matrix
ll max=0;
ll node=0;
std::function<void(ll,ll,ll)> dfs = [&](ll cur,ll paren,ll d) {
    if (d>max) {
        max=d,node=cur;
    }
    for (auto i:adj[cur]) {
        if (i!=paren) dfs(i,cur,d+1);
    }
};
dfs(0,-1,0);
max=0;
ll prev=node;
dfs(prev,-1,0);
// prev and node are now the endpoints of diameters
```
