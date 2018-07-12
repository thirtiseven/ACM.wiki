### E

tarjan缩点 然后连不是根的联通分量的入度为0的点
需要一个tarjan板子

```c++
#include<stdio.h>
#include<stack>
#include<vector>
#include<string.h>
#include<algorithm>
using namespace std;
stack<int>s;
vector<int>G[20005];
int pre[20005],lowlink[20005],sccno[20005],dfs_clock,scc_cnt;
int into[20005],outo[20005];
void dfs(int u){
	pre[u]=lowlink[u]=++dfs_clock;
	s.push(u);
	for (int i=0;i<G[u].size();i++){
		int v=G[u][i];
		if (!pre[v]){
			dfs(v);
			lowlink[u]=min(lowlink[u],lowlink[v]);
		}
		else if (!sccno[v])
			lowlink[u]=min(lowlink[u],pre[v]);
	}
	if (lowlink[u]==pre[u]){
		scc_cnt++;
		while (1){
			int v=s.top(); s.pop();
			sccno[v]=scc_cnt;
			if (v==u) break;
		}
	}
}
int main()
{
	int n,m,i,j,u,v,k1,k2,ss;
	scanf("%d%d%d",&n,&m,&ss);
		while (!s.empty()) s.pop();
		for (i=1;i<=n;i++) G[i].clear();
		for (i=1;i<=m;i++){
			scanf("%d%d",&u,&v);
			G[u].push_back(v);
		}
		dfs_clock=scc_cnt=0;
		memset(sccno,0,sizeof(sccno));
		memset(pre,0,sizeof(pre));
		for (i=1;i<=n;i++)
			if (!pre[i]) dfs(i);
		memset(into,0,sizeof(into));
		memset(outo,0,sizeof(outo));
		for (i=1;i<=n;i++)
			for (j=0;j<G[i].size();j++)
				if (sccno[i]!=sccno[G[i][j]]){
					into[sccno[G[i][j]]]++;
					outo[sccno[i]]++;
				}
		k1=k2=0;
		for (i=1;i<=scc_cnt;i++){
			if (into[i]==0 && i != sccno[ss]) k1++;
		}
		if (scc_cnt==1) printf("0\n");
		else printf("%d\n",k1);
	return 0;
}
```

### F

DP
不想调了啊啊啊啊啊啊 我对着自己的代码，调到和标程完全一样才过 我也不知道怎么了 痛苦啊

```c++
#include <iostream>
#include <cstring>
#include <algorithm>
 
int A[100005],B[100005];
int f[505][5050];
int H[15],n,k,x,i,j;

void inc(int &a,int b){if(a<b)a=b;}

int main(int argc, char *argv[]) {
	std::cin>>n>>k;
	for(i=n*k;i--;++A[x])std::cin>>x;
	for(i=n;i--;++B[x])std::cin>>x;
	for(i=1;i<=k;)std::cin>>H[i++];

	memset(f,-1,sizeof(f));
	f[0][0]=0;
	for(i=0;i<=500;++i)
		for(j=0;j<=5000;++j)
			if(~f[i][j])
				for(x=0;x<=k;++x)
					inc(f[i+1][j+x],f[i][j]+H[x]);
	for(i=0;i<=500;++i)
		for(j=0;j<=5000;++j)
			inc(f[i][j+1],f[i][j]);
	for(i=x=0;i<100005;++i)
		x+=f[B[i]][A[i]];
	return std::cout<<x,0;
}
```