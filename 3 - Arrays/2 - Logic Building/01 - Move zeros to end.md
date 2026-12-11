# 🟢 01 - Move zeros to end

### Brute
```cpp
void moveZeroes(vector<int>& nums) {
  int n = nums.size();
  vector<int> temp;
  for(int num : nums){
    if(num != 0){
      temp.push_back(num);
    }
  }
  while(temp.size() < n){
    temp.push_back(0);
  }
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

### Better
```cpp
void moveZeroes(vector<int>& nums) {
  int n = nums.size();
  int insertPosition = 0;
  for(int i=0;i<n;i++){
    if(nums[i] != 0){
      nums[insertPosition] = nums[i];
      insertPosition++;
    }
  }
  while(insertPosition < n) {
    nums[insertPosition] = 0;
    insertPosition++;
  }
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
void moveZeroes(vector<int>& nums) {
  int n = nums.size();
  int j = -1;
  for(int i=0;i<n;i++){
    if(nums[i] == 0){
      j = i; // first zero position
      break;
    }
  }
  if(j == -1){
    return;
  }
  for(int i = j+1;i<n;i++){
    if(nums[i] != 0){
      swap(nums[i], nums[j]);
      j++;
    }
  }
}
```
```
TC = O(N)
SC = O(1)
```
```
1  0  2  3  2  0  0  4  5  1
   j

1  0  2  3  2  0  0  4  5  1
   j  i

1  2  0  3  2  0  0  4  5  1
      j  i

1  2  3  0  2  0  0  4  5  1
         j  i

1  2  3  2  0  0  0  4  5  1
            j  i

1  2  3  2  0  0  0  4  5  1
            j     i

1  2  3  2  0  0  0  4  5  1
            j        i

1  2  3  2  4  0  0  0  5  1
               j        i

1  2  3  2  4  5  0  0  0  1
                  j        i

1  2  3  2  4  5  1  0  0  0
                     j        i
```
