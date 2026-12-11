# 🟢 04 - Maximum consecutive ones

### Brute
```cpp
int findMaxConsecutiveOnes(vector<int>& nums) {
  int n = nums.size();
  int maxLength = 0;
  for(int i=0;i<n;i++){
    for(int j=i;j<n;j++){
      bool isValid = true;
      for(int k=i;k<=j;k++){
        if(nums[k] == 0){
          isValid = false;
          break;
        }
      }
      if(isValid){
        maxLength = max(maxLength, j - i + 1);
      }
    }
  }
  return maxLength;
}
```
```
TC = O(N^N^N)
SC = O(1)
```

---

### Better
```cpp
int findMaxConsecutiveOnes(vector<int>& nums) {
  int n = nums.size();
  int maxLength = 0;
  for(int i=0;i<n; i++){
    if(nums[i] == 0){
      continue;
    }
    int currentLength = 0;
    for(int j=i;j<n;j++){
      if(nums[j] == 0){
        break;
      }
      currentLength++;
      maxLength = max(maxLength, currentLength);
    }
  }
  return maxLength;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Optimal
```cpp
int findMaxConsecutiveOnes(vector<int>& nums) {
  int maxi = 0;
  int cnt = 0;
  for(int i=0;i<nums.size();i++){
    if(nums[i] == 1){
      cnt++;
      maxi = max(maxi, cnt);
    }
    else{
      cnt = 0;
    }
  }
  return maxi;
}
```
```
TC = O(N)
SC = O(1)
```
```
1  1  1  0  1  1  1  1  0  1  1  
0  1  2  3  4  5  6  7  8  9  10 : index

cnt = 0 , maxi = 0
i = 0 : cnt = 1 , maxi = 1
i = 1 : cnt = 2 , maxi = 2
i = 2 : cnt = 3 , maxi = 3
i = 3 : cnt = 0 , maxi = 3
i = 4 : cnt = 1 , maxi = 3
i = 5 : cnt = 2 , maxi = 3
i = 6 : cnt = 3 , maxi = 3
i = 7 : cnt = 4 , maxi = 4
i = 8 : cnt = 0 , maxi = 4
i = 9 : cnt = 1 , maxi = 4
i = 10 : cnt = 2 , maxi = 4
```
