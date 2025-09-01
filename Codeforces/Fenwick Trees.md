for calculating running sums in logn time and updateing in logn complexity
```cpp
std::function<void(ll,ll)> update = [&](ll x,ll delta) {
    for(;x<=n;x+=x&-x) {
        BIT[x]+=delta;
    }
};
std::function<ll(ll)> query = [&](ll x) {
    ll sum=0.0;
    for (;x>0;x-=x&-x) {
        sum+=BIT[x];
    }
    return sum;
};
```