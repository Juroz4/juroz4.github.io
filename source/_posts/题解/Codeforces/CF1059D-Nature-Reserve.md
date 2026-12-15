---
title: CF1059D Nature Reserve 题解
date: 2026-12-15 12:00:00
categories:
  - - 题解
    - Codeforces
tags:
  - 三分
  - 计算几何
  - 凸函数
  - Codeforces
---

[题目链接](https://codeforces.com/problemset/problem/1059/D)

## 题意简述

求一个与 $x$ 轴相切、覆盖所有给定点的圆的最小半径；无解输出 $-1$。

## 思路

同时存在 $y_i>0$ 和 $y_i<0$ 的点就无解。全在下方时把 $y_i$ 全部取反，答案不变，所以只需考虑 $y_i>0$。

设圆心为 $(X,R)$，相切意味着半径就是 $R$。点 $(x_i,y_i)$ 在圆内当且仅当

$$(x_i-X)^2+(y_i-R)^2\le R^2 \iff R\ge \frac{(x_i-X)^2+y_i^2}{2y_i}.$$

于是固定 $X$ 时有

$$f(X)=\max_{1\le i\le n}\frac{(X-x_i)^2+y_i^2}{2y_i}.$$

每个 $g_i(X)=\frac{(X-x_i)^2+y_i^2}{2y_i}$ 是开口向上的二次函数。凸函数逐点取最大值仍凸（$\max_i(\lambda a_i+(1-\lambda)b_i)\le\lambda\max_i a_i+(1-\lambda)\max_i b_i$），所以 $f$ 也是凸函数，直接三分 $X$。三分区间取 $[\min x_i,\max x_i]$：在区间左边所有 $g_i$ 都在下降，右边都在上升，最优点不会跑出去。

细节：点全在下方时，式中分子非负、分母为负，算出来是负数，取 `fabsl` 等价于把点翻上去；题目保证 $y_i\ne 0$；答案最大到 $10^{12}$ 量级，用 `long double`。

## 复杂度

每次计算 $f(X)$ 是 $O(n)$，三分约 $80$ 轮，时间复杂度 $O(n\log(R/\varepsilon))$，空间复杂度 $O(n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define ll long long
//#define int long long
#define ld long double
#define rep(i,a,b) for(ll i=a;i<=b;i++)
#define dow(i,a,b) for(ll i=a;i>=b;i--)
#define i128 __int128
#define fi first
#define se second
#define INF 1e18
#define MOD 998244353
#define eps 1e-8;
const int N=1e6+10;
const int M=1e6+10;
//ld dis(ld x1,ld y1,ld x2,ld y2){
//    return sqrt((x1-x2)*(x1-x2)+(y1-y2)*(y1-y2));
//}
struct Point{
    ll x,y;
};
ld sq2(ld x){
    return x*x;
}
void solve(){
    ll n;
    cin>>n;
    vector<Point>p(n+1);
    ld lx=INF,rx=-INF;
    bool fpos=false;
    bool fsub=false;
    rep(i,1,n){
        cin>>p[i].x>>p[i].y;
        lx=min(lx,(ld)p[i].x);
        rx=max(rx,(ld)p[i].x);
        if(p[i].y>0)fpos=true;
        if(p[i].y<0)fsub=true;
    }
    if(fpos&&fsub){
        cout<<-1<<endl;
        return;
    }
    ld E=1e-8;
    auto getr=[&](ld mid)->ld{
        ld res=0;
        rep(i,1,n){
            ld r=(sq2(p[i].x)+sq2(p[i].y)+sq2(mid)-2.0*mid*p[i].x)/(2.0*p[i].y);
            res=max(res,fabsl(r));
        }
        return res;
    };
    while(rx-lx>E){
//        ld mid=(lx+rx)/(2.0);
        ld m1=lx+(rx-lx)/(3.0);
        ld m2=rx-(rx-lx)/(3.0);
        if(getr(m1)<getr(m2)){
            rx=m2;
        }
        else{
            lx=m1;
        }
    }
    cout<<fixed<<setprecision(20);
    cout<<getr(lx);
    
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
//    init();
    ll t=1;
//    cin>>t;
    while(t--){
        solve();
    }
    return 0;
}
/*



*/
```

## 难度

约 CF 1900，核心就是相切那一步转化。
