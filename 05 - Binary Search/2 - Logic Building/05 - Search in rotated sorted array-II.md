# 🟡 05 - Search in rotated sorted array-II

### Brute
```cpp
bool search(vector<int>& nums, int target) {
  for(int i=0;i<(int)nums.size();i++){
    if(nums[i] == target) {
      return true;
    }
  }
  return false;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
bool searchInARotatedSortedArrayII(vector<int> &nums, int k)  {
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] == k){
      return true;
    }
    if(nums[l] == nums[mid] && nums[mid] == nums[h]){
      l++;
      h--;
      continue;
    }
    // Left sorted
    if(nums[l] <= nums[mid]){
      if(nums[l] <= k && k <= nums[mid]){
        h = mid - 1;
      }
      else{
        l = mid + 1;
      }
    }
    // Right sorted
    else{
      if(nums[mid] <= k && k <= nums[h]){
        l = mid + 1;
      }
      else{
        h = mid - 1;
      }
    }
  }
  return false;
}
```
```
TC = O(logN)
SC = O(1)
```
```
nums = [3,1,2,3,3,3,3]
target = 2

low = 0
high = 6
mid = (0 + 6) / 2 = 3
nums[mid] = 3
nums[low] == nums[mid] == nums[high]
3 == 3 == 3

low = 1
high = 5
mid = (1 + 5) / 2 = 3
nums[mid] = 3
Left half is sorted
nums[1] = 1
1 <= 2 < 3 ✅

low = 1
high = 2
mid = (1 + 2) / 2 = 1
nums[mid] = 1
Left half is sorted
1 <= 2 < 1 ❌

low = 2
high = 2
mid = 2
nums[mid] = 2

Return 2
```
