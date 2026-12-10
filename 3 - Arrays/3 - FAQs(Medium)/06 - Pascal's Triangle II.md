# 🟡 Pascal's Triangle II

```cpp
vector<int> pascalTriangleII(int r) {
  vector<int> ans;
  int res = 1;
  ans.push_back(res);
  for(int i=1;i<r;i++){
    res = res * (r-i);
    res = res / i;
    ans.push_back(res);
  }
  return ans;
}
```
```
TC = O(N)
SC = O(1)
```
