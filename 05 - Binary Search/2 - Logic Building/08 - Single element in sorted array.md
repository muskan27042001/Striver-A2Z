# 🟡 08 - Single element in sorted array

### Brute
```cpp   
int singleNonDuplicate(vector<int>& arr) {
  if(arr.size() == 1){
    return arr[0];
  }
  for(int i=0;i<(int)arr.size()-1;i+=2){
    if(arr[i] != arr[i + 1]){
      return arr[i];
    }
  }
  return arr.back();
}
```
```
TC = O(N)
SC = O(1)
```

---

### Better 
```cpp    
int singleNonDuplicate(vector<int>& arr) {
  int xorValue = 0;
  for(int it : arr) {
    xorValue ^= it;
  }
  return xorValue;
}
```
```    
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int singleNonDuplicate(vector<int> &nums) {
  int n = nums.size();
  int l = 0;
  int h = n-1;
    while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] != nums[mid-1] && nums[mid] != nums[mid+1]){
      return nums[mid];
    }
    if((mid % 2 == 1 && nums[mid] == nums[mid-1]) || (mid % 2 == 0 && nums[mid] == nums[mid+1])){
      l = mid + 1;
    }
    else{
      h = mid - 1;
    }
  }
  return -1;
}
```
```
TC = O(logN)
SC = O(1)
```
```
nums = [1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]

[1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]
 0  1  2  3  4  5  6  7  8  9  10
 l              m              h

l = 0 , h = 10 , m = 5
m -> odd
nums[m] == nums[m-1]
l = m+1

[1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]
 0  1  2  3  4  5  6  7  8  9  10
                   l     m     h
l = 6 , h = 10 , m = 8
m -> even
nums[m] == nums[m-1]
h = m-1

[1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]
 0  1  2  3  4  5  6  7  8  9  10
                   lm h
l = 6 , h = 7 , m = 6
nums[m] != nums[m-1] && nums[m] != nums[m+1]

return 4
```
