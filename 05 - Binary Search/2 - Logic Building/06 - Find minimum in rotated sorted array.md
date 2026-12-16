# 🟡 06 - Find minimum in rotated sorted array

### Brute
```cpp    
int findMin(vector<int>& arr) {
  int minimum = arr[0];
  for(int i=1;i<(int)arr.size();i++){
    if(arr[i] < minimum){
      minimum = arr[i];
    }
  }
  return minimum;
}
```
```
TC = O(N)
SC = O(1)
```

---

### Optimal
```cpp
int findMin(vector<int> &arr) {
  int n = arr.size();
  int l = 0;
  int h = n-1;
  int ans = INT_MAX;
  while(l <= h){
    int mid = l + (h-l)/2;
    // Left sorted
    if(arr[l] <= arr[mid]){
      ans = min(ans, arr[l]);
      l = mid + 1;
    }
    // Right sorted
    else{
      ans = min(ans, arr[mid]);
      h = mid - 1;
    }
  }
  return ans;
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
ans = INT_MAX
mid = (0 + 6) / 2 = 3
nums[mid] = 7
Left half is sorted
ans = 4

low = 4
high = 6
mid = (4 + 6) / 2 = 5
nums[mid] = 1
Left half is sorted
ans = 0

low = 6
high = 6
mid = 6
nums[mid] = 2
Left half is sorted
ans = min(0,2) = 0

low = 7
Return ans = 0
```
