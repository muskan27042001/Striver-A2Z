# 🟢 05 - Left rotate an array by 1

### Brute
```cpp
void leftRotateByOne(vector<int>& nums) {
  int n = nums.size();
  if(n <= 1){
    return;
  }
  vector<int> temp(n);
  for(int i=1;i<n;i++){
    temp[i-1] = nums[i];
  }
  temp[n - 1] = nums[0];
  for(int i=0;i<n;i++){
    nums[i] = temp[i];
  }
}
```
```
TC = O(N)
SC = O(N)
```

---

### Optimal
```cpp
void rotateArrayByOne(vector<int>& nums) {
  int temp = nums[0];
  int n = nums.size();
  for(int i=1;i<n;i++){
    nums[i-1] = nums[i];
  }
  nums[n-1] = temp;
}
```
```
TC = O(N)
SC = O(1)
```
```
1  2  3  4  5  6  
temp = 1

2  3  4  5  6  1
```
