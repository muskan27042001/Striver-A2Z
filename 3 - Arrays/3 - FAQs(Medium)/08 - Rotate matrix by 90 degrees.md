# 🟡 Rotate matrix by 90 degrees

### Brute
```cpp
void rotateMatrix(vector<vector<int>>& matrix) {
  int n = matrix.size();
  vector<vector<int>> ans(n, vector<int>(n));
  for(int i=0;i<n;i++){
    for(int j=0;j<n;j++){
      ans[j][n-1-i] = matrix[i][j];
    }
  }
  for(int i=0;i<n;i++){
    for(int j=0;j<n;j++){
      matrix[i][j] = ans[i][j];
    }
  }
}
```
```
TC = O(N^N)
SC = O(N^N)
```

---

### Optimal
```cpp
void rotateMatrix(vector<vector<int>>& matrix) {
  int n = matrix.size();
  for(int i=0;i<n;i++){
    for (int j=i+1;j<n;j++){
      swap(matrix[i][j], matrix[j][i]);
    }
  }
  for(int i=0;i<n;i++){
    reverse(matrix[i].begin(), matrix[i].end());
  }
}
```
```
TC = O(N^N)
SC = O(1)
```
```
1  2  3  4                      1  5  9  13                            13  9   5  1  
5  6  7  8      Transpose       2  6  10 14    Reverse every row       14  10  6  2 
9  10 11 12    ------------->   3  7  11 15    ------------------>     15  11  7  3
13 14 15 16                     4  8  12 16                            16  12  8  4

Transpose = Row becomes col and col becomes row

[0][1] -> [1][0]        0 -> (1 to 3
[0][2] -> [2][0]
[0][3] -> [3][0]
[1][2] -> [2][1]        1 -> (2 to 3)
[1][3] -> [3][1]
[2][3] -> [3][2]        2 -> (3)
                        i -> (i+1 to n-1)
```
