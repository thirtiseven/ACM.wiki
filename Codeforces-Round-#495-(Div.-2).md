[http://codeforces.com/contest/1004](题目链接)

补题：
### D
容易看出在没有限制的情况下数字i出现的个数是4i，所以可以取最小的出现个数不是4i的数为最小值，出现的最大的数字肯定在角上，所以取遍n和m就可以通过最远点和x算出y, 算出来之后验证即可。
代码：
```c++
#include <iostream>
#include <cstring>
#include <algorithm>

const int maxn = 1e6+8;

int cor[maxn], now[maxn], tem[maxn];
int t, maxx = 0, x;
int minn = 0;

void check(int n, int m, int x, int y) {
	if (x>n || y>m) return;
	memset(tem, 0, sizeof(tem));
	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= m; j++) {
			tem[std::abs(i-x)+std::abs(j-y)]++;
		}
	}
	for (int i = 0; i <= maxx; i++) {
		if (tem[i] != now[i]) return;
	}
	std::cout << n << " " << m << '\n' << x << " " << y;
	exit(0);
}

int main(int argc, char *argv[]) {  
	memset(now, 0, sizeof(now));
	std::cin >> t;
	for (int i = 0; i < t; i++) {
		std::cin >> x;
		maxx = std::max(maxx, x);
		now[x]++;
	}
	if (t == 1 && x == 0) {
		std::cout << "1 1\n1 1";
		exit(0);
	}
	for (int i = 1; i <= maxx; i++) {
		if (i*4 > now[i]) {
			minn = i;
			break;
		}
	}
	for (int i = 1; i <= t; i++) {
		if (i*(t/i)==t) {
			check(i, t/i, minn, i+t/i-maxx-minn);
		}
	}
	std::cout << "-1\n";
}
```

### E
给一棵树，有一段路径它到叶子节点的最大长度最小，求这个长度。
参考了别人的代码...
维护一个最外围叶子的权值和叶子编号的set，每次删除最小的叶子，插入连接它的节点+最小叶子权值，更新答案。
代码：
```c++
#include <iostream>
#include <set>
#include <algorithm>

#define pii	std::pair<int,int>
#define mp	std::make_pair

const int maxn = 1e5+7;

int main(int argc, char *argv[]) { 
	std::ios::sync_with_stdio(false);
	std::cin.tie(0);
	int n, k;
	std::set<pii> t[maxn], s;
	std::cin >> n >> k;
	int u,v,w;
	int ans = 0;
	for (int i = 0; i < n-1; i++) {
		std::cin >> u >> v >> w;
		t[u].insert(mp(v, w));
		t[v].insert(mp(u, w));
	}
	for (int i = 1; i <= n; i++) {
		if (t[i].size() == 1) {
			s.insert(mp((*t[i].begin()).second, i));
		}
	}
	while (n>k && s.size()>2) {
		auto i = *s.begin();
		s.erase(i);
		int cur = i.second;
		ans = i.first;
		n--;
		int nxt = (*t[cur].begin()).first;
		t[nxt].erase(t[nxt].lower_bound(mp(cur, 0)));
		if (t[nxt].size() == 1) {
			s.insert(mp((*t[nxt].begin()).second+ans, nxt));
		}
	}
	std::cout << ans << std::endl;
}
```

### F
TODO
题意是单点修改区间查询OR和大于常数x的区间个数
题解还没出 过段时间补题