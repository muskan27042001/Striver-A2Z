# 🟡 07 - Find out how many times array has been rotated

### Brute 
```cpp
int findKRotation(vector<int> &nums) {
  int minVal = nums[0];
  int index = 0;
  for(int i=0;i<nums.size();i++){
    if(nums[i] < minVal) {
      minVal = nums[i];
      index = i;
    }
  }
  return index;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int findKRotation(vector<int> &nums)  {
  int n = nums.size();
  int l = 0;
  int h = n-1;
  int ans = INT_MAX;
  int index = 0;
  while(l <= h){
    int mid = l + (h-l)/2;
    // Sorted array
    if(nums[l] <= nums[h]){
      if(nums[l] < ans){
        ans = nums[l];
        index = l;
      }
      break;
    }
    // Left sorted
    if(nums[l] <= nums[mid]){
      if(nums[l] < ans){
        ans = nums[l];
        index = l;
      }
      l = mid + 1;
    }
    // Right sorted
    else{
      if(nums[mid] < ans){
        ans = nums[mid];
        index = mid;
      }
      h = mid - 1;
    }
  }
  return index;
}
```
```
TC = O(logN)
SC = O(1)
```
```
nums = [4,5,6,7,0,1,2]

low = 0
high = 6
ans = INF
index = -1
mid = 3
nums[mid] = 7
Left half is sorted
ans = 4
index = 0

low = 4
high = 6
Current search space is sorted
[0,1,2]
nums[4] = 0
ans = 0
index = 4
Break

Return index = 4
```
