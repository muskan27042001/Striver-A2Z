# 🟡 Set matrix zeros

### Brute
```cpp
void setMatrixZeros(vector<vector<int>>& matrix){
  for(int i=0;i<n;i++){
    for(int j=0;j<m;j++){
      if(arr[i][j] == 0){
        markRow(i);
        markCol(i);
      }
    }
  }
  for(int i=0;i<n;i++){
    for(int j=0;j<m;j++){
      if(arr[i][j] == -1){
        arr[i][j] = 0;
      }
    }
  }  
}

void markRow(int i){
  for(int j=0;j<m;j++){
    if(arr[i][j] != 0){
      arr[i][j] = -1;
    }
  }
}

void markCol(int i){
  for(int i=0;i<n;i++){
    if(arr[i][j] != 0){
      arr[i][j] = -1;
    }
  }
}
```
```
TC = O(N*M) + O(N) + O(M) + O(N*M) 
SC = O(1)
```

---

### Better
```cpp
void setMatrixZeros(vector<vector<int>>& matrix){
  int row[n] = {0};
  int col[m] = {0};
  for(int i=0;i<n;i++){
    for(int j=0;j<m;j++){
      if(arr[i][j] == 0){
        row[i] = 1;
        col[j] = 1;
      }
    }
  }
  for(int i=0;i<n;i++){
    for(int j=0;j<m;j++){
      if(row[i] || col[j]){
        arr[i][j] = 0;
      }
    }
  }
}
```
```
TC = O(N*M) + O(N*M)
SC = O(N) + O(M)
```
```
    0  0  0  0
  ------------
0 | 1  1  1  1  
0 | 1  0  1  1  
0 | 1  1  0  1
0 | 1  0  0  1


    0  1  1  0
  ------------
0 | 1  1  1  1  
1 | 1  0  1  1  
1 | 1  1  0  1
1 | 1  0  0  1

    0  1  1  0
  ------------
0 | 1  0  0  1  
1 | 0  0  0  0  
1 | 0  0  0  0
1 | 0  0  0  0
```

---

### Optimal
```cpp

```
