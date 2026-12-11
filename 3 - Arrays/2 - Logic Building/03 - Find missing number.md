# 🟢 03 - Find missing number

### Brute
```cpp
int missingNumber(vector<int>& nums) {
  int n = nums.size();
  for(int i=0;i<=n;i++){
    bool found = false;
    for(int it : nums){
      if(it == i){
        found = true;
        break;
      }
    }
    if(!found){
      return i;
    }
  }
  return -1;
}
```
```
TC = O(N^N)
SC = O(1)
```

---

### Better
```cpp
int missingNumber(vector<int>& nums) {
  sort(nums.begin(), nums.end());
  for(int i=0;i<nums.size();i++){
    if(nums[i] != i){
      return i;
    }
  }
  return nums.size();
}
```
```
TC = O(NlogN)
SC = O(1)
```

---

### Optimal - I
```cpp
int missingNumber(vector<int>& nums) {
  vector<bool> present(nums.size() + 1, false);
  for(int it : nums){
    present[it] = true;
  }
  for(int i=0;i<=nums.size();i++){
    if(!present[i]){
      return i;
    }
  }
  return -1;
}
```
```
TC = O(N)
SC = O(N)
```

---

### Optimal - II
```cpp
int missingNumber(vector<int>& nums) {
  long long n = nums.size();
  long long expectedSum = n * (n + 1) / 2;
  long long actualSum = 0;
  for(int it : nums){
    actualSum += it;
  }
  return expectedSum - actualSum;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal - III
```cpp
int missingNumber(vector<int>& nums) {
  int xorResult = nums.size();
  for(int i = 0; i < nums.size(); i++) {
    xorResult ^= i;
    xorResult ^= nums[i];
  }
  return xorResult;
}
```
```
TC = O(N)
SC = O(1)
```
```
nums = [0, 2, 3, 1, 4]
xorResult = 5

i = 0
xorResult = 5^0
xorResult = 5^0^0

i = 1
xorResult = 5^0^0^1
xorResult = 5^0^0^1^2

i = 2
xorResult = 5^0^0^1^2^2
xorResult = 5^0^0^1^2^2^3

i = 3
xorResult = 5^0^0^1^2^2^3^3
xorResult = 5^0^0^1^2^2^3^3^1

i = 4
xorResult = 5^0^0^1^2^2^3^3^1^4
xorResult = 5^0^0^1^2^2^3^3^1^4^4

xorResult = 5
```
