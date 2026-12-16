# 🟡 04 - Search in rotated sorted array

### Brute
```cpp
int search(vector<int>& arr, int target) {
  for(int i=0;i<(int)arr.size();i++){
    if(arr[i] == target){
      return i;
    }
  }
  return -1;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int search(vector<int> &nums, int k) {
  int n = nums.size();
  int l = 0;
  int h = n-1;
  while(l <= h){
    int mid = l + (h-l)/2;
    if(nums[mid] == k){
      return mid;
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
  return -1;
}
```
```
TC = O(logN)
SC = O(1)
```
```
nums = [4,5,6,7,0,1,2]
target = 0

low = 0
high = 6
mid = (0 + 6) / 2 = 3
nums[mid] = 7
nums[low] <= nums[mid]
Left half is sorted
4 <= 0 <= 7 ❌

low = 4
high = 6
mid = (4 + 6) / 2 = 5
nums[mid] = 1
nums[low] <= nums[mid]
Left half is sorted
0 <= 0 <= 1 ✅

low = 4
high = 4
mid = (4 + 4) / 2 = 4
nums[mid] = 0

Return 4
```
