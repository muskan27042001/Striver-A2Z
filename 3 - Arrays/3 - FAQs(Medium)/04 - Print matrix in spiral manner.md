# 🟡 Print matrix in spiral manner

### Optimal
```cpp
vector<int> spiralOrder(vector<vector<int>>& matrix) {
  int n = matrix.size();
  int m = matrix[0].size();
  int left = 0;
  int right = m-1;
  int top = 0;
  int bottom = n-1;
  vector<int> ans;
  while(left<=right && top<=bottom){
    for(int i=left;i<=right;i++){
      ans.push_back(matrix[top][i]);
    }
    top++;
    for(int i=top;i<=bottom;i++){
      ans.push_back(matrix[i][right]);
    }
    right--;
    if(top<=bottom){
      for(int i=right;i>=left;i--){
        ans.push_back(matrix[bottom][i]);
      }
      bottom--;
    }
    if(left<=right){
      for(int i=bottom;i>=top;i--){
        ans.push_back(matrix[i][left]);
      }
      left++;
    }
  }
  return ans;
}
```
```
TC = O(N*M)
SC = O(1)
```
```
 t,l           r
  1  →  2  →  3  
              ↓
  4  →  5  →  6
  ↑           ↓
  7  ←  8  ←  9
 b

ans = 1  2  3  6  9  8  7  4  5
```
