# 🟢 06 - Left rotate an array by K places

### Brute 
```cpp
void leftRotate(vector<int>& nums, int k) {
  if(nums.size() <= 1){
    return;
  }
  int n = nums.size();
  k = k % n;
  for(int i=0;i<k;i++){
    int first = nums[0];
    for(int j=1;j<n;j++) {
      nums[j-1] = nums[j];
    }
    nums[n-1] = first;
  }
}
```
```
TC = O(N*K)
SC = O(1)
```

---

### Better
```cpp
void leftRotate(vector<int>& nums, int k) {
  if(nums.size() <= 1){
    return;
  }
  int n = nums.size();
  k = k % n;
  if(k == 0){
    return;
  }
  vector<int> temp(k);
  for(int i=0;i<k;i++){
    temp[i] = nums[i];
  }
  for(int i=k;i<n;i++){
    nums[i-k] = nums[i];
  }
  for(int i=0;i<k;i++){
    nums[n-k+i] = temp[i];
  }
}
```
```
TC = O(N+K)
SC = O(K)
```

---

### Optimal
```cpp
void rotateArray(vector<int>& nums, int k) {
  int n = nums.size();
  k = k % n;
  reverse(nums.begin(), nums.begin() + k);
  reverse(nums.begin() + k, nums.begin() + n);
  reverse(nums.begin(), nums.begin() + n);
}
```
```
TC = O(N)
SC = O(1)
```
```
1  2  3  4  5  6  7 , d = 3
-------
  
3  2  1  4  5  6  7
         ----------

3  2  1  7  6  5  4  
--------------------

4  5  6  7  1  2  3  
```
